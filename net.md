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
