# Story: ampnetwork — Network Monitoring Tool (DNS, Hosts, TLS)

> All host names, domains, and IP addresses in this document are placeholders. Replace them with real values only in the deployed configuration, never in this story.

## Summary

**As a** platform/operations engineer
**I want** a set of probes that continuously check our DNS servers, hosts, and URLs across internal, DMZ, and external zones
**So that** we know the health, response times, response codes, and certificate and cipher status of our systems, see it on a dashboard, and are alerted when something changes.

## Background

The tool runs on a Linux server, is written in Python, may use standard Linux tools, and stores its results in MongoDB. Its behavior is controlled through YAML config files and MongoDB collections.

### Findings from investigation

Manual `nslookup` tests from the monitoring server established the following, and the design must account for each:

1. **DNS success does not mean the host is up.** A lookup only proves a record exists. Host health needs direct checks (ping, TCP, HTTP).
2. **Our resolvers give different answers for the same name (split-view DNS).** A public API name returned NXDOMAIN from the default internal resolver but resolved from a second resolver. The internal resolver could still resolve other external names, so it appears to hold its own internal copy of the company domain.
3. **"Does not exist" and "no record of that type" are different results.** One query returned NXDOMAIN (the name is unknown); another returned "No answer" (the name exists but has no record of the requested type).
4. **External names can sit behind a CDN.** The public API name resolves through a chain of aliases ending at a CDN edge server. The final IP belongs to the CDN and will change by location and over time.
5. **NS records belong to zones, not hosts.** Authoritative-server checks must query the zone (e.g. `example.com`), not an individual host name.
6. **On the proxy path, the proxy resolves the name.** A local NXDOMAIN does not necessarily mean the URL is unreachable through the proxy.
7. **The public company zone has two authoritative name servers.** They hold the master public records and are hosted with an external DNS provider. A change to this set is significant and should be detected.
8. **The monitoring server cannot query public authoritative servers directly.** A direct query to one of them timed out, consistent with outbound DNS (port 53) being blocked by the firewall. Public zones must be checked through the approved resolvers.

These findings are why the tool is built around **profiles**: how an endpoint must be checked (which resolvers, which proxy, which CA certificates, which checks are even possible) depends on where it sits, not on the endpoint itself.

### Decisions

| Topic | Decision |
|---|---|
| Deployment | All daemons run on one server |
| Scale | Thousands of targets |
| Starting profiles | `internal`, `dmz`, `external`, `akamai` |
| Database | One database, `ampnetworktool`; all profiles share the same collections; every document carries its profile |
| MongoDB driver | `pymongo` only: its async API in the daemons and API, its sync API in the dashboard |
| Alerting | Email first; Microsoft Teams through an API is parked (placeholder channel only) |
| Alert recipients | Named groups in the alerting config; each profile names the groups that receive its alerts |
| DNS servers | A maintained list, added to as servers are discovered; the tool can classify a server itself |
| Proxies | One YAML file per proxy; start with `default`; profiles refer to proxies by name |
| Certificates | CA bundles and certificates are kept in the project's `certs/` folder |
| Unknowns | The tool reports what it observes instead of assuming (trust, reachability, TLS inspection) |
| Dashboard access | `allowed_users` collection with `soeid`, `name`, `role` (`admin`, `readonly`), `ts`; first admins added manually |
| API access | Client ID and client key |
| Watching the tool | A watchdog script in `bin/`, run from cron |

## Solution Overview

### Components

| Component | What it does | Runs as |
|---|---|---|
| Probe | Runs the checks for one profile on its schedule and writes results | One daemon per profile |
| Alerter | Reads events, applies alert rules and routes, delivers alerts | One daemon |
| Maintenance | Builds dashboard rollups, enforces retention, verifies resolver views, checks local certificate files | One daemon |
| API | Read status and history, manage targets, run a check on demand | Web service |
| Dashboard | Shows status, history, certificates, alerts, and probe health; handles access requests and user onboarding | Streamlit app |
| Watchdog | Confirms the daemons are alive, restarts dead ones, emails the admins | Shell script run by cron |
| CLI | Validate config, show effective settings, run one check, diagnose the environment, manage users and API clients | Command |

All components run on one server.

### Design principle: observe and report

The tool does not need to be told everything in advance. It records what it actually observes, compares that with what the configuration expects, and reports the difference in plain words.

- **Trust.** A certificate is tested against every CA bundle in `certs/ca/`. The result says which authority trusts it (`internal`, `public`, or none). A profile states what it expects; a mismatch is a warning, not a guess.
- **TLS inspection.** If a proxy presents its own certificate in place of the target's, the result is a warning that says so.
- **Reachability.** "No reply" (host down or firewall not open), "refused" (host up, port closed), and "reset" are separate outcomes with a plain-language hint.
- **Pending targets.** A new target that has never been reached is `pending`, not `critical`, because a firewall request is probably still open. It is listed on the dashboard and does not raise critical alerts until its first success. A target pending for too long raises a reminder.
- **DNS servers.** Each resolver's observed behavior is compared with the view recorded for it; a difference is a warning.
- **Environment report.** `ampnetwork diagnose` (also run at probe start) records what this server can see: its DNS servers and their observed views, whether direct DNS to the internet is open or blocked, whether each proxy is reachable and inspects TLS, and whether each certificate file is valid.

### Probes and scheduling

- **A probe is a running profile.** Each profile is launched as its own daemon, by `bin/start.sh probe <profile>` or by a systemd template unit (`ampnetwork-probe@internal`, …).
- **Isolation.** A crash, a slow proxy, or a restart in one profile does not affect the others.
- **Schedule per check type.** The profile's `schedule` section gives each check type either an interval (`every: 60s`) or a clock time (`cron: "0 2 * * *"`) in a stated timezone. A target can override the schedule of one of its checks.
- **Jitter.** Targets are spread across the interval so they do not all fire in the same second.
- **No pile-up.** If a check is still running when its next run is due, the new run is skipped and recorded as an `overrun`.
- **Single instance.** A probe takes a lease in MongoDB for its profile (and shard), so two copies cannot run the same checks twice.
- **Run once.** `--once` runs every check one time and exits, for testing or for an external scheduler.
- **Graceful shutdown.** On a stop signal, the probe stops scheduling, lets in-flight checks finish within a grace period, flushes results, and records a stop event.
- **Heartbeat.** Every daemon writes a heartbeat to MongoDB and to a local file under `var/heartbeat/`, so the dashboard and the watchdog can each detect a dead or stuck daemon.

### Scale

The design target is **thousands of targets on one server**.

Every check run writes one record, so: **records per day = targets × checks per target × runs per day.**

| Targets | Checks each | How often | Records per day |
|---|---|---|---|
| 1,000 | 4 | Every minute | 5.8 million |
| 5,000 | 4 | Every 5 minutes | 5.8 million |
| 5,000 | 4 | Every minute | 28.8 million |

The last row (about 20,000 check runs per minute) is the upper reference figure the design must handle.

- **Async throughout.** All checks are non-blocking, with a concurrency limit per profile.
- **Protect what we check through.** Rate limits per resolver, per proxy, and per destination host stop the tool from overloading DNS servers, proxies, or a single target.
- **Batched writes.** Results are written in batches and state is updated in bulk.
- **Compact results.** Full detail (certificate chain, alias chain, headers) is stored when status changes, on any failure, and once per hour. Routine successful runs store only the key numbers (status, response time, code).
- **Short raw history, long summaries.** Raw results are kept 30 days; hourly and daily rollups are kept much longer and feed the dashboard.
- **Sharding.** If one probe process cannot keep up, a profile can run as several shard daemons (`--shard 2/4`); targets are assigned to shards by a stable hash.
- **Bulk management.** Targets can be imported and updated in bulk from a file through the CLI or API.
- **Paged views.** The dashboard and API read current state and rollups, never scan raw results, and page every list.
- **Proven by test.** A load test at the agreed starting load, and at the upper reference figure, must show no overruns and stable memory before go-live.

### Technology

| Area | Choice |
|---|---|
| Language | Python 3.12+ |
| Concurrency | `asyncio`, bounded by concurrency and rate limits |
| DNS | `dnspython` async resolver |
| HTTP | `httpx` async client |
| TCP and TLS | `asyncio` streams, `ssl`, `cryptography` |
| Ping | `icmplib` async |
| Cipher scan | `sslyze` or `testssl.sh`, in a subprocess so it cannot block the event loop |
| MongoDB in daemons and API | `pymongo` async API, behind a repository layer |
| MongoDB in dashboard | `pymongo` sync API |
| Config and data models | `pydantic` v2 |
| API | FastAPI + `uvicorn` |
| CLI | Typer |
| Dashboard | Streamlit + Plotly |
| Alert templates | Jinja2 |
| Retries | `tenacity` |
| Cron parsing | `croniter` |
| Logging | Structured JSON logs |
| Watchdog | POSIX shell, no Python or MongoDB dependency |
| Tests | `pytest`, `pytest-asyncio`, `testcontainers` |

### Checks

| Check | What it collects |
|---|---|
| `dns` | Per-resolver response time, result code, answers, full alias (CNAME) chain, authoritative flag, match against expectation |
| `dns_zone` | NS and SOA records for a zone, match against the expected name server set, SOA serial per authoritative server |
| `ping` | Reachability, packet loss, latency |
| `tcp` | Port open, connect time, and the kind of failure (no reply, refused, reset) |
| `http` | Status code, redirects, optional body match, timing split into DNS, connect, TLS, first byte, total |
| `tls` | Negotiated protocol and cipher, full chain, subject/SAN, issuer, days to expiry, hostname match, which CA bundle trusts it |
| `cipher_scan` | Every protocol and cipher the server accepts, evaluated against the cipher policy |
| `proxy_health` | Proxy reachable, authentication accepted, a known URL fetched through it, response time, whether it inspects TLS |

Every check implements one interface (`run(target, profile) -> Result`) and is registered by name, so a new check type is a new file.

### Profiles

A **profile** is a named set of monitoring settings, stored as one YAML file. It answers "how do we check endpoints of this kind?"

| Profile | Covers | Reached |
|---|---|---|
| `internal` | Systems inside the company network | Directly |
| `dmz` | Company systems in the fenced-off area between the internal network and the internet | Directly |
| `external` | Internet systems the company does not run: partners, vendors, cloud services | Through a proxy |
| `akamai` | The company's own public sites and APIs, delivered through the Akamai CDN | Through a proxy |

- **Contents.** A profile has these sections: `allowed_checks`, `schedule`, `dns`, `proxy`, `network`, `http`, `tls`, `cipher_scan`, `mongo`, `alerting`.
- **Targets point to a profile.** Every target names exactly one profile and adds only what is unique to it: the host or URL, ports, and expected values.
- **Inheritance.** A profile can extend one other profile and state only what differs (`akamai` extends `external`).
- **Overrides.** A target can override an individual profile setting. Settings resolve in this order: built-in defaults → `defaults` in `app.yaml` → parent profile → profile → target override.
- **One source per profile.** A profile is defined either in a file or in MongoDB. The same name in both places is a validation error.
- **Versioning.** Each profile has a version hash computed from its resolved settings. Every result records the profile name and version that produced it.
- **New profiles need no code.** Adding a profile (for example `partner-vpn`) is adding a YAML file and starting its probe.

### Allowed checks

`allowed_checks` is the list of check types a profile permits for its targets.

- **Why it exists.** Some checks cannot work from some network positions. Ping and arbitrary TCP port checks generally cannot pass through an HTTP proxy, so a proxy-only profile does not allow them.
- **What it prevents.** A target that asks for a check its profile does not allow is rejected at validation with a clear message, instead of running a check that would fail forever and raise false alerts.
- **Policy.** It also states intent: cipher scans are allowed only on profiles for systems the company owns and can reach directly.

| Check | `internal` | `dmz` | `external` | `akamai` |
|---|---|---|---|---|
| `dns` | Yes | Yes | Yes | Yes |
| `dns_zone` | Yes | No | Yes | Yes |
| `ping` | Yes | No | No | No |
| `tcp` | Yes | Yes | No | No |
| `http` | Yes | Yes | Yes | Yes |
| `tls` | Yes | Yes | Yes | Yes |
| `cipher_scan` | Yes | Yes | No | No |

### DNS behavior

- **A maintained resolver list.** `config/resolvers.yaml` lists every known DNS server with its view (`internal`, `public`, `both`, or `unknown`), whether that view is confirmed, where the entry came from, and when it was added. Servers are added as they are discovered.
- **Groups.** The same file defines named groups of resolvers. A profile's `dns` section names the group it uses.
- **Classification.** `ampnetwork dns classify` asks a server about three canary names (one internal-only, one public-only, one unrelated outside name) and reports which view it holds. `--write` records the result in the list.
- **Unknown servers are not used.** A resolver with view `unknown` is not used for checks until it is classified. An unconfirmed resolver is used but flagged on the dashboard.
- **View drift.** The maintenance daemon repeats the canary test daily. A resolver whose behavior no longer matches its recorded view raises a warning.
- **Result codes recorded separately.** NOERROR, NXDOMAIN, no answer (NODATA), SERVFAIL, REFUSED, and timeout are distinct outcomes.
- **Expectation types** (the profile sets the default mode; the target supplies the value):
  - `ip`: the answer must include a fixed IP (internal hosts).
  - `cname`: the alias chain must include a given name (CDN-fronted names).
  - `any`: any successful answer.
  - `nxdomain`: the name must *not* resolve.
- **Consistency within a group.** The resolvers of one group must agree with each other. Differences between groups with different views are expected and do not alert.
- **Other views.** A target can add a DNS check against another profile's resolvers, e.g. to confirm an external-only name does not resolve internally.
- **CDN names.** With `ignore_address_changes: true`, the observed edge IP is recorded for history but a change in it is not a failure.
- **Rate limit.** Queries to each resolver are capped per second.

### DNS zone behavior

- **Expected name server set.** A zone target can list the name servers it expects. A missing, extra, or changed name server changes the target's status.
- **Two levels of zone check:**
  - *Via resolver* (always): ask the profile's resolvers for the zone's NS and SOA records.
  - *Direct to authoritative* (optional, `query_authoritative: true` in the profile): query each authoritative server itself for the SOA, record its response time, and compare SOA serials between servers.
- **Unreachable authoritative servers.** If the monitoring server cannot reach an authoritative server (firewall), the direct check is reported as `unknown`, not `critical`, and the resolver-level check still runs.
- **Proxy profiles** keep `query_authoritative: false` (see finding 8) unless the environment report shows direct DNS is open.

### Proxy behavior

- **One file per proxy.** Each proxy is defined once in `config/proxies/<name>.yaml`. The project starts with `default.yaml`; more are added as they become known.
- **Profiles refer to proxies by name.** A profile's `proxy` section names the proxy to use (`use: default`), optional fallbacks, or `none`. A target can override this with another proxy name or `none`.
- **Unknown names are rejected.** A profile or target that names a proxy with no file fails validation.
- **Fallback.** If the proxy in use fails its health check, the probe switches to the first healthy fallback and records which proxy each result used.
- **Bypass list.** Addresses matching the proxy's `no_proxy` (domain suffixes and IP ranges) are always reached directly.
- **DNS resolution.** With `resolve_dns: proxy`, the proxy resolves the name; the result records `resolved_by: proxy` and a local DNS failure does not fail the check.
- **Authentication.** Credentials come from an environment variable or secret store, never from a config file or MongoDB.
- **Error separation.** Proxy unreachable, proxy authentication failed, and proxy refused the tunnel are reported as proxy errors, distinct from target failures.
- **Proxy health.** Each proxy has one health check, shared by every profile that uses it. When a proxy is down and no fallback is healthy, the targets behind it are reported as `unknown` (cause: proxy), not `critical`, so one proxy outage does not produce thousands of alerts.
- **TLS inspection is detected and reported.** A certificate seen through a proxy is treated as the proxy's own when its issuer is in the proxy's `known_issuers` list, or when it is trusted only by the internal CA bundle although the profile expects a public one. The result is then a `warning` that says "the proxy presented its own certificate; the target's real certificate was not seen", it is marked `intercepted: true`, and it is kept out of the certificate inventory.
- **Limits.** Each proxy has its own concurrency and request-rate limits.

### TLS behavior

- **Defined in the profile.** The profile's `tls` section sets which authority is expected to have signed the certificate (`expect_trust`), the minimum protocol version, hostname verification, and expiry thresholds.
- **CA bundles live in `certs/ca/`** and are named in `app.yaml`. Every certificate is tested against all of them, and the result records which one trusts it.
- **Expected trust.** `expect_trust` is `internal`, `public`, or `any`. A certificate trusted by a different authority than expected is a warning; one trusted by none is critical.
- **Collect first, judge second.** Certificate details are collected even when validation fails (expired, untrusted, wrong name). Trust, hostname match, and expiry are separate fields in the result.
- **Per-target options** (endpoint-specific, so they live on the target):
  - `port`: any TLS port, not only 443.
  - `sni`: the site name to announce when connecting, when it differs from the host being connected to.
  - `starttls`: upgrade a plain connection for protocols that need it (`smtp`, `imap`, `ldap`, `postgres`).
  - `client_cert`: paths to a certificate and key for services that require mutual TLS.
  - `expect_issuer` / `expect_san` / `expect_fingerprint`: optional pins. The tool warns if the issuer, the names, or the exact certificate differ from what is written here.
- **Expiry thresholds.** `warn_days` and `crit_days` apply to every certificate in the chain, not just the leaf.
- **Through a proxy.** The TLS check opens a tunnel (HTTP CONNECT) through the proxy and then performs the handshake with the target.
- **The tool's own certificates.** The maintenance daemon checks the expiry of every certificate file under `certs/` and raises an event before one expires.

### Cipher scan behavior

- **Enabled per profile, opt-in per target.** A scan runs only if the profile allows it and the target sets `cipher_scan: true`, and only against systems the company owns or is authorized to scan.
- **Policy.** Results are evaluated against the cipher policy: forbidden protocols, required protocols, and forbidden cipher patterns.
- **Schedule and load.** Scans run on a slow schedule with a low concurrency limit, because each scan makes many connections to the target.

### Storage

- **One database.** Everything is stored in the `ampnetworktool` database.
- **Shared collections.** All profiles write to the same collections. Every document written by a probe carries its `profile`, `target`, and `check`; in the time-series collection these sit in the `meta` field. Indexes lead with `profile`, and every query filters by it where relevant.
- **Connection settings in one place.** `config/mongo.yaml` holds every connection detail (URI variable, TLS, pool, timeouts, retention, buffering). A profile holds only the connection name, the database, and the collection names it writes to.
- **Repository layer.** Business code talks only to typed repositories; driver calls exist only inside `src/core/db`. A repository takes and returns data models, never raw dictionaries.
- **One driver, two adapters.** `pymongo` is the only MongoDB driver. An async adapter serves the probes, alerter, maintenance daemon, and API; a sync adapter serves the dashboard, because Streamlit is synchronous.
- **Models define the collections.** Each stored document is a `pydantic` model with a `schema_version` and its own collection, time-series, and index definitions. A migration step creates missing collections and indexes.
- **Efficient writes and reads.** Results are written in batches. Range queries are always bounded by time, and list queries always have a limit.
- **MongoDB outage.** Results buffer to local disk and are flushed in order on reconnect; the buffer size is reported in the heartbeat.

| Collection | Purpose |
|---|---|
| `results` | Every check run; time-series with a retention period |
| `state` | One document per target and check: current status, lifecycle (`pending` or `active`), last change, consecutive failures |
| `certificates` | One document per certificate seen, keyed by fingerprint |
| `events` | Status changes, config changes, tool errors, daemon start/stop, admin actions |
| `targets` | What to monitor and which profile each target uses |
| `profiles` | Profiles defined in MongoDB, plus the read-only resolved view of all profiles |
| `alerts` | Alerts raised, where they were sent, delivery status, acknowledgements |
| `heartbeats` | One document per daemon with its latest heartbeat |
| `rollups` | Hourly and daily summaries per target and check, for fast charts |
| `locks` | Probe leases |
| `diagnostics` | The latest environment report: resolvers and observed views, direct-DNS status, proxy findings, certificate files |
| `allowed_users` | Dashboard users: `soeid`, `name`, `role`, `ts` |
| `access_requests` | Dashboard access requests: who asked, why, when, decision |
| `api_clients` | API clients: client ID, hashed key, scopes, status, last used |

### Alerting

The flow is: **event → rule → suppression → route → channel and recipients → delivery record.**

- **Events are the input.** Probes and daemons write events (status change, certificate expiry threshold crossed, name server set changed, TLS inspection detected, cipher policy violation, tool error, heartbeat missing, access requested). The alerter only reads events; probes never send alerts themselves.
- **Rules** decide which events become alerts, with a severity and a category (`target`, `tool`, or `admin`).
- **Suppression** prevents noise: de-duplication, reminders at a fixed interval, quiet hours for non-critical alerts, maintenance windows, and storm protection that groups a burst into one summary.
- **Recipients are named groups.** `config/alerting/recipients.yaml` defines groups of people (for example `admins`, `platform-ops`, `network-ops`).
- **Profiles are linked to recipients.** Each profile's `alerting` section names the groups that receive its alerts, by severity. Alerts about a target go to its profile's groups.
- **Admins.** The `admins` group receives access requests and every alert about the tool itself.
- **Routes** tie it together: for a matching alert, which channel to use and which recipients to send to (`profile`, named groups, or the requester).
- **Channels:**
  - `email` is the first and required channel.
  - `teams_api` is a parked placeholder for posting to a Microsoft Teams channel by calling an API. Its configuration exists and is validated, but it is disabled.
  - New channel types can be added without changing the alerter.
- **Disabled channels are skipped.** A route may name a disabled channel; nothing is sent through it and no error is raised.
- **Templates.** Each channel renders its message from a Jinja2 template in `templates/alerts/`.
- **Delivery is recorded.** Every attempt, retry, and failure is stored in `alerts`. A delivery that still fails after retries raises a tool error.
- **Recovery.** A recovery notification is sent when a target returns to `ok`.
- **Pending targets do not page.** A target in the `pending` lifecycle raises no critical alerts; one that stays pending past the configured number of days raises a reminder.

### Logging and error handling

- **Two kinds of failure, never mixed:**
  - *Target failure:* the endpoint is down, slow, or misconfigured. This is a normal result with status `warning` or `critical`.
  - *Tool failure:* the tool itself could not do its job (bad config, bug, MongoDB down, alert delivery failed). This is an error event.
- **Structured logs.** Every log line is JSON with fixed fields: time, level, daemon, profile, target, check, run ID, error class, message. One run ID ties together all lines for one check run.
- **Outputs.** Console and rotating files per daemon and profile under `logs/`.
- **Errors become events.** Log entries at `ERROR` and above are also written to `events`, so alert rules can act on them. Identical errors are rate-limited.
- **Error classes.** One exception hierarchy: `ConfigError`, `CheckError` (`DnsError`, `ConnectError`, `TlsError`, `ProxyError`, `CheckTimeout`), `StorageError`, `AlertDeliveryError`, `SchedulerError`, `AuthError`.
- **Nothing escapes a check.** Every check run is wrapped; an unexpected exception produces an `unknown` result plus an error event with the traceback, and the probe keeps running.
- **Retries where they help.** Infrastructure calls (MongoDB, alert delivery) retry with backoff and a hard stop. Check results use the schedule's own retry setting, so a retry is visible in the result.
- **No secrets in logs.** Passwords, tokens, client keys, credentials, and connection strings are redacted before a line is written.
- **Clear exits.** The CLI and daemons use documented exit codes (config invalid, cannot reach MongoDB, lease held by another instance).

### Watchdog

`bin/watchdog.sh` is run by cron every few minutes. It is deliberately independent: a plain shell script that needs neither Python, MongoDB, nor the alerter, so it still works when those are the things that failed.

- **Process check.** Each daemon listed as expected must be running (pid files under `var/run/`).
- **Heartbeat check.** Each daemon's local heartbeat file under `var/heartbeat/` must be newer than the allowed age; a running daemon with a stale heartbeat is treated as stuck.
- **Resource check.** Free disk space for logs and the result buffer must be above a minimum.
- **Restart.** A dead or stuck daemon is restarted, up to a limit per hour, after which the watchdog stops retrying and only reports.
- **Email.** The watchdog emails the admins directly through the server's mail command, with a cooldown so a lasting problem does not send a message every run.
- **Log.** Every run is logged to `logs/watchdog.log`.
- **Settings.** `config/watchdog.env` is a plain `KEY=VALUE` file so the shell script needs no parser.
- **Known limit.** A watchdog on the same server cannot detect that the server itself is down. That needs something outside this server and is outside this tool.

### Dashboard

A multi-page Streamlit app.

| Page | Shows | Who |
|---|---|---|
| Request access | A "you need access" message and a request form | Anyone not in `allowed_users` |
| Overview | Counts by status and profile, recent status changes, slowest targets, open alerts | `readonly`, `admin` |
| Target detail | Status timeline, response-time chart, latest result per check, certificate chain | `readonly`, `admin` |
| Pending targets | New targets that have never been reached, how long they have waited, and what was observed | `readonly`, `admin` |
| DNS | Resolver list with recorded and observed views, response times, disagreements, zone name servers and SOA serials | `readonly`, `admin` |
| Certificates | Expiry timeline, inventory table, which authority trusts each, filters by days left, issuer, and profile | `readonly`, `admin` |
| Ciphers | Policy violations per target, protocols and ciphers accepted | `readonly`, `admin` |
| Proxies | Proxy health and response time, TLS inspection findings, targets affected by a proxy outage | `readonly`, `admin` |
| Alerts and events | Alert timeline, delivery status, acknowledgements, event log | `readonly`, `admin` |
| Probes and environment | Heartbeats, run durations, overruns, tool errors, buffer size, the latest environment report | `readonly`, `admin` |
| Configuration | Effective (resolved) profiles, proxies, resolvers, and targets, read-only | `admin` |
| Onboard users | Pending requests, add a user, change a role, remove a user | `admin` |

- **Fast charts.** Ranges longer than a day read from `rollups` (availability %, average and 95th-percentile response time, failure count per hour or day).
- **Filters.** Profile, zone, tag, status, and time range on every monitoring page; tables are paged and searchable.
- **Freshness.** Cached queries with a short lifetime and a configurable auto-refresh; each page shows when its data was last updated.
- **Design.** A consistent modern layout: status cards at the top, charts in the middle, a detail table below, with one color meaning per status.

### Dashboard access

- **The allow-list.** The `allowed_users` collection decides who can use the dashboard. Each document has `soeid` (the person's company sign-on ID, unique), `name`, `role` (`admin` or `readonly`), and `ts` (when the entry was added).
- **Lookup.** The dashboard takes the visitor's SOEID from the configured identity source and looks it up in `allowed_users`.
- **Not on the list.** A visitor who is not in `allowed_users` sees only the **Request access** page: a short "you need access" message and a form for name, SOEID, email, and a required reason.
- **Sending a request.** Submitting the form stores a pending record in `access_requests` and writes an event; the alerter emails the `admins` group with the requester's details and reason. A visitor with a pending request sees its status instead of the form.
- **Onboarding.** On the **Onboard users** page an admin approves or rejects a pending request with a note, or adds a user directly by entering name, SOEID, and role. The entry is written to `allowed_users`. The requester is emailed the decision.
- **Roles.** `readonly` sees the monitoring pages; `admin` also sees Configuration and Onboard users. Access is checked on every page load, not just hidden from the menu.
- **Managing users.** An admin can change a role or remove a user.
- **First admins.** The first admins are inserted into `allowed_users` by hand (directly in MongoDB or with `ampnetwork user add`).
- **Audit.** Every request, decision, and user change is recorded as an event with who did it and when.
- **Limited writes.** The dashboard reads monitoring data with a read-only account. A second, restricted account can write only to `allowed_users`, `access_requests`, and `events`.
- **Security note.** The allow-list only protects the dashboard once the SOEID comes from a trusted sign-in. Until then it controls what is shown, but it is not a security control.

Example `allowed_users` document:

```json
{ "schema_version": 1, "soeid": "ab12345", "name": "First Admin", "role": "admin", "ts": "2026-12-17T15:00:00Z" }
```

### API

- **Read:** health, daemons, targets, effective profiles, current state, results history, certificates, events, alerts, diagnostics.
- **Write:** create, update, enable, disable, and bulk-import targets; acknowledge an alert; create a silence; run a check on demand.
- **Authentication.** Every call must present a **client ID** and **client key**. Clients are stored in `api_clients`; the key is stored only as a hash and is shown once, when the client is created.
- **Scopes.** Each client has scopes (`read`, `write`, `run`) that limit what it can call.
- **Protection.** The API is served over HTTPS only. Failed sign-ins and request rates are limited per client, and a client can be disabled or expired.
- **Audit.** Every write is validated with the same models as the config loader and is recorded as an event with the client ID.

### Engineering standards

- **Patterns.** Check plugins use a Strategy interface with a registry; alert channels are created by a Factory; repositories and clients are injected, so every component is testable without a live network or MongoDB.
- **Code style.** All code follows the team's file writing standard and typed Python 3.12 conventions.
- **Tests.** Unit tests with mocked adapters and fake DNS/HTTP/TLS servers; integration tests against a real MongoDB in a container; a load test at the scale target.

## Project Layout

```
ampnetwork/
├── README.md
├── pyproject.toml
├── bin/
│   ├── ampnetwork            # the CLI
│   ├── start.sh              # start a daemon: start.sh probe internal | alerter | maintenance | api | dashboard
│   ├── stop.sh
│   ├── status.sh
│   └── watchdog.sh           # run from cron
├── config/
│   ├── app.yaml              # identity, paths, CA bundles, global defaults
│   ├── mongo.yaml            # MongoDB connections and settings
│   ├── logging.yaml          # log format, outputs, error events
│   ├── resolvers.yaml        # the maintained list of DNS servers and their groups
│   ├── api.yaml
│   ├── dashboard.yaml
│   ├── watchdog.env          # watchdog settings (plain KEY=VALUE)
│   ├── profiles/             # one YAML per profile
│   ├── proxies/              # one YAML per proxy (starts with default.yaml)
│   ├── alerting/             # alerting.yaml, channels.yaml, recipients.yaml, rules.yaml, routes.yaml
│   └── targets/              # optional seed files; targets normally live in MongoDB
├── certs/                    # all certificate files (private keys are never committed)
│   ├── ca/                   # CA bundles used to judge trust
│   ├── client/               # client certificates for mutual TLS
│   └── server/               # the API's own certificate
├── templates/
│   ├── alerts/               # Jinja2 alert and notification templates
│   └── config/               # starter YAML for a new profile, proxy, or target
├── deploy/
│   ├── systemd/              # optional unit files
│   └── cron/                 # the watchdog crontab entry
├── docs/                     # documentation (see Documentation)
├── src/
│   ├── api/                  # FastAPI app, routers, client authentication
│   ├── cli/                  # commands
│   ├── daemons/              # probe, alerter, maintenance, shared lifecycle
│   ├── dashboard/            # Streamlit app, pages, components, queries, access control
│   ├── checks/               # one module per check type, plus the registry
│   ├── settings/             # YAML loading, profile inheritance, validation
│   ├── scheduling/           # scheduler, interval and cron triggers, jitter, overrun, rate limits
│   ├── alerting/             # rules, suppression, routing, recipients, channels
│   ├── diagnostics/          # environment report, resolver classification
│   ├── net/                  # proxy tunnel, TLS and DNS helpers
│   ├── core/
│   │   ├── models/           # profile, proxy, resolver, target, result, state, certificate, event, alert, user
│   │   ├── db/               # base repository, adapters, repositories, specs, migrations
│   │   └── errors.py
│   └── common/               # logger, time, IDs, redaction
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── load/
│   └── fixtures/
├── logs/                     # runtime, not committed
└── var/                      # runtime: run/ (pid files), heartbeat/, buffer/; not committed
```

### Commands

```
ampnetwork config validate
ampnetwork diagnose
ampnetwork dns classify [<address>] [--all] [--write]
ampnetwork profile list
ampnetwork profile show <name> --resolved
ampnetwork proxy list
ampnetwork probe start --profile <name> [--once] [--shard N/M]
ampnetwork probe status
ampnetwork check run --target <name> [--check tls]
ampnetwork target import <file> --profile <name>
ampnetwork alerter start
ampnetwork maintenance start
ampnetwork api start
ampnetwork api client create --name <name> --scopes read,write
ampnetwork api client list | disable <client-id>
ampnetwork dashboard start
ampnetwork user add --soeid <id> --name <name> --role admin|readonly
ampnetwork user list | remove <soeid>
ampnetwork db migrate
ampnetwork alert test --recipients <group>
```

## Configuration

### Where settings live

| Setting | File | MongoDB |
|---|---|---|
| Identity, paths, CA bundles, global defaults | `config/app.yaml` | No |
| MongoDB connections, retention, buffering | `config/mongo.yaml` | No |
| Logging | `config/logging.yaml` | No |
| DNS servers and groups | `config/resolvers.yaml` | No |
| Profiles | `config/profiles/*.yaml` | `profiles` collection (names must not clash with files) |
| Proxies | `config/proxies/*.yaml` | No |
| Alerting and recipients | `config/alerting/*.yaml` | No |
| Watchdog | `config/watchdog.env` | No |
| Targets | Optional seed in `config/targets/` | `targets` collection |
| Dashboard users, API clients | No | `allowed_users`, `api_clients` |
| Secrets (passwords, tokens, keys) | No | No (API keys are stored only as hashes) |

- **Secrets** come from environment variables or a secret store; config holds only the *name* of the variable or the *path* to a key file.
- **Locations.** Paths are relative to the project root (`AMPNETWORK_HOME`). `AMPNETWORK_CONFIG_DIR` can point at a different config folder per environment.
- **Reload.** MongoDB profiles and targets are polled and applied without a restart; a file change needs a reload signal.
- **Published view.** Each probe writes its resolved (post-inheritance) profile to MongoDB as a read-only document, so the dashboard and API can show the effective settings.

### `config/app.yaml`

```yaml
app:
  name: ampnetwork
  environment: dev                # dev | uat | prod
  server_id: monitor-01           # identifies this server in results

paths:                            # relative to the project root
  profiles: config/profiles       # folder holding one YAML file per profile
  proxies: config/proxies         # folder holding one YAML file per proxy
  resolvers: config/resolvers.yaml
  alerting: config/alerting
  certs: certs
  templates: templates
  logs: logs
  runtime: var

ca_bundles:                       # every certificate is tested against all of these
  internal: certs/ca/internal-ca-bundle.pem
  public: certs/ca/public-ca-bundle.pem

defaults:                         # same sections as a profile; every profile starts from these
  schedule:
    timezone: UTC
    timeout: 10                   # hard limit per check, seconds
    retries: 1
    failures_before_critical: 3   # flap damping
    jitter: true
    shutdown_grace_seconds: 20
    checks:
      dns:         { every: 60s }
      ping:        { every: 60s }
      tcp:         { every: 60s }
      http:        { every: 60s }
      tls:         { every: 15m }
      dns_zone:    { every: 5m }
      cipher_scan: { cron: "0 2 * * *" }
  network:
    max_concurrency_per_host: 2
  tls:
    expect_trust: any             # internal | public | any
    verify_hostname: true
    min_version: TLSv1.2
    warn_days: 30
    crit_days: 7
  cipher_scan:
    enabled: false
    tool: sslyze
    max_concurrency: 2
    required_protocols: [TLSv1.2]
    forbidden_protocols: [SSLv2, SSLv3, TLSv1.0, TLSv1.1]
    forbidden_cipher_patterns: [NULL, EXPORT, RC4, 3DES, MD5, anon]
  heartbeat_seconds: 30

onboarding:                       # new targets that have never been reached
  pending_reminder_days: 7        # remind if still pending after this long

local_certificates:               # the tool's own files under certs/
  warn_days: 30
  check_every: 6h

diagnostics:
  run_at_probe_start: true
  direct_dns_test:                # is DNS straight to the internet open or blocked?
    server: 8.8.8.8
    name: example.org
```

### `config/mongo.yaml`

```yaml
connections:
  default:                        # probes, alerter, maintenance, API (async)
    uri_env: AMPNETWORK_MONGO_URI
    app_name: ampnetwork
    tls:
      enabled: true
      ca_file: certs/ca/mongo-ca.pem
    pool: { min_size: 5, max_size: 100 }
    timeouts_ms: { connect: 5000, server_selection: 5000, socket: 20000 }
    retry_writes: true
    write_concern: majority
  readonly:                       # dashboard: monitoring data (sync, read-only account)
    uri_env: AMPNETWORK_MONGO_URI_READONLY
    app_name: ampnetwork-dashboard
    tls: { enabled: true, ca_file: certs/ca/mongo-ca.pem }
    read_preference: secondaryPreferred
  dashboard_rw:                   # dashboard: allowed_users, access_requests, events only
    uri_env: AMPNETWORK_MONGO_URI_DASHBOARD
    app_name: ampnetwork-dashboard-admin
    tls: { enabled: true, ca_file: certs/ca/mongo-ca.pem }

system:                           # collections that are not written by probes
  connection: default
  database: ampnetworktool
  collections:
    targets: targets
    profiles: profiles
    alerts: alerts
    heartbeats: heartbeats
    rollups: rollups
    locks: locks
    diagnostics: diagnostics
    allowed_users: allowed_users
    access_requests: access_requests
    api_clients: api_clients

results:
  detail: on_change               # on_change | always
  full_detail_every: 1h           # also store full detail at least this often

retention_days:
  results: 30
  events: 365
  alerts: 365
  rollups_hourly: 400
  rollups_daily: 1095
  access_requests: 730

batching:
  max_documents: 1000
  max_wait_ms: 2000

write_buffer:                     # used while MongoDB is unreachable
  enabled: true
  dir: var/buffer
  max_mb: 2000
```

### `config/logging.yaml`

```yaml
level: INFO
format: json                      # json | console
outputs:
  console: { enabled: true }
  file:
    enabled: true
    dir: logs
    filename: "{daemon}-{profile}.log"
    rotate: { when: midnight, keep_days: 14 }
levels:                           # per-module overrides
  src.checks.tls: INFO
  src.core.db: WARNING
redact_keys: [password, credentials, authorization, proxy-authorization, token, key, client_key, uri]
error_events:
  enabled: true                   # ERROR and above are also written as events, so they can be alerted on
  min_level: ERROR
  rate_limit_per_minute: 5        # per identical error
  include_traceback: true
```

### `config/resolvers.yaml`

The maintained list of DNS servers. Add an entry whenever a server is discovered; set `confirmed: true` once the DNS team or a classify run confirms its view.

```yaml
canary_names:                     # used to work out which "phone book" a server holds
  internal_only: app01.internal.example.com
  public_only: api.example.com
  outside: example.org

resolvers:
  - name: dns-int-1
    address: 10.0.0.53
    view: internal                # internal | public | both | unknown
    confirmed: true
    source: "resolv.conf on the monitoring server"
    added: 2026-12-17
    notes: ""
  - name: dns-int-2
    address: 10.0.1.53
    view: internal
    confirmed: true
    source: "resolv.conf on the monitoring server"
    added: 2026-12-17
    notes: ""
  - name: dns-pub-1
    address: 192.0.2.53
    view: public
    confirmed: false              # seen in one manual test; not yet confirmed
    source: "manual nslookup test"
    added: 2026-12-17
    notes: "resolved a public-only name that dns-int-1 could not"

groups:                           # profiles refer to these names
  internal-dns: [dns-int-1, dns-int-2]
  public-dns: [dns-pub-1]

verify:
  every: 24h                      # re-run the canary test and warn if a view has changed
  max_queries_per_second: 200     # default cap per resolver
```

### Proxy: `config/proxies/default.yaml`

One file per proxy; add more as they become known. Profiles and targets refer to a proxy by its `name`.

```yaml
name: default
description: Default outbound proxy
url: "http://proxy.internal.example.com:8080"
auth:
  type: none                      # none | basic | negotiate (Kerberos/NTLM)
  credentials_env: null           # variable name, when the proxy needs a login
resolve_dns: proxy                # proxy | local
connect_timeout: 5
no_proxy:
  - ".internal.example.com"
  - "10.0.0.0/8"
tls_inspection:
  on_detect: warn                 # report it; never treat the proxy's certificate as the target's
  known_issuers: []               # issuer names that mean "this is the proxy's certificate"
  detect_by_trust: true           # also detect when only the internal CA trusts a certificate that should be public
limits:
  max_concurrency: 100
  max_requests_per_second: 200
health_check:
  url: "https://www.example.org/"
  expect_status: 200
  every: 60s
```

### Profile: `config/profiles/internal.yaml`

```yaml
name: internal
description: Systems inside the company network, reached directly
zone: internal
allowed_checks: [dns, dns_zone, ping, tcp, http, tls, cipher_scan]

schedule:
  timezone: UTC
  max_concurrency: 500
  checks:
    tcp: { every: 30s }

dns:
  resolvers: internal-dns         # a group from config/resolvers.yaml
  expect_mode: ip
  ignore_address_changes: false
  query_authoritative: true

proxy:
  use: none

network:
  ping_count: 3
  tcp_connect_timeout: 3

http:
  follow_redirects: true
  max_redirects: 5
  expect_status: [200]

tls:
  expect_trust: internal

cipher_scan:
  enabled: true

mongo:                            # names only; connection details are in mongo.yaml
  connection: default
  database: ampnetworktool
  collections: { results: results, state: state, certificates: certificates, events: events }

alerting:
  enabled: true
  recipients:                     # groups from config/alerting/recipients.yaml
    critical: [platform-ops]
    warning: [platform-ops]
```

### Profile: `config/profiles/dmz.yaml`

```yaml
name: dmz
description: Company systems in the DMZ, reached directly
zone: dmz
allowed_checks: [dns, tcp, http, tls, cipher_scan]

schedule:
  max_concurrency: 200

dns:
  resolvers: internal-dns
  expect_mode: ip

proxy:
  use: none

network:
  tcp_connect_timeout: 5

http:
  follow_redirects: true
  expect_status: [200]

tls:
  expect_trust: any               # report which authority signed it; tighten once known
  crit_days: 14

cipher_scan:
  enabled: true

mongo:
  connection: default
  database: ampnetworktool
  collections: { results: results, state: state, certificates: certificates, events: events }

alerting:
  enabled: true
  recipients:
    critical: [network-ops]
    warning: [network-ops]
```

### Profile: `config/profiles/external.yaml`

```yaml
name: external
description: Internet systems the company does not run (partners, vendors, cloud services)
zone: external
allowed_checks: [dns, dns_zone, http, tls]    # no ping or raw TCP through the proxy

schedule:
  max_concurrency: 100
  checks:
    http: { every: 2m }

dns:
  resolvers: public-dns
  expect_mode: any
  ignore_address_changes: false
  query_authoritative: false      # outbound DNS is blocked; see finding 8

proxy:
  use: default                    # name of a file in config/proxies
  fallback: []                    # other proxy names to try if this one is unhealthy

http:
  follow_redirects: true
  max_redirects: 5
  expect_status: [200]

tls:
  expect_trust: public
  crit_days: 14

cipher_scan:
  enabled: false                  # third-party systems are not ours to scan

mongo:
  connection: default
  database: ampnetworktool
  collections: { results: results, state: state, certificates: certificates, events: events }

alerting:
  enabled: true
  recipients:
    critical: [network-ops]
    warning: [network-ops]
```

### Profile: `config/profiles/akamai.yaml`

```yaml
name: akamai
extends: external
description: Company sites and APIs on the internet, delivered through the Akamai CDN

dns:
  expect_mode: cname
  ignore_address_changes: true    # CDN edge IPs change; do not alert on it
```

### `config/alerting/alerting.yaml`

```yaml
enabled: true
poll_seconds: 10                  # how often the alerter looks for new events
dedupe_minutes: 30                # the same alert is not re-sent inside this window
reminders:
  critical_every_minutes: 120     # repeat while still critical; 0 disables
notify_on_recovery: true
storm_protection:
  max_alerts_per_minute: 20       # above this, alerts are grouped into one summary
  group_by: [profile, cause]
quiet_hours:
  enabled: false
  timezone: UTC
  from: "22:00"
  to: "06:00"
  applies_to: [warning]           # critical alerts are never held
maintenance_windows: []           # e.g. { tags: [prod], from: "...", to: "...", reason: "..." }
delivery:
  retries: 3
  backoff_seconds: [5, 30, 120]
```

### `config/alerting/channels.yaml`

```yaml
channels:
  email:
    type: email
    enabled: true
    smtp_host: smtp.internal.example.com
    smtp_port: 25
    starttls: true
    auth_env: null                # set a variable name if the mail server needs a login
    from: ampnetwork@example.com
    subject_prefix: "[ampnetwork]"
    templates:
      alert: alerts/email_alert.html.j2
      summary: alerts/email_summary.html.j2
      access_request: alerts/access_request.html.j2
      access_decision: alerts/access_decision.html.j2

  teams:                          # parked placeholder; not delivered
    type: teams_api
    enabled: false
    api_url_env: AMPNETWORK_TEAMS_API_URL
    auth:
      client_id_env: AMPNETWORK_TEAMS_CLIENT_ID
      client_secret_env: AMPNETWORK_TEAMS_CLIENT_SECRET
    team: "<team name or ID>"
    channel: "<channel name or ID>"
    templates:
      alert: alerts/teams_message.json.j2
```

### `config/alerting/recipients.yaml`

Named groups of people. Profiles and routes refer to these names.

```yaml
recipients:
  admins:
    description: Tool administrators; receive access requests and alerts about the tool itself
    email: [ampnetwork-admins@example.com]
  platform-ops:
    description: Owners of internal systems
    email: [platform-ops@example.com]
  network-ops:
    description: Owners of DMZ and internet-facing systems
    email: [network-ops@example.com]
```

### `config/alerting/rules.yaml`

```yaml
rules:
  # about a monitored target
  - { name: target-critical,        category: target, severity: critical, when: { event: status_change, to: critical } }
  - { name: target-warning,         category: target, severity: warning,  when: { event: status_change, to: warning } }
  - { name: target-recovered,       category: target, severity: info,     when: { event: status_change, to: ok } }
  - { name: target-pending-long,    category: target, severity: warning,  when: { event: target_pending, for_days: 7 } }
  - { name: cert-expiring,          category: target, severity: warning,  when: { event: cert_expiry, days_left_below: 30 } }
  - { name: cert-expiring-soon,     category: target, severity: critical, when: { event: cert_expiry, days_left_below: 7 } }
  - { name: cert-trust-unexpected,  category: target, severity: warning,  when: { event: cert_trust_mismatch } }
  - { name: cert-pin-changed,       category: target, severity: warning,  when: { event: cert_pin_mismatch } }
  - { name: nameserver-set-changed, category: target, severity: critical, when: { event: nameserver_change } }
  - { name: cipher-policy-violation, category: target, severity: warning, when: { event: cipher_violation } }

  # about the tool and its environment
  - { name: proxy-down,             category: tool, severity: critical, when: { event: status_change, check: proxy_health, to: critical } }
  - { name: tls-inspection-detected, category: tool, severity: warning, when: { event: tls_intercepted } }
  - { name: resolver-disagreement,  category: tool, severity: warning,  when: { event: resolver_disagreement } }
  - { name: resolver-view-changed,  category: tool, severity: warning,  when: { event: resolver_view_mismatch } }
  - { name: daemon-heartbeat-missing, category: tool, severity: critical, when: { event: heartbeat_missing, for_seconds: 180 } }
  - { name: tool-errors,            category: tool, severity: warning,  when: { event: tool_error, count_at_least: 5, within_minutes: 10 } }
  - { name: results-buffering,      category: tool, severity: warning,  when: { event: buffer_growing, above_mb: 100 } }
  - { name: local-cert-expiring,    category: tool, severity: warning,  when: { event: local_cert_expiry, days_left_below: 30 } }

  # administration
  - { name: access-requested,       category: admin, severity: info, when: { event: access_request } }
  - { name: access-decided,         category: admin, severity: info, when: { event: access_decision } }
```

### `config/alerting/routes.yaml`

```yaml
# Routes are read top to bottom. Every matching route applies until one sets stop: true.
# recipients can be:  profile   -> the groups named in the target's profile for that severity
#                     [groups]  -> named groups from recipients.yaml
#                     requester -> the person who submitted an access request
routes:
  - match: { rule: access-requested }
    channel: email
    recipients: [admins]
    stop: true
  - match: { rule: access-decided }
    channel: email
    recipients: requester
    stop: true
  - match: { category: tool }
    channel: email
    recipients: [admins]
    stop: true
  - match: { category: target, severity: [critical, warning, info] }
    channel: email
    recipients: profile
  - match: { category: target, severity: [critical] }
    channel: teams                # disabled placeholder; skipped
    recipients: profile
default:
  channel: email
  recipients: [admins]
```

### `config/dashboard.yaml`

```yaml
connections:
  read: readonly                  # monitoring data
  admin: dashboard_rw             # allowed_users, access_requests, events
refresh_seconds: 30
cache_ttl_seconds: 15
default_time_range: 24h
timezone: UTC
page_size: 50

access:
  collection: allowed_users
  roles: [admin, readonly]
  identity_source: header         # header: SOEID supplied by the sign-in in front of the app
                                  # prompt: visitor types it (development only; not secure)
  identity_header: X-Remote-User
  request_reason_min_chars: 20
```

### `config/api.yaml`

```yaml
host: 0.0.0.0
port: 8443
tls:
  cert_file: certs/server/api.crt
  key_file: certs/server/api.key
auth:
  type: client_credentials
  id_header: X-Client-Id
  key_header: X-Client-Key
  max_failed_per_minute: 10       # per client ID and per source address
  key_expiry_days: 365
rate_limit_per_minute: 600        # per client
scopes: [read, write, run]
```

### `config/watchdog.env`

```
# Daemons that must be running
EXPECTED_DAEMONS="probe-internal probe-dmz probe-external probe-akamai alerter maintenance api dashboard"

MAX_HEARTBEAT_AGE_SECONDS=180
RESTART_DEAD_DAEMONS=true
MAX_RESTARTS_PER_HOUR=3
MIN_FREE_DISK_MB=1024

NOTIFY_EMAIL="ampnetwork-admins@example.com"
NOTIFY_COOLDOWN_MINUTES=30
```

Crontab entry (`deploy/cron/watchdog.cron`):

```
*/5 * * * * <install-dir>/bin/watchdog.sh >> <install-dir>/logs/watchdog.log 2>&1
```

### Targets

A target names its profile and adds only what is unique to it.

Internal host:

```yaml
name: app-prod
profile: internal
host: app01.internal.example.com
enabled: true
tags: [app, prod]
checks:
  dns:  { expect: { ip: 10.0.10.20 } }
  ping: {}
  tcp:  { ports: [22, 8443] }
  http: { url: "https://app01.internal.example.com:8443/health" }
  tls:  { port: 8443 }
  cipher_scan: true
```

DMZ host (we connect to one machine but ask for the public site's certificate):

```yaml
name: dmz-gateway
profile: dmz
host: gw01.dmz.example.com
enabled: true
tags: [dmz]
checks:
  tcp:  { ports: [443] }
  http: { url: "https://gw01.dmz.example.com/health", headers: { Host: "www.example.com" } }
  tls:
    port: 443
    sni: www.example.com                      # the site name to announce
    expect_san: [www.example.com]             # pin: these names must be on the certificate
    expect_issuer: "CN=Example Public CA"     # pin: warn if the issuer changes
  cipher_scan: true
```

Company API delivered through Akamai:

```yaml
name: public-api
profile: akamai
host: api.example.com
enabled: true
tags: [public, akamai]
checks:
  dns:  { expect: { cname: api.example.com.cdn-provider.example } }
  dns_other_views:
    - { profile: internal, expect: nxdomain, every: 5m }
  http: { url: "https://api.example.com/", expect_status: [200, 401, 403] }
  tls:  { port: 443 }
```

Third-party URL (with one setting overridden):

```yaml
name: partner-service
profile: external
host: service.partner.example
enabled: true
tags: [external, third-party]
checks:
  http: { url: "https://service.partner.example/status" }
  tls:  { port: 443, crit_days: 21 }    # per-target override of a profile setting
```

Non-HTTP TLS services (STARTTLS and mutual TLS):

```yaml
name: mail-relay
profile: internal
host: smtp.internal.example.com
checks:
  tcp: { ports: [25] }
  tls: { port: 25, starttls: smtp }
---
name: secure-backend
profile: internal
host: backend.internal.example.com
checks:
  tls:
    port: 9443
    client_cert:
      cert_path: certs/client/backend-client.crt
      key_path:  certs/client/backend-client.key
```

DNS zones:

```yaml
name: zone-internal
profile: internal
dns_zone: internal.example.com
checks:
  dns_zone: { min_nameservers: 2 }
---
name: zone-public
profile: external
dns_zone: example.com
tags: [dns]
checks:
  dns_zone:
    expect_nameservers: [ns1.dns-provider.example, ns2.dns-provider.example]
```

## Documentation

All documentation lives in `docs/` and is written alongside the code, not after it.

```
docs/
├── index.md                  # what the tool is, where to start
├── getting-started.md        # install, first profile, first target, first result
├── architecture.md           # components, data flow, diagrams
├── glossary.md               # network and TLS terms in plain language (DNS, NS, CNAME, SNI, pinning, proxy, ...)
├── configuration/
│   ├── app.md
│   ├── mongo.md
│   ├── logging.md
│   ├── resolvers.md
│   ├── profiles.md
│   ├── proxies.md
│   ├── targets.md
│   ├── alerting.md           # channels, recipients, rules, routes
│   ├── dashboard.md
│   ├── api.md
│   └── watchdog.md
├── checks/                   # one page per check: what it does, settings, result fields, failure causes
├── data-model.md             # every collection, every field, indexes, retention
├── alerting.md               # events, rules, routes, recipients, templates, suppression
├── dashboard.md              # pages, filters, how each chart is calculated
├── api.md                    # endpoints, client ID and key, scopes
├── cli.md
├── operations/
│   ├── install.md
│   ├── daemons.md            # start/stop scripts, systemd units, adding a probe, sharding
│   ├── watchdog.md           # what it checks, the cron entry, what its emails mean
│   ├── discovery.md          # finding DNS servers, classifying them, testing direct DNS, reading the environment report
│   ├── access.md             # adding the first admins, onboarding users, issuing API clients
│   ├── certificates.md       # what lives in certs/, how to add and renew files
│   ├── scaling.md            # the records-per-day formula, limits, tuning, load test results
│   ├── runbook.md            # for every alert rule: what it means, what to check, how to fix
│   ├── troubleshooting.md
│   └── upgrade.md
├── development/
│   ├── adding-a-check.md
│   ├── adding-a-channel.md
│   ├── adding-a-profile.md
│   ├── testing.md
│   └── coding-standards.md
├── security.md               # secrets, certificates, accounts, what is never stored
└── decisions/                # short records of design decisions and why
```

## Acceptance Criteria

### Project structure

- [ ] The project root is `ampnetwork` with `src`, `tests`, `docs`, `config`, `templates`, `certs`, `bin`, `deploy`, `README.md`, and `pyproject.toml`.
- [ ] `src` contains `api`, `cli`, `daemons`, `dashboard`, `checks`, `settings`, `scheduling`, `alerting`, `diagnostics`, `net`, `core`, and `common`.
- [ ] `bin` contains the CLI, start, stop, and status scripts, and the watchdog script.
- [ ] Private keys, credentials, logs, and runtime files are excluded from version control.

### Daemons and scheduling

- [ ] Each profile runs as its own probe daemon, started by profile name; all daemons run on one server.
- [ ] Daemons can be started, stopped, and checked with the `bin/` scripts, and optionally through systemd.
- [ ] A probe runs only the targets of its own profile (and shard).
- [ ] Each check type runs on an interval (`every`) or a clock schedule (`cron`) in the profile's timezone; a target can override it.
- [ ] A run that is still in progress when the next is due is skipped and recorded as an overrun.
- [ ] A second probe for the same profile and shard refuses to start while the first holds the lease.
- [ ] `--once` runs every check once and exits with a status code.
- [ ] On a stop signal, in-flight checks finish or are cancelled within the grace period and results are flushed.
- [ ] Every daemon writes a heartbeat to MongoDB and to a local file at the configured interval.
- [ ] One failing or hanging check never blocks the others; each has a hard timeout.

### Watchdog

- [ ] `bin/watchdog.sh` runs from cron and needs neither Python, MongoDB, nor the alerter.
- [ ] It detects a daemon that is not running and a running daemon whose local heartbeat is stale.
- [ ] It restarts a dead or stuck daemon up to the configured limit per hour, then only reports.
- [ ] It checks free disk space against the configured minimum.
- [ ] It emails the admin address directly, with a cooldown between repeated messages.
- [ ] Every run is written to `logs/watchdog.log`.
- [ ] Its settings are read from `config/watchdog.env`.

### Scale

- [ ] The documentation states the records-per-day formula and the sizing it leads to.
- [ ] A load test at the agreed starting load, and at 5,000 targets (about 20,000 check runs per minute), completes a one-hour run with no overruns, no lost results, and stable memory.
- [ ] Per-resolver, per-proxy, and per-host limits are enforced and visible in the probe's heartbeat.
- [ ] With `results.detail: on_change`, full detail is stored on status change, on failure, and at least once per `full_detail_every`; other runs store compact results.
- [ ] A profile can be split across shard daemons, and every target is run by exactly one shard.
- [ ] Targets can be imported and updated in bulk from a file.
- [ ] Dashboard pages and API lists respond within two seconds at the test scale.

### Profiles

- [ ] The profiles `internal`, `dmz`, `external`, and `akamai` exist, and `akamai` extends `external`.
- [ ] A profile is one YAML file with the sections `allowed_checks`, `schedule`, `dns`, `proxy`, `network`, `http`, `tls`, `cipher_scan`, `mongo`, and `alerting`.
- [ ] Profiles can also be defined in MongoDB; the same name in a file and in MongoDB is a validation error.
- [ ] Every target names exactly one profile; a target with a missing or unknown profile is rejected.
- [ ] A profile can extend one other profile and override only what differs; circular or missing parents are rejected.
- [ ] Settings resolve in the order: built-in defaults → `defaults` → parent profile → profile → target override.
- [ ] A target check that is not in its profile's `allowed_checks` is rejected at validation with a clear message.
- [ ] The CLI can print the effective settings of a profile or a target after inheritance and overrides.
- [ ] A change to a profile applies to all its targets and is recorded as an event.
- [ ] Every result records the profile name and profile version that produced it.
- [ ] Adding a new profile requires no code change.

### Checks

- [ ] DNS record, DNS zone, ping, TCP, HTTP, TLS, cipher scan, and proxy health checks are implemented behind one interface.
- [ ] Targets can be an IP, a hostname, a URL, or a DNS zone.
- [ ] Every result records status (`ok`, `warning`, `critical`, `unknown`), response time, and an error class.
- [ ] HTTP results include the response code and a timing breakdown.
- [ ] All network I/O in checks is asynchronous; blocking tools run in a subprocess.

### Observe and report

- [ ] Connection failures are recorded as "no reply", "refused", or "reset", each with a plain-language hint.
- [ ] A new target is `pending` until its first successful connection, raises no critical alerts while pending, and is listed on the Pending targets page.
- [ ] A target still pending after the configured number of days raises a reminder.
- [ ] Every TLS result records which CA bundle trusts the certificate, or that none does.
- [ ] A certificate trusted by a different authority than the profile's `expect_trust` is a warning; one trusted by none is critical.
- [ ] `ampnetwork diagnose` reports the server's DNS servers and their observed views, whether direct DNS to the internet is open or blocked, each proxy's reachability and TLS inspection finding, and the validity of each certificate file.
- [ ] The environment report is stored in `diagnostics`, refreshed at probe start, and shown on the dashboard.

### DNS servers and records

- [ ] `config/resolvers.yaml` lists every known DNS server with its address, view, confirmed flag, source, and date, and defines named groups.
- [ ] Profiles refer to a resolver group by name; an unknown group is a validation error.
- [ ] `ampnetwork dns classify` tests a server with the canary names and reports its view; `--write` records it.
- [ ] A resolver with view `unknown` is not used for checks; an unconfirmed resolver is used and flagged on the dashboard.
- [ ] The canary test is repeated on the configured interval, and a resolver whose behavior no longer matches its recorded view raises a warning.
- [ ] DNS results record the result code (NOERROR, NXDOMAIN, NODATA, SERVFAIL, REFUSED, timeout) as distinct values.
- [ ] DNS results record the full alias chain and the final addresses.
- [ ] A DNS check supports the expectations `ip`, `cname`, `any`, and `nxdomain`.
- [ ] Resolvers within one group that disagree raise a warning.
- [ ] A target can run an additional DNS check against another profile's resolvers.
- [ ] With `ignore_address_changes: true`, a change of address does not change the target's status.

### DNS zones

- [ ] A zone check reports the NS set and the SOA record as seen through the profile's resolvers.
- [ ] When `expect_nameservers` is set, a missing, extra, or changed name server changes the target's status and creates an event.
- [ ] The addresses of the name servers are recorded, and a change in them is logged as an event.
- [ ] With `query_authoritative: true`, each authoritative server is queried directly, and its response time and SOA serial are recorded.
- [ ] SOA serials that differ between authoritative servers raise a warning.
- [ ] An authoritative server that cannot be reached directly is reported as `unknown`, not `critical`.

### Proxies

- [ ] Each proxy is defined in its own file under `config/proxies/`; the project ships with `default.yaml`, and any number can be added.
- [ ] Profiles and targets refer to proxies by name; a name with no matching file is a validation error.
- [ ] A profile can list fallback proxies; when the proxy in use is unhealthy, the first healthy fallback is used.
- [ ] Every result that went through a proxy records which proxy was used.
- [ ] Addresses matching `no_proxy` are reached directly.
- [ ] Proxy credentials are read from an environment variable or secret store and never appear in config, MongoDB, logs, or results.
- [ ] With `resolve_dns: proxy`, name resolution is left to the proxy, and the result records `resolved_by: proxy`.
- [ ] Proxy unreachable, proxy authentication failed, and tunnel refused are reported as distinct proxy errors.
- [ ] Each proxy has one health check, shared by all profiles that use it.
- [ ] When a proxy is down with no healthy fallback, targets behind it are reported as `unknown` with cause `proxy`, and only the proxy alerts.
- [ ] When a proxy presents its own certificate, the result is a `warning` stating that the target's real certificate was not seen, is marked `intercepted: true`, raises one alert per proxy, and is excluded from the certificate inventory.
- [ ] Each proxy's concurrency and request-rate limits are enforced.

### TLS

- [ ] A profile's `tls` section defines the expected trust, minimum protocol version, hostname verification, and expiry thresholds.
- [ ] CA bundles, client certificates, and the API's certificate are read from `certs/`; a missing file is a validation error.
- [ ] TLS results include protocol, cipher, full chain, subject, SAN, issuer, serial, fingerprint, validity dates, and days to expiry.
- [ ] Certificate details are collected even when validation fails; trust, hostname match, and expiry are separate result fields.
- [ ] Expiry thresholds apply to every certificate in the chain.
- [ ] A negotiated protocol below `min_version` raises a warning.
- [ ] A target can set `port`, `sni`, `starttls`, and `client_cert`.
- [ ] With `sni` set, the check announces that name and judges the hostname match against it.
- [ ] `expect_issuer`, `expect_san`, and `expect_fingerprint` raise a warning and an event when the certificate does not match.
- [ ] TLS checks work through a proxy tunnel when the profile uses a proxy.
- [ ] Client keys are referenced by path and are never stored in MongoDB or written to logs.
- [ ] Certificate files under `certs/` that are close to expiry raise an event.

### Cipher scans

- [ ] A cipher scan runs only when the profile enables it and the target sets `cipher_scan: true`.
- [ ] The scan lists every accepted protocol and cipher.
- [ ] Results are evaluated against the cipher policy, and each violation is listed.
- [ ] Scans respect their own schedule and concurrency limit.

### Storage

- [ ] All data is stored in the `ampnetworktool` database.
- [ ] All profiles write to the same collections, and every probe-written document carries `profile`, `target`, and `check`.
- [ ] Indexes lead with `profile`, and results can be queried and expired per profile.
- [ ] All MongoDB connection settings live in `config/mongo.yaml`; a profile contains only a connection name, a database, and collection names.
- [ ] `pymongo` is the only MongoDB driver: its async API in daemons and the API, its sync API in the dashboard.
- [ ] Driver calls exist only inside `src/core/db`; all other code uses typed repositories.
- [ ] Every stored document is a model with a `schema_version` and its own collection and index definitions.
- [ ] `ampnetwork db migrate` creates missing collections (including time-series options) and indexes.
- [ ] Results are written in batches; range queries are bounded and list queries have a limit.
- [ ] Data expires according to `retention_days`.
- [ ] If MongoDB is unavailable, results buffer to local disk and flush in order on reconnect.
- [ ] Hourly and daily rollups are built per target and check.

### Alerting

- [ ] Alerting is configured by `alerting.yaml`, `channels.yaml`, `recipients.yaml`, `rules.yaml`, and `routes.yaml`, all validated on load.
- [ ] Probes write events only; the alerter daemon is the only component that sends alerts.
- [ ] Rules turn events into alerts with a severity and a category.
- [ ] Recipient groups are defined once and referred to by name; an unknown group in a profile or route is a validation error.
- [ ] Each profile names the recipient groups for its alerts by severity, and an alert about a target is sent to its profile's groups.
- [ ] Access requests and alerts about the tool itself are sent to the `admins` group.
- [ ] The `email` channel delivers alerts with an HTML template.
- [ ] The `teams_api` channel type exists with validated configuration and is disabled; a route that names it sends nothing and raises no error.
- [ ] A new channel type can be added without changing the alerter.
- [ ] The same alert is not re-sent inside the de-duplication window; reminders follow the configured interval.
- [ ] A target goes critical only after N consecutive failures (flap damping), and alerts are sent on status changes, not on every failed run.
- [ ] Quiet hours, maintenance windows, and storm protection suppress or group alerts as configured; critical alerts are never held by quiet hours.
- [ ] A recovery notification is sent when a target returns to `ok`.
- [ ] Every delivery attempt is recorded; a delivery that fails after retries raises a tool error.
- [ ] `ampnetwork alert test --recipients <group>` sends a test alert.

### Logging and error handling

- [ ] Every log line is structured JSON with time, level, daemon, profile, target, check, run ID, error class, and message.
- [ ] Logs go to the console and to rotating files per daemon and profile.
- [ ] Target failures are stored as results; tool failures are stored as error events; the two are never mixed.
- [ ] Log entries at `ERROR` and above are also written as events, rate-limited per identical error.
- [ ] All errors derive from one exception hierarchy with the documented classes.
- [ ] An unexpected exception in a check produces an `unknown` result and an error event with a traceback, and the probe keeps running.
- [ ] MongoDB and alert-delivery calls retry with backoff and a hard stop.
- [ ] Secrets are redacted from logs, events, and results.
- [ ] Daemons and CLI commands exit with documented exit codes.

### Dashboard

- [ ] A Streamlit app provides the pages Request access, Overview, Target detail, Pending targets, DNS, Certificates, Ciphers, Proxies, Alerts and events, Probes and environment, Configuration, and Onboard users.
- [ ] Monitoring data is read with a read-only account.
- [ ] Every monitoring page can be filtered by profile, zone, tag, status, and time range; tables are paged and searchable.
- [ ] Charts for ranges longer than one day read from rollups.
- [ ] Each page shows when its data was last updated and refreshes on the configured interval.
- [ ] A stale or missing daemon heartbeat is shown prominently on every monitoring page.

### Dashboard access

- [ ] The `allowed_users` collection holds one document per user with `soeid` (unique), `name`, `role` (`admin` or `readonly`), and `ts`.
- [ ] A visitor whose SOEID is not in `allowed_users` sees only the Request access page, with a "you need access" message.
- [ ] The request form requires a reason of at least the configured length.
- [ ] Submitting a request stores it in `access_requests` and emails the `admins` group with the requester's details and reason.
- [ ] A visitor with a pending request sees its status and cannot submit a duplicate.
- [ ] An admin can approve or reject a request with a note, and the requester is emailed the decision.
- [ ] An admin can add a user directly (name, SOEID, role), change a role, and remove a user.
- [ ] `readonly` sees the monitoring pages; `admin` also sees Configuration and Onboard users; access is enforced on every page load.
- [ ] The first admins can be added by hand in MongoDB or with `ampnetwork user add`.
- [ ] Every request, decision, and user change is recorded as an event with who did it and when.
- [ ] The dashboard's write account can write only to `allowed_users`, `access_requests`, and `events`.
- [ ] The SOEID source is configurable, and the `prompt` source shows a visible "not secure, development only" notice.

### API

- [ ] The API exposes health, daemons, targets, effective profiles, state, results, certificates, events, alerts, and diagnostics.
- [ ] Every call requires a valid client ID and client key; a missing or wrong pair is rejected and logged.
- [ ] Client keys are stored only as hashes and are displayed once, at creation.
- [ ] Each client has scopes (`read`, `write`, `run`), and a call outside its scopes is rejected.
- [ ] A client can be disabled, and a key expires after the configured period.
- [ ] Failed sign-ins and request rates are limited per client.
- [ ] The API is served over HTTPS only.
- [ ] Targets can be created, updated, enabled, disabled, and bulk-imported, validated by the same models as the config loader.
- [ ] A check can be run on demand, and an alert can be acknowledged or silenced.
- [ ] Every write is recorded as an event with the client ID.

### Documentation

- [ ] `docs/` contains the pages listed under Documentation.
- [ ] Every configuration key is documented with its type, default, and an example.
- [ ] Every check has a page describing its settings, result fields, and failure causes.
- [ ] Every collection and field is documented in the data model.
- [ ] Every alert rule has a runbook entry: what it means, what to check, how to fix.
- [ ] The discovery guide gives the commands for finding and classifying DNS servers and for testing direct DNS.
- [ ] The glossary explains every network and TLS term used, in plain language.
- [ ] The README covers purpose, quick start, and links into `docs/`.
- [ ] No real host names, IP addresses, or credentials appear in the repository, the docs, or this story.

## Build Phases

1. **Foundation:** project skeleton, config loading and validation (`app`, `mongo`, `logging`, resolvers, profiles, proxies), data models, database layer and migrations, logging and error framework, CLI, start/stop scripts.
2. **Probes:** daemon lifecycle, scheduler, rate limits, leases, heartbeats, the `internal` profile, DNS, ping, and TCP checks, results and state, pending targets.
3. **Discovery:** `diagnose`, resolver classification, view verification, the environment report.
4. **HTTP and TLS:** proxy support, fallback, and proxy health; TLS inspection detection; trust reporting; the `dmz`, `external`, and `akamai` profiles; SNI, pins, STARTTLS, client certificates; the certificate inventory.
5. **Alerting:** events, rules, suppression, recipients linked to profiles, routes, the email channel, templates, the alerter daemon; the Teams channel as a disabled placeholder.
6. **Watchdog:** local heartbeat files, `bin/watchdog.sh`, the cron entry.
7. **Dashboard and API:** rollups, the maintenance daemon, the Streamlit pages, `allowed_users` and access requests, the API with client ID and key.
8. **Slow checks:** DNS zone checks and cipher scans with the cipher policy.
9. **Hardening:** tests against fake servers, the disk buffer, sharding, the load test at scale, documentation review.
10. **Later (parked):** Microsoft Teams delivery through the API.

Documentation for each phase is delivered with that phase.

## Open Questions

- **Trusted SOEID.** Where does the dashboard get the visitor's SOEID from? The allow-list only protects the dashboard once the ID comes from a sign-in that the visitor cannot fake.
- **Starting load.** How many targets, and how often should each be checked, on day one? Records per day = targets × checks per target × runs per day; this sets the load-test numbers and the MongoDB sizing.
- **Canary names.** Which internal-only name and which public-only name should the tool use to classify DNS servers?
- **Watchdog mail.** Does the server have a working local mail command for the watchdog's emails?
- **Server outage.** A watchdog on the same server cannot notice that the server itself is down. Is there something outside the server that can?
