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
4. **External names can sit behind a CDN.** The public API name resolves through a chain of aliases ending at a CDN provider's edge server. The final IP belongs to the CDN and will change by location and over time.
5. **NS records belong to zones, not hosts.** Authoritative-server checks must query the zone (e.g. `example.com`), not an individual host name.
6. **On the proxy path, the proxy resolves the name.** A local NXDOMAIN does not necessarily mean the URL is unreachable through the proxy.
7. **The public company zone has two authoritative name servers.** They hold the master public records and are hosted with an external DNS provider. A change to this set is significant and should be detected.
8. **The monitoring server cannot query public authoritative servers directly.** A direct query to one of them timed out, consistent with outbound DNS (port 53) being blocked by the firewall. Public zones must be checked through the approved resolvers.

These findings are why the tool is built around **profiles**: how an endpoint must be checked (which resolvers, which proxy, which CA certificates, which checks are even possible) depends on where it sits, not on the endpoint itself.

## Solution Overview

### Components

| Component | What it does | Runs as |
|---|---|---|
| Probe | Runs the checks for one profile on its schedule and writes results | One daemon per profile |
| Alerter | Reads events, applies alert rules and routes, delivers alerts | One daemon |
| Maintenance | Builds dashboard rollups, enforces retention, watches daemon heartbeats | One daemon |
| API | Read status and history, manage targets, run a check on demand | Web service |
| Dashboard | Shows status, history, certificates, alerts, and probe health | Streamlit app |
| CLI | Validate config, show effective settings, run one check, start daemons | Command |

### Probes and scheduling

- **A probe is a running profile.** Each profile is launched as its own daemon (`ampnetwork-probe@internal`, `ampnetwork-probe@external`, …) from one systemd template unit.
- **Isolation.** A crash, a slow proxy, or a restart in one profile does not affect the others. A probe can also run on a different server if a zone can only be reached from there.
- **Schedule per check type.** The profile's `schedule` section gives each check type either an interval (`every: 60s`) or a clock time (`cron: "0 2 * * *"`) in a stated timezone. A target can override the schedule of one of its checks.
- **Jitter.** Targets are spread across the interval so they do not all fire in the same second.
- **No pile-up.** If a check is still running when its next run is due, the new run is skipped and recorded as an `overrun`.
- **Single instance.** A probe takes a lease in MongoDB for its profile and probe ID, so two copies cannot run the same checks twice.
- **Run once.** `--once` runs every check one time and exits, for testing or for an external scheduler.
- **Graceful shutdown.** On a stop signal, the probe stops scheduling, lets in-flight checks finish within a grace period, flushes results, and records a stop event.
- **Heartbeat.** Every daemon writes a heartbeat (last run, checks run, errors, buffered results) so a dead or stuck daemon is detectable.

### Technology

| Area | Choice |
|---|---|
| Language | Python 3.12+ |
| Concurrency | `asyncio`, bounded by per-profile concurrency limits |
| DNS | `dnspython` async resolver |
| HTTP | `httpx` async client |
| TCP and TLS | `asyncio` streams, `ssl`, `cryptography` |
| Ping | `icmplib` async |
| Cipher scan | `sslyze` or `testssl.sh`, in a subprocess so it cannot block the event loop |
| MongoDB in daemons and API | Async driver behind a repository layer (see Storage) |
| MongoDB in dashboard | `pymongo` (sync), read-only |
| Config and data models | `pydantic` v2 |
| API | FastAPI + `uvicorn` |
| CLI | Typer |
| Dashboard | Streamlit + Plotly |
| Alert templates | Jinja2 |
| Retries | `tenacity` |
| Cron parsing | `croniter` |
| Logging | Structured JSON logs |
| Tests | `pytest`, `pytest-asyncio`, `testcontainers` |

### Checks

| Check | What it collects |
|---|---|
| `dns` | Per-resolver response time, result code, answers, full alias (CNAME) chain, authoritative flag, match against expectation |
| `dns_zone` | NS and SOA records for a zone, match against the expected name server set, SOA serial per authoritative server |
| `ping` | Reachability, packet loss, latency |
| `tcp` | Port open, connect time |
| `http` | Status code, redirects, optional body match, timing split into DNS, connect, TLS, first byte, total |
| `tls` | Negotiated protocol and cipher, full chain, subject/SAN, issuer, days to expiry, hostname match, trust against the configured CA bundle |
| `cipher_scan` | Every protocol and cipher the server accepts, evaluated against the cipher policy |
| `proxy_health` | Proxy reachable, authentication accepted, a known URL fetched through it, response time |

Every check implements one interface (`run(target, profile) -> Result`) and is registered by name, so a new check type is a new file.

### Profiles

A **profile** is a named set of monitoring settings, stored as one YAML file. It answers "how do we check endpoints of this kind?" Typical profiles are `internal`, `dmz`, `external`, and `external-cdn`.

- **Contents.** A profile has these sections: `allowed_checks`, `schedule`, `dns`, `proxy`, `network`, `http`, `tls`, `cipher_scan`, `mongo`, `alerting`.
- **Targets point to a profile.** Every target names exactly one profile and adds only what is unique to it: the host or URL, ports, and expected values.
- **Inheritance.** A profile can extend one other profile and state only what differs (`external-cdn` extends `external`).
- **Overrides.** A target can override an individual profile setting. Settings resolve in this order: built-in defaults → `defaults` in `app.yaml` → parent profile → profile → target override.
- **One source per profile.** A profile is defined either in a file or in MongoDB. The same name in both places is a validation error.
- **Versioning.** Each profile has a version hash computed from its resolved settings. Every result records the profile name and version that produced it.
- **New profiles need no code.** Adding a profile (for example `partner-vpn`) is adding a YAML file and starting its probe.

### Allowed checks

`allowed_checks` is the list of check types a profile permits for its targets.

- **Why it exists.** Some checks cannot work from some network positions. Ping and arbitrary TCP port checks generally cannot pass through an HTTP proxy, so a proxy-only profile does not allow them.
- **What it prevents.** A target that asks for a check its profile does not allow is rejected at validation with a clear message, instead of running a check that would fail forever and raise false alerts.
- **Policy.** It also states intent: cipher scans are allowed only on profiles for systems the company owns.

| Check | `internal` | `dmz` | `external` | `external-cdn` |
|---|---|---|---|---|
| `dns` | Yes | Yes | Yes | Yes |
| `dns_zone` | Yes | No | Yes | Yes |
| `ping` | Yes | No | No | No |
| `tcp` | Yes | Yes | No | No |
| `http` | Yes | Yes | Yes | Yes |
| `tls` | Yes | Yes | Yes | Yes |
| `cipher_scan` | Yes | Yes | No | No |

### DNS behavior

- **Resolvers come from the profile.** The profile's `dns` section lists the resolvers and labels their view (`internal` or `public`).
- **Result codes recorded separately.** NOERROR, NXDOMAIN, no answer (NODATA), SERVFAIL, REFUSED, and timeout are distinct outcomes.
- **Expectation types** (the profile sets the default mode; the target supplies the value):
  - `ip`: the answer must include a fixed IP (internal hosts).
  - `cname`: the alias chain must include a given name (CDN-fronted names).
  - `any`: any successful answer.
  - `nxdomain`: the name must *not* resolve.
- **Consistency within a profile.** The resolvers of one profile must agree with each other. Differences between profiles with different views are expected and do not alert.
- **Other views.** A target can add a DNS check against another profile's resolvers, e.g. to confirm an external-only name does not resolve internally.
- **CDN names.** With `ignore_address_changes: true`, the observed edge IP is recorded for history but a change in it is not a failure.

### DNS zone behavior

- **Expected name server set.** A zone target can list the name servers it expects. A missing, extra, or changed name server changes the target's status.
- **Two levels of zone check:**
  - *Via resolver* (always): ask the profile's resolvers for the zone's NS and SOA records.
  - *Direct to authoritative* (optional, `query_authoritative: true` in the profile): query each authoritative server itself for the SOA, record its response time, and compare SOA serials between servers.
- **Unreachable authoritative servers.** If the monitoring server cannot reach an authoritative server (firewall), the direct check is reported as `unknown`, not `critical`, and the resolver-level check still runs.
- **External profiles** keep `query_authoritative: false` (see finding 8) unless a firewall exception exists.

### Proxy behavior

- **Defined in the profile.** The profile's `proxy` section says whether a proxy is used and holds all its settings.
- **Bypass list.** Addresses matching `no_proxy` (domain suffixes and IP ranges) are always reached directly.
- **DNS resolution.** With `resolve_dns: proxy`, the proxy resolves the name; the result records `resolved_by: proxy` and a local DNS failure does not fail the check.
- **Authentication.** Credentials come from an environment variable or secret store, never from a profile file or MongoDB.
- **Error separation.** Proxy unreachable, proxy authentication failed, and proxy refused the tunnel are reported as proxy errors, distinct from target failures.
- **Proxy health.** Each distinct proxy has its own health check; profiles that share a proxy share one health check. When a proxy is down, the targets behind it are reported as `unknown` (cause: proxy), not `critical`, so one proxy outage does not produce hundreds of alerts.
- **TLS inspection.** If the proxy decrypts and re-signs TLS traffic, the certificate seen through it is the proxy's, not the target's. The TLS check compares the issuer against `inspection_issuers` and marks such results `intercepted: true`; those certificates are not written to the certificate inventory.

### TLS behavior

- **Defined in the profile.** The profile's `tls` section sets the CA bundle, minimum protocol version, hostname verification, and expiry thresholds.
- **Collect first, judge second.** Certificate details are collected even when validation fails (expired, untrusted, wrong name). Trust, hostname match, and expiry are separate fields in the result.
- **Per-target options** (endpoint-specific, so they live on the target):
  - `port`: any TLS port, not only 443.
  - `sni`: the server name to present, when it differs from the host being connected to.
  - `starttls`: upgrade a plain connection for protocols that need it (`smtp`, `imap`, `ldap`, `postgres`).
  - `client_cert`: paths to a certificate and key for services that require mutual TLS.
  - `expect_issuer` / `expect_san`: optional pins that raise a warning if the issuer or names change.
- **Expiry thresholds.** `warn_days` and `crit_days` apply to every certificate in the chain, not just the leaf.
- **Through a proxy.** The TLS check opens a tunnel (HTTP CONNECT) through the proxy and then performs the handshake with the target.

### Cipher scan behavior

- **Enabled per profile, opt-in per target.** A scan runs only if the profile allows it and the target sets `cipher_scan: true`, and only against systems the company owns or is authorized to scan.
- **Policy.** Results are evaluated against the cipher policy: forbidden protocols, required protocols, and forbidden cipher patterns.
- **Schedule and load.** Scans run on a slow schedule with a low concurrency limit, because each scan makes many connections to the target.

### Storage

- **Connection settings in one place.** `config/mongo.yaml` holds every connection detail (URI variable, TLS, pool, timeouts, retention, buffering). A profile holds only the connection name, the database, and the collection names it writes to.
- **Repository layer.** Business code talks only to typed repositories; driver calls exist only inside `src/core/db`. A repository takes and returns data models, never raw dictionaries.
- **Two adapters.** An async adapter serves the probes, alerter, maintenance daemon, and API. A sync `pymongo` adapter serves the dashboard, because Streamlit is synchronous.
- **Async driver.** The default async adapter uses PyMongo's async API. Motor is deprecated upstream; a Motor adapter can be added behind the same interface if the team standard requires it.
- **Models define the collections.** Each stored document is a `pydantic` model with a `schema_version` and its own collection, time-series, and index definitions. A migration step creates missing collections and indexes.
- **Efficient writes and reads.** Results are written in batches. Range queries are always bounded by time, and list queries always have a limit.
- **MongoDB outage.** Results buffer to local disk and are flushed in order on reconnect; the buffer size is reported in the heartbeat.

| Collection | Purpose | Named in |
|---|---|---|
| `results` | Every check run; time-series with a retention period | Profile |
| `state` | One document per target and check: current status, last change, consecutive failures | Profile |
| `certificates` | One document per certificate seen, keyed by fingerprint | Profile |
| `events` | Status changes, config changes, tool errors, daemon start/stop | Profile |
| `targets` | What to monitor and which profile each target uses | `mongo.yaml` |
| `profiles` | Profiles defined in MongoDB, plus the read-only resolved view of all profiles | `mongo.yaml` |
| `alerts` | Alerts raised, where they were sent, delivery status, acknowledgements | `mongo.yaml` |
| `heartbeats` | One document per daemon with its latest heartbeat | `mongo.yaml` |
| `rollups` | Hourly and daily summaries per target and check, for fast charts | `mongo.yaml` |
| `locks` | Probe leases | `mongo.yaml` |

### Alerting

The flow is: **event → rule → suppression → route → channel → delivery record.**

- **Events are the input.** Probes and daemons write events (status change, certificate expiry threshold crossed, name server set changed, cipher policy violation, tool error, heartbeat missing). The alerter only reads events; probes never send alerts themselves.
- **Rules** decide which events become alerts and with what severity.
- **Suppression** prevents noise: de-duplication, reminders at a fixed interval, quiet hours for non-critical alerts, maintenance windows, and storm protection that groups a burst into one summary.
- **Routes** decide which channels receive an alert, matching on severity, rule, profile, tags, or labels.
- **Channels** deliver it: email, webhook (chat or on-call tools), or a `plugin` channel that hands the alert to an existing alerting framework.
- **Templates.** Each channel renders its message from a Jinja2 template in `templates/alerts/`.
- **Delivery is recorded.** Every attempt, retry, and failure is stored in `alerts`. A delivery that still fails after retries goes to the fallback channel.
- **Recovery.** A recovery notification is sent when a target returns to `ok`.
- **The tool alerts on itself.** Tool errors, a missing heartbeat, and a growing disk buffer are alert rules like any other.
- **Alive signal.** The alerter can send a periodic "alive" message to a channel so an outside system can notice if alerting itself goes silent.

### Logging and error handling

- **Two kinds of failure, never mixed:**
  - *Target failure:* the endpoint is down, slow, or misconfigured. This is a normal result with status `warning` or `critical`.
  - *Tool failure:* the tool itself could not do its job (bad config, bug, MongoDB down, alert delivery failed). This is an error event.
- **Structured logs.** Every log line is JSON with fixed fields: time, level, daemon, profile, target, check, run ID, error class, message. One run ID ties together all lines for one check run.
- **Outputs.** Console (for systemd/journald) and rotating files per daemon and profile under `logs/`.
- **Errors become events.** Log entries at `ERROR` and above are also written to `events`, so alert rules can act on them. Identical errors are rate-limited.
- **Error classes.** One exception hierarchy: `ConfigError`, `CheckError` (`DnsError`, `ConnectError`, `TlsError`, `ProxyError`, `CheckTimeout`), `StorageError`, `AlertDeliveryError`, `SchedulerError`.
- **Nothing escapes a check.** Every check run is wrapped; an unexpected exception produces an `unknown` result plus an error event with the traceback, and the probe keeps running.
- **Retries where they help.** Infrastructure calls (MongoDB, alert delivery) retry with backoff and a hard stop. Check results use the schedule's own retry setting, so a retry is visible in the result.
- **No secrets in logs.** Passwords, tokens, credentials, and connection strings are redacted before a line is written.
- **Clear exits.** The CLI and daemons use documented exit codes (config invalid, cannot reach MongoDB, lease held by another instance).

### Dashboard

A multi-page Streamlit app that only reads from MongoDB, using a read-only account.

| Page | Shows |
|---|---|
| Overview | Counts by status and profile, recent status changes, slowest targets, open alerts |
| Target detail | Status timeline, response-time chart, latest result per check, certificate chain |
| DNS | Resolver response times, resolver disagreements, zone name servers and SOA serials |
| Certificates | Expiry timeline, inventory table, filters by days left, issuer, and profile |
| Ciphers | Policy violations per target, protocols and ciphers accepted |
| Proxies | Proxy health and response time, targets affected by a proxy outage |
| Alerts and events | Alert timeline, delivery status, acknowledgements, event log |
| Probes | Heartbeats, run durations, overruns, tool errors, buffer size |
| Configuration | Effective (resolved) profiles and targets, read-only |

- **Fast charts.** Ranges longer than a day read from `rollups` (availability %, average and 95th-percentile response time, failure count per hour or day).
- **Filters.** Profile, zone, tag, status, and time range on every page.
- **Freshness.** Cached queries with a short lifetime and a configurable auto-refresh; each page shows when its data was last updated.
- **Design.** A consistent modern layout: status cards at the top, charts in the middle, a detail table below, with one color meaning per status.

### API

- **Read:** health, daemons, targets, effective profiles, current state, results history, certificates, events, alerts.
- **Write:** create, update, enable, and disable targets; acknowledge an alert; create a silence; run a check on demand.
- **Rules:** every write is validated with the same models as the config loader and is recorded as an event; access requires authentication.

### Engineering standards

- **Patterns.** Check plugins use a Strategy interface with a registry; alert channels are created by a Factory; repositories and clients are injected, so every component is testable without a live network or MongoDB.
- **Code style.** All code follows the team's file writing standard and typed Python 3.12 conventions.
- **Tests.** Unit tests with mocked adapters and fake DNS/HTTP/TLS servers; integration tests against a real MongoDB in a container.

## Project Layout

```
ampnetwork/
├── README.md
├── pyproject.toml
├── bin/                      # launcher scripts for the CLI and daemons
├── config/
│   ├── app.yaml              # identity, paths, global defaults
│   ├── mongo.yaml            # MongoDB connections and settings
│   ├── logging.yaml          # log format, outputs, error events
│   ├── api.yaml
│   ├── dashboard.yaml
│   ├── profiles/             # one YAML per profile
│   ├── alerting/             # alerting.yaml, channels.yaml, rules.yaml, routes.yaml
│   └── targets/              # optional seed files; targets normally live in MongoDB
├── certs/                    # CA bundles and client certificates (keys are never committed)
│   ├── ca/
│   └── client/
├── templates/
│   ├── alerts/               # Jinja2 alert message templates
│   └── config/               # starter YAML for a new profile or target
├── deploy/
│   └── systemd/              # unit files for the daemons, API, and dashboard
├── docs/                     # documentation (see Documentation)
├── src/
│   ├── api/                  # FastAPI app, routers, dependencies
│   ├── cli/                  # commands
│   ├── daemons/              # probe, alerter, maintenance, shared lifecycle
│   ├── dashboard/            # Streamlit app, pages, components, queries
│   ├── checks/               # one module per check type, plus the registry
│   ├── settings/             # YAML loading, profile inheritance, validation
│   ├── scheduling/           # scheduler, interval and cron triggers, jitter, overrun
│   ├── alerting/             # rules, suppression, routing, channels
│   ├── net/                  # proxy tunnel, TLS and DNS helpers
│   ├── core/
│   │   ├── models/           # profile, target, result, state, certificate, event, alert
│   │   ├── db/               # base repository, adapters, repositories, specs, migrations
│   │   └── errors.py
│   └── common/               # logger, time, IDs, redaction
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── logs/                     # runtime, not committed
└── var/                      # runtime (disk buffer), not committed
```

### Commands

```
ampnetwork config validate
ampnetwork profile list
ampnetwork profile show <name> --resolved
ampnetwork probe start --profile <name> [--once]
ampnetwork probe status
ampnetwork check run --target <name> [--check tls]
ampnetwork alerter start
ampnetwork maintenance start
ampnetwork api start
ampnetwork dashboard start
ampnetwork db migrate
ampnetwork alert test --channel <name>
```

## Configuration

### Where settings live

| Setting | File | MongoDB |
|---|---|---|
| Identity, paths, global defaults | `config/app.yaml` | No |
| MongoDB connections, retention, buffering | `config/mongo.yaml` | No |
| Logging | `config/logging.yaml` | No |
| Profiles | `config/profiles/*.yaml` | `profiles` collection (names must not clash with files) |
| Alerting | `config/alerting/*.yaml` | No |
| Targets | Optional seed in `config/targets/` | `targets` collection |
| Secrets (passwords, tokens, keys) | No | No |

- **Secrets** come from environment variables or a secret store; config holds only the *name* of the variable or the *path* to a key file.
- **Locations.** Paths are relative to the project root (`AMPNETWORK_HOME`). `AMPNETWORK_CONFIG_DIR` can point at a different config folder per environment.
- **Reload.** MongoDB profiles and targets are polled and applied without a restart; a file change needs a reload signal.
- **Published view.** Each probe writes its resolved (post-inheritance) profile to MongoDB as a read-only document, so the dashboard and API can show the effective settings.

### `config/app.yaml`

```yaml
app:
  name: ampnetwork
  environment: dev                # dev | uat | prod
  probe_id: probe-01              # identifies this server in results

paths:                            # relative to the project root
  profiles: config/profiles       # folder holding one YAML file per profile
  alerting: config/alerting
  certs: certs
  templates: templates
  logs: logs
  runtime: var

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
  tls:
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
    pool: { min_size: 2, max_size: 50 }
    timeouts_ms: { connect: 5000, server_selection: 5000, socket: 20000 }
    retry_writes: true
    write_concern: majority
  readonly:                       # dashboard (sync, read-only account)
    uri_env: AMPNETWORK_MONGO_URI_READONLY
    app_name: ampnetwork-dashboard
    tls:
      enabled: true
      ca_file: certs/ca/mongo-ca.pem
    read_preference: secondaryPreferred

system:                           # collections that do not belong to one profile
  connection: default
  database: ampnetwork
  collections:
    targets: targets
    profiles: profiles
    alerts: alerts
    heartbeats: heartbeats
    rollups: rollups
    locks: locks

retention_days:
  results: 90
  events: 365
  alerts: 365
  rollups: 730

batching:
  max_documents: 500
  max_wait_ms: 2000

write_buffer:                     # used while MongoDB is unreachable
  enabled: true
  dir: var/buffer
  max_mb: 500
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
redact_keys: [password, credentials, authorization, proxy-authorization, token, key, uri]
error_events:
  enabled: true                   # ERROR and above are also written as events, so they can be alerted on
  min_level: ERROR
  rate_limit_per_minute: 5        # per identical error
  include_traceback: true
```

### Profile: `config/profiles/internal.yaml`

```yaml
name: internal
description: Hosts on the internal network, reached directly
zone: internal
allowed_checks: [dns, dns_zone, ping, tcp, http, tls, cipher_scan]

schedule:
  timezone: UTC
  max_concurrency: 50
  checks:
    tcp: { every: 30s }

dns:
  view: internal
  resolvers: [10.0.0.53, 10.0.1.53]
  expect_mode: ip
  ignore_address_changes: false
  query_authoritative: true

proxy:
  enabled: false

network:
  ping_count: 3
  tcp_connect_timeout: 3

http:
  follow_redirects: true
  max_redirects: 5
  expect_status: [200]

tls:
  ca_bundle: certs/ca/internal-ca-bundle.pem

cipher_scan:
  enabled: true

mongo:                            # database and collection names only
  connection: default
  database: ampnetwork
  collections:
    results: results
    state: state
    certificates: certificates
    events: events

alerting:
  enabled: true
  labels: { team: platform-ops }  # alert routes can match on these
```

### Profile: `config/profiles/dmz.yaml`

```yaml
name: dmz
description: Hosts in the DMZ, reached directly, presenting public certificates
zone: dmz
allowed_checks: [dns, tcp, http, tls, cipher_scan]

schedule:
  max_concurrency: 20

dns:
  view: internal
  resolvers: [10.0.0.53, 10.0.1.53]
  expect_mode: ip

proxy:
  enabled: false

network:
  tcp_connect_timeout: 5

http:
  follow_redirects: true
  expect_status: [200]

tls:
  ca_bundle: system               # the operating system's public CA store
  crit_days: 14

cipher_scan:
  enabled: true

mongo:
  connection: default
  database: ampnetwork
  collections: { results: results, state: state, certificates: certificates, events: events }

alerting:
  enabled: true
  labels: { team: network-ops }
```

### Profile: `config/profiles/external.yaml`

```yaml
name: external
description: Internet endpoints, reached through the egress proxy
zone: external
allowed_checks: [dns, dns_zone, http, tls]    # no ping or raw TCP through the proxy

schedule:
  max_concurrency: 10
  checks:
    http: { every: 2m }

dns:
  view: public
  resolvers: [192.0.2.53]
  expect_mode: any
  ignore_address_changes: false
  query_authoritative: false      # outbound DNS is blocked; see finding 8

proxy:
  enabled: true
  url: "http://proxy.internal.example.com:8080"
  auth:
    type: basic                   # none | basic | negotiate
    credentials_env: AMPNETWORK_PROXY_CREDENTIALS
  resolve_dns: proxy              # proxy | local
  connect_timeout: 5
  no_proxy:
    - ".internal.example.com"
    - "10.0.0.0/8"
  inspection_issuers:             # issuers that indicate TLS inspection
    - "CN=Corporate Inspection CA"
  health_check:
    url: "https://www.example.org/"
    expect_status: 200
    every: 60s

http:
  follow_redirects: true
  max_redirects: 5
  expect_status: [200]

tls:
  ca_bundle: system
  crit_days: 14

cipher_scan:
  enabled: false                  # third-party systems are not ours to scan

mongo:
  connection: default
  database: ampnetwork
  collections: { results: results, state: state, certificates: certificates, events: events }

alerting:
  enabled: true
  labels: { team: network-ops }
```

### Profile: `config/profiles/external-cdn.yaml`

```yaml
name: external-cdn
extends: external
description: Company endpoints on the internet, served through a CDN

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
  fallback_channel: ops-email
alive_signal:
  enabled: false
  channel: oncall
  every_minutes: 5
```

### `config/alerting/channels.yaml`

```yaml
channels:
  ops-email:
    type: email
    smtp_host: smtp.internal.example.com
    smtp_port: 25
    from: ampnetwork@example.com
    to: [ops-team@example.com]
    template: alerts/email_alert.html.j2
  ops-chat:
    type: webhook
    url_env: AMPNETWORK_CHAT_WEBHOOK_URL
    template: alerts/chat_alert.json.j2
  oncall:
    type: webhook
    url_env: AMPNETWORK_ONCALL_WEBHOOK_URL
    template: alerts/oncall_event.json.j2
  framework:                      # hands alerts to an existing alerting framework
    type: plugin
    entry_point: "src.alerting.channels.custom:FrameworkChannel"
    settings: {}
```

### `config/alerting/rules.yaml`

```yaml
rules:
  - name: target-critical
    when: { event: status_change, to: critical }
    severity: critical
  - name: target-warning
    when: { event: status_change, to: warning }
    severity: warning
  - name: target-recovered
    when: { event: status_change, to: ok }
    severity: info
  - name: cert-expiring
    when: { event: cert_expiry, days_left_below: 30 }
    severity: warning
  - name: cert-expiring-soon
    when: { event: cert_expiry, days_left_below: 7 }
    severity: critical
  - name: proxy-down
    when: { event: status_change, check: proxy_health, to: critical }
    severity: critical
  - name: nameserver-set-changed
    when: { event: nameserver_change }
    severity: critical
  - name: resolver-disagreement
    when: { event: resolver_disagreement }
    severity: warning
  - name: cipher-policy-violation
    when: { event: cipher_violation }
    severity: warning
  - name: daemon-heartbeat-missing
    when: { event: heartbeat_missing, for_seconds: 180 }
    severity: critical
  - name: tool-errors
    when: { event: tool_error, count_at_least: 5, within_minutes: 10 }
    severity: warning
  - name: results-buffering
    when: { event: buffer_growing, above_mb: 100 }
    severity: warning
```

### `config/alerting/routes.yaml`

```yaml
# Every matching route applies, top to bottom, until one sets stop: true.
routes:
  - match: { tags: [third-party] }
    channels: [ops-email]
    stop: true
  - match: { severity: critical }
    channels: [oncall, ops-chat]
  - match: { severity: warning }
    channels: [ops-chat]
  - match: { rule: cert-expiring }
    channels: [ops-email]
  - match: { labels: { team: network-ops }, severity: critical }
    channels: [framework]
default_channels: [ops-chat]
```

### `config/dashboard.yaml` and `config/api.yaml`

```yaml
# dashboard.yaml
connection: readonly
refresh_seconds: 30
cache_ttl_seconds: 15
default_time_range: 24h
timezone: UTC
---
# api.yaml
host: 127.0.0.1
port: 8080
auth:
  type: token
  token_env: AMPNETWORK_API_TOKEN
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

DMZ host (the certificate name differs from the host name):

```yaml
name: dmz-gateway
profile: dmz
host: gw01.dmz.example.com
enabled: true
tags: [dmz]
checks:
  tcp:  { ports: [443] }
  http: { url: "https://gw01.dmz.example.com/health", headers: { Host: "www.example.com" } }
  tls:  { port: 443, sni: www.example.com, expect_san: [www.example.com] }
  cipher_scan: true
```

External, CDN-fronted URL:

```yaml
name: public-api
profile: external-cdn
host: api.example.com
enabled: true
tags: [external, cdn]
checks:
  dns:  { expect: { cname: api.example.com.cdn-provider.example } }
  dns_other_views:
    - { profile: internal, expect: nxdomain, every: 5m }
  http: { url: "https://api.example.com/", expect_status: [200, 401, 403] }
  tls:  { port: 443 }
```

External third-party URL (with one setting overridden):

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
├── glossary.md               # network terms in plain language (DNS, NS, CNAME, SNI, proxy, ...)
├── configuration/
│   ├── app.md
│   ├── mongo.md
│   ├── logging.md
│   ├── profiles.md
│   ├── targets.md
│   └── alerting.md
├── checks/                   # one page per check: what it does, settings, result fields, failure causes
├── data-model.md             # every collection, every field, indexes, retention
├── alerting.md               # events, rules, routes, channels, templates, suppression
├── dashboard.md              # pages, filters, how each chart is calculated
├── api.md
├── cli.md
├── operations/
│   ├── install.md
│   ├── daemons.md            # systemd units, start/stop, adding a probe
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
- [ ] `src` contains `api`, `cli`, `daemons`, `dashboard`, `checks`, `settings`, `scheduling`, `alerting`, `net`, `core`, and `common`.
- [ ] Private keys, credentials, logs, and runtime files are excluded from version control.

### Daemons and scheduling

- [ ] Each profile runs as its own probe daemon, started by profile name from one systemd template unit.
- [ ] A probe runs only the targets of its own profile.
- [ ] Each check type runs on an interval (`every`) or a clock schedule (`cron`) in the profile's timezone; a target can override it.
- [ ] A run that is still in progress when the next is due is skipped and recorded as an overrun.
- [ ] A second probe for the same profile and probe ID refuses to start while the first holds the lease.
- [ ] `--once` runs every check once and exits with a status code.
- [ ] On a stop signal, in-flight checks finish or are cancelled within the grace period and results are flushed.
- [ ] Every daemon writes a heartbeat at the configured interval.
- [ ] One failing or hanging check never blocks the others; each has a hard timeout.

### Profiles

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

### DNS records

- [ ] DNS checks use the resolvers of the target's profile.
- [ ] DNS results record the result code (NOERROR, NXDOMAIN, NODATA, SERVFAIL, REFUSED, timeout) as distinct values.
- [ ] DNS results record the full alias chain and the final addresses.
- [ ] A DNS check supports the expectations `ip`, `cname`, `any`, and `nxdomain`.
- [ ] Resolvers within one profile that disagree raise a warning.
- [ ] A target can run an additional DNS check against another profile's resolvers.
- [ ] With `ignore_address_changes: true`, a change of address does not change the target's status.

### DNS zones

- [ ] A zone check reports the NS set and the SOA record as seen through the profile's resolvers.
- [ ] When `expect_nameservers` is set, a missing, extra, or changed name server changes the target's status and creates an event.
- [ ] The addresses of the name servers are recorded, and a change in them is logged as an event.
- [ ] With `query_authoritative: true`, each authoritative server is queried directly, and its response time and SOA serial are recorded.
- [ ] SOA serials that differ between authoritative servers raise a warning.
- [ ] An authoritative server that cannot be reached directly is reported as `unknown`, not `critical`.

### Proxy

- [ ] A profile's `proxy` section fully defines proxy use for its targets.
- [ ] Addresses matching `no_proxy` are reached directly.
- [ ] Proxy credentials are read from an environment variable or secret store and never appear in config, MongoDB, logs, or results.
- [ ] With `resolve_dns: proxy`, name resolution is left to the proxy, and the result records `resolved_by: proxy`.
- [ ] Proxy unreachable, proxy authentication failed, and tunnel refused are reported as distinct proxy errors.
- [ ] Each distinct proxy has one health check, shared by all profiles that use it.
- [ ] When a proxy is down, targets behind it are reported as `unknown` with cause `proxy`, and only the proxy alerts.
- [ ] A certificate whose issuer matches `inspection_issuers` is marked `intercepted: true` and excluded from the certificate inventory.

### TLS

- [ ] A profile's `tls` section defines the CA bundle, minimum protocol version, hostname verification, and expiry thresholds.
- [ ] TLS results include protocol, cipher, full chain, subject, SAN, issuer, serial, validity dates, and days to expiry.
- [ ] Certificate details are collected even when validation fails; trust, hostname match, and expiry are separate result fields.
- [ ] Expiry thresholds apply to every certificate in the chain.
- [ ] A negotiated protocol below `min_version` raises a warning.
- [ ] A target can set `port`, `sni`, `starttls`, `client_cert`, `expect_issuer`, and `expect_san`.
- [ ] TLS checks work through a proxy tunnel when the profile uses a proxy.
- [ ] CA bundles and client certificates are read from `certs/`; client keys are referenced by path and are never stored in MongoDB or written to logs.

### Cipher scans

- [ ] A cipher scan runs only when the profile enables it and the target sets `cipher_scan: true`.
- [ ] The scan lists every accepted protocol and cipher.
- [ ] Results are evaluated against the cipher policy, and each violation is listed.
- [ ] Scans respect their own schedule and concurrency limit.

### Storage

- [ ] All MongoDB connection settings live in `config/mongo.yaml`; a profile contains only a connection name, a database, and collection names.
- [ ] Driver calls exist only inside `src/core/db`; all other code uses typed repositories.
- [ ] Daemons and the API use the async adapter; the dashboard uses the sync `pymongo` adapter with a read-only account.
- [ ] Every stored document is a model with a `schema_version` and its own collection and index definitions.
- [ ] `ampnetwork db migrate` creates missing collections (including time-series options) and indexes.
- [ ] Results are written in batches; range queries are bounded and list queries have a limit.
- [ ] Old results, events, alerts, and rollups expire according to `retention_days`.
- [ ] If MongoDB is unavailable, results buffer to local disk and flush in order on reconnect.
- [ ] Hourly and daily rollups are built per target and check.

### Alerting

- [ ] Alerting is configured by `alerting.yaml`, `channels.yaml`, `rules.yaml`, and `routes.yaml`, all validated on load.
- [ ] Probes write events only; the alerter daemon is the only component that sends alerts.
- [ ] Rules turn events into alerts with a severity; routes select channels by severity, rule, profile, tags, or labels.
- [ ] Email, webhook, and plugin channels are supported, and a new channel type can be added without changing the alerter.
- [ ] Each channel renders its message from a template in `templates/alerts/`.
- [ ] The same alert is not re-sent inside the de-duplication window; reminders follow the configured interval.
- [ ] A target goes critical only after N consecutive failures (flap damping), and alerts are sent on status changes, not on every failed run.
- [ ] Quiet hours, maintenance windows, and storm protection suppress or group alerts as configured; critical alerts are never held by quiet hours.
- [ ] A recovery notification is sent when a target returns to `ok`.
- [ ] Every delivery attempt is recorded; a delivery that fails after retries goes to the fallback channel and raises a tool error.
- [ ] Tool errors, a missing daemon heartbeat, and a growing disk buffer raise alerts through the same rules.
- [ ] `ampnetwork alert test --channel <name>` sends a test alert.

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

- [ ] A Streamlit app provides the pages Overview, Target detail, DNS, Certificates, Ciphers, Proxies, Alerts and events, Probes, and Configuration.
- [ ] The dashboard reads MongoDB with a read-only account and never writes.
- [ ] Every page can be filtered by profile, zone, tag, status, and time range.
- [ ] Charts for ranges longer than one day read from rollups.
- [ ] Each page shows when its data was last updated and refreshes on the configured interval.
- [ ] A stale or missing daemon heartbeat is shown prominently on every page.

### API

- [ ] The API exposes health, daemons, targets, effective profiles, state, results, certificates, events, and alerts.
- [ ] Targets can be created, updated, enabled, and disabled through the API, validated by the same models as the config loader.
- [ ] A check can be run on demand, and an alert can be acknowledged or silenced.
- [ ] Every write requires authentication and is recorded as an event.

### Documentation

- [ ] `docs/` contains the pages listed under Documentation.
- [ ] Every configuration key is documented with its type, default, and an example.
- [ ] Every check has a page describing its settings, result fields, and failure causes.
- [ ] Every collection and field is documented in the data model.
- [ ] Every alert rule has a runbook entry: what it means, what to check, how to fix.
- [ ] The glossary explains every network term used, in plain language.
- [ ] The README covers purpose, quick start, and links into `docs/`.
- [ ] No real host names, IP addresses, or credentials appear in the repository, the docs, or this story.

## Build Phases

1. **Foundation:** project skeleton, config loading and validation (`app`, `mongo`, `logging`, profiles), data models, database layer and migrations, logging and error framework, CLI.
2. **Probes:** daemon lifecycle, scheduler, leases, heartbeats, the `internal` profile, DNS, ping, and TCP checks, results and state.
3. **HTTP and TLS:** proxy support and proxy health, the `dmz`, `external`, and `external-cdn` profiles, SNI/STARTTLS/client certificates, the certificate inventory.
4. **Alerting:** events, rules, suppression, routes, channels, templates, the alerter daemon, alerts on tool errors and heartbeats.
5. **Dashboard and API:** rollups, the maintenance daemon, the Streamlit pages, the API.
6. **Slow checks:** DNS zone checks and cipher scans with the cipher policy.
7. **Hardening:** tests against fake servers, the disk buffer, load testing, documentation review.

Documentation for each phase is delivered with that phase.

## Open Questions

- **Starting profiles:** are `internal`, `dmz`, `external`, and `external-cdn` the right first set, or are others needed (partner links, cloud, a second region)?
- **Alerting framework:** is there an existing alerting framework to hand alerts to (through the `plugin` channel), or does this tool deliver them itself? Which channels are needed first?
- **Async driver:** is the PyMongo async API acceptable as the default, or does the team standard require Motor despite its deprecation?
- **Collections:** should all profiles share one set of collections (as shown), or should some profiles write to their own?
- **Dashboard access:** who can view the dashboard, and how do they sign in?
- **API access:** is a token enough, or must the API sit behind the company's sign-in?
- **Resolver views:** which resolvers serve the internal view and which the public view? The second resolver is assumed to be public-view based on one test; confirm with the DNS team.
- **Outbound DNS policy:** confirm with the network team that direct queries to external DNS servers are blocked by policy (finding 8 rests on one timed-out test).
- **Proxy details:** which proxy do external checks use, what authentication does it need (none, basic, or Kerberos/NTLM), and does it resolve names itself?
- **TLS inspection:** does the proxy decrypt and re-sign TLS traffic? If so, can the monitoring server be exempted so it sees the real certificates?
- **CA bundles:** where do we get the internal CA bundle, and how is it kept current?
- **DMZ access:** does the monitoring server reach DMZ hosts directly, and do they present internal or public certificates?
- **Probe placement:** can one server run all probes, or does a zone need its probe on a different server?
- **Scale:** tens, hundreds, or thousands of targets?
