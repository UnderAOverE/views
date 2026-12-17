# Story: ampnetwork — network and TLS monitoring tool

> All host names, domains, and IP addresses in this document are placeholders (`example.com`, private and documentation address ranges). Real values belong only in deployed configuration.

## 1. In plain terms

"I have target A. I want to know a few things about it: its DNS, HTTP, TLS, ciphers, and certificates. Or I want to know whether it is compatible with another endpoint. Show me the results, and tell me when something breaks or changes."

Everything else in this story exists to serve that sentence.

## 2. User story

**As a** platform/operations engineer
**I want** probes that check targets on a schedule, remember what "working" looked like, and store every result
**So that** I can see the health of each target on a dashboard, be alerted when something breaks or changes, and check whether two endpoints can talk to each other.

## 3. Instructions for the implementer

- **Build in phase order** (section 14). A phase is done when its acceptance criteria (section 13) pass, its tests pass, and its documentation is written.
- **Names are normative.** File names, folder names, collection names, field names, config keys, command names, and check type names in this story must be used exactly as written.
- **Profile names are data.** Never hard-code a profile name (`internal`, `cdn`, …) in code. Profiles are discovered from configuration.
- **Do not add features** that are not in this story. Where the story is silent, choose the simplest option that satisfies the acceptance criteria and record the choice in `docs/decisions/`.
- **No real network in tests.** Tests use local fake DNS, HTTP, and TLS servers and a MongoDB test container.
- **No secrets in code or config.** Secrets come from environment variables; config holds only the variable name.
- **Coding conventions.** Python 3.12+, full type hints, `asyncio` for all I/O, `pydantic` v2 models, the repository pattern for storage, structured logging. If the repository contains a coding-standards file, it takes precedence over these conventions.

## 4. Design constraints

Each of these was observed in a real environment and shapes the design:

1. **A DNS answer does not prove a host is up.** Host health needs direct checks (ping, TCP, HTTP).
2. **DNS servers can give different answers for the same name.** Internal and public DNS servers hold different records ("split view"), so a check must be able to say which DNS servers it asks.
3. **"Name does not exist" and "no record of that type" are different results** and must be recorded separately.
4. **A name can resolve through a chain of aliases to a CDN**, whose addresses change by location and over time. Address changes there are normal.
5. **Name-server (NS) records belong to zones, not hosts.**
6. **Through an HTTP proxy, the proxy resolves the name.** A local DNS failure does not mean the URL is unreachable through the proxy.
7. **Direct DNS to the internet may be blocked.** Public names must be checked through approved DNS servers.
8. **Short host names are ambiguous** because machines try a long list of domain endings. Targets are stored with their full name.
9. **Changing what sits in front of an endpoint can break its clients:** a new certificate or key, a removed TLS version or cipher, or new addresses.
10. **Facts collected from other organizations go stale.** The tool must learn what working looks like by observing, not from registers of what others say they depend on.
11. **A proxy may replace a site's certificate with its own** (TLS inspection). The tool must notice this and never record the proxy's certificate as the target's.

## 5. Core concepts

| Term | Meaning |
|---|---|
| Profile | A named description of one part of the network: how to reach things there (DNS servers, proxy, trusted authorities) and what is allowed. One YAML file per profile. |
| Target | One thing to monitor: a host, an IP, or a DNS zone. Belongs to exactly one profile. Stored in MongoDB. |
| Check | One test on a target, with its own type, on/off switch, and schedule. A target has one or more. |
| Result | The record of one run of one check. |
| State | The current status of one check on one target. |
| Known-good | What a check observed while it worked. Later runs are compared with it. |
| Change | A difference between a run and the known-good state, for something that still works. |
| Incident | An ongoing problem on one check, from the moment it goes bad until it recovers. Drives alerting. |
| Mute | A time-limited silence on alerts for a target, check, tag, or profile. |
| Probe | The daemon that runs the checks of one profile. |

## 6. Architecture

### 6.1 Processes

| Process | What it does | How it runs |
|---|---|---|
| Probe | Every 60 seconds: reads the enabled targets of its profile and runs the checks that are due | One daemon per profile |
| Alerter | Every 60 seconds: reads new events, manages incidents, sends alerts | One daemon |
| API | Read status and history; manage targets, mutes, and acknowledgements; run a check on demand | One FastAPI service |
| Dashboard | Shows results; onboards targets and users | One Streamlit app |
| Watchdog | Confirms the daemons are alive, restarts dead ones, emails admins | Cron, every 5 minutes |
| Housekeeping | Builds chart summaries, refreshes the environment report, checks local certificate files | Cron, hourly |

All processes run on one server. With four profiles there are four probe daemons. Scripts in `bin/` are thin wrappers that call code in `src`.

### 6.2 Technology

| Area | Choice |
|---|---|
| Language | Python 3.12+ |
| Concurrency | `asyncio` |
| DNS | `dnspython` (async) |
| HTTP | `httpx` (async) |
| TCP and TLS | `asyncio` streams, `ssl`, `cryptography` |
| Ping | `icmplib` (async) |
| Full TLS version and cipher scan | `sslyze`, run in a subprocess |
| MongoDB in daemons and API | `pymongo` async API |
| MongoDB in dashboard | `pymongo` sync API |
| Models and validation | `pydantic` v2 |
| API | FastAPI + `uvicorn` |
| CLI | Typer |
| Dashboard | Streamlit + Plotly |
| Email | Python standard library (`smtplib`, `email`) |
| Templates | Jinja2 |
| Retries | `tenacity` |
| Cron expressions | `croniter` |
| Tests | `pytest`, `pytest-asyncio`, `testcontainers` |

### 6.3 Project layout

```
ampnetwork/
├── README.md
├── pyproject.toml
├── bin/                      # thin wrappers that call code in src
│   ├── ampnetwork            # the CLI
│   ├── start.sh              # start.sh probe <profile> | alerter | api | dashboard
│   ├── stop.sh
│   ├── status.sh
│   ├── watchdog.sh           # run from cron
│   └── housekeeping.sh       # run from cron
├── config/
│   ├── app.yaml
│   ├── mongo.yaml
│   ├── logging.yaml
│   ├── api.yaml
│   ├── dashboard.yaml
│   ├── watchdog.yaml
│   ├── profiles/             # one YAML per profile
│   ├── proxies/              # one YAML per proxy
│   ├── alerting/             # alerting.yaml, channels.yaml, recipients.yaml
│   └── targets/              # optional seed files; targets live in MongoDB
├── certs/                    # certificate files; private keys are never committed
│   ├── ca/                   # CA bundles used to judge trust
│   ├── staged/               # newly seen issuer and root certificates awaiting admin review
│   ├── client/               # client certificates for mutual TLS, when available
│   └── server/               # the API's own certificate
├── templates/
│   ├── alerts/               # Jinja2 email templates
│   ├── reports/              # comparison report templates
│   └── config/               # starter YAML for a new profile, proxy, or target
├── deploy/
│   ├── systemd/              # optional unit files
│   └── cron/                 # crontab entries for watchdog and housekeeping
├── docs/
├── src/
│   ├── api/                  # FastAPI app, routers, client authentication
│   ├── cli/                  # commands
│   ├── daemons/              # probe, alerter, shared lifecycle
│   ├── dashboard/            # Streamlit app, pages, components, queries, access control
│   ├── checks/               # one module per check type, plus the registry
│   ├── changes/              # known-good state, change detection, snapshots, comparison
│   ├── settings/             # YAML loading, profile inheritance, validation
│   ├── scheduling/           # due calculation, concurrency and rate limits
│   ├── alerting/             # events, incidents, backoff, mutes, recipients, channels
│   ├── mail/                 # email sending, shared by the alerter and the watchdog
│   ├── watchdog/
│   ├── housekeeping/         # rollups, environment report, local certificate checks
│   ├── net/                  # proxy tunnel, TLS and DNS helpers, certificate fetching
│   ├── core/
│   │   ├── models/           # one pydantic model per stored document and per config file
│   │   ├── db/               # base_repository, adapters, repositories, specs, migrations
│   │   └── errors.py
│   └── common/               # logger, time, IDs, redaction
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── load/
│   └── fixtures/
├── logs/                     # runtime, not committed
└── var/                      # runtime: run/, heartbeat/, buffer/, watchdog/; not committed
```

## 7. Behavior

### 7.1 The probe cycle

Each probe daemon repeats this cycle every 60 seconds, aligned to the minute:

1. **Load the profile.** Resolve inheritance and defaults. Reload when the profile's version hash changes.
2. **Read targets.** Read every target in `targets` where `profile` is this profile and `enabled` is true.
3. **Find due checks.** For every check with `enabled: true`, decide whether it is due (7.2).
4. **Skip running checks.** A check whose previous run has not finished is skipped and recorded as an `overrun`.
5. **Run.** Run all due checks concurrently, within the profile's concurrency limit, the per-host limit, and the per-DNS-server and per-proxy rate limits. Every check has a hard timeout.
6. **Record.** For each finished check: write the result, update its state, compare with known-good, write events (7.3, 7.8).
7. **Heartbeat.** Write a heartbeat to `heartbeats` and to `var/heartbeat/probe-<profile>.json`.
8. **Sleep** until the next minute. If a cycle takes longer than 60 seconds, the next starts immediately and a `cycle_overrun` event is written.

Other rules:

- **Single instance.** A probe holds a lease in `locks` for its profile. A second probe for the same profile refuses to start.
- **New and changed targets** are picked up on the next cycle with no restart.
- **`--once`** runs every enabled check once, regardless of schedule, and exits.
- **Graceful stop.** On a stop signal the probe starts no new cycle, lets running checks finish within a grace period, flushes results, and writes a stop event.
- **MongoDB outage.** Results and events are buffered to `var/buffer/` and flushed in order on reconnect.
- **Sharding.** `--shard N/M` makes a probe handle only the targets whose name hashes to shard N of M; each shard holds its own lease.

### 7.2 Schedules

- **Every check must state its schedule.** There is no default. A check without one is rejected.
- **Two forms:** `every` (an interval) or `cron` (a five-field cron expression, evaluated in the configured timezone).
- **Whole minutes.** `every` accepts whole minutes, hours, or days (`1m`, `5m`, `2h`, `1d`). The minimum is `1m`. Seconds are rejected.
- **Due rule for `every`.** A check is due when it has never run, or when `now >= last_started_at + every - 5 seconds`. The 5-second tolerance makes `1m` run on every cycle.
- **Due rule for `cron`.** A check is due when the expression matches the current minute and it has not already run in that minute.

Each check run writes one record, so records per day follow from the schedule:

| Schedule | Records per day |
|---|---|
| `1m` | 1,440 |
| `5m` | 288 |
| `15m` | 96 |
| `1h` | 24 |
| `1d` | 1 |

The tool calculates the expected records per day for a target, a profile, and the whole system from the stored targets.

### 7.3 Check interface, results, and status

**Interface.** Every check type is one class registered by its type name:

```python
class Check(Protocol):
    type: ClassVar[str]

    async def run(
        self,
        target: Target,
        check: CheckConfig,
        profile: ResolvedProfile,
        ctx: CheckContext,          # proxy, DNS helpers, CA bundles, rate limiters, logger
    ) -> CheckResult: ...
```

Adding a check type is adding one module in `src/checks/` and registering it.

**Outcome of one run:** `pass`, `warn`, `fail`, or `unknown`.

- `fail`: the thing being checked is down or wrong (no reply, refused, wrong answer where one was stated, expired certificate).
- `warn`: it works, but something needs attention (certificate close to expiry, untrusted by the expected authority, DNS servers disagree, slow).
- `unknown`: the tool could not tell (proxy down, tool error, cannot reach a side).

**Status of a check (in `state`):**

| Status | Rule |
|---|---|
| `ok` | The last run passed |
| `warning` | The last run was `warn` |
| `critical` | The last `after_failures` runs in a row were `fail` |
| `unknown` | The last run was `unknown` |

- **`after_failures`** comes from the target's `alerting` block, or the profile default.
- **Before the threshold**, a failing check keeps its previous status and counts its failures.
- **Recovery** is the first `pass` after `warning` or `critical`.
- **Lifecycle.** A check is `pending` until its first `pass`, then `active`. A `pending` check never becomes `critical` and never opens an incident; its failures are recorded with a plain hint ("never reached; a firewall rule may still be needed").
- **Every status change** writes a `status_change` event.

**Two kinds of failure are never mixed.** A target problem is a result. A tool problem (bug, bad config, MongoDB down) is a `tool_error` event; an unexpected exception inside a check produces an `unknown` result plus a `tool_error` event with the traceback, and the probe keeps running.

**Connection failures are classified** as `no_reply` (timeout: host down or firewall), `refused` (host up, port closed), or `reset`, each with a plain-language hint in the result.

### 7.4 Check types

Common keys on every check: `type` (required), `id` (optional; generated as `<type>-<n>` when missing), `enabled` (required), `every` or `cron` (one required), `alerting` (optional, default `true`), `timeout`, `retries`.

| Type | Use it for | Options | What the result holds |
|---|---|---|---|
| `dns` | Does this name resolve, and to what? | `record` (default `A`), `nameservers` (list of IPs, or a group name), `expect` | Per DNS server: response code, answers, alias chain, response time; whether the servers agree |
| `dns_server` | Is this DNS server responding? The target's `host` is the server's IP. | `test_names` (list of `{name, expect}`), `tcp` (default `false`), `slow_ms` (default `500`) | Per test name: replied or not, response code, response time, whether the answer matched |
| `dns_zone` | Are this domain's name servers right? The target has `dns_zone`. | `nameservers`, `expect_nameservers`, `min_nameservers` | Name servers and their addresses, SOA record, SOA serial per server when queried directly |
| `ping` | Is the machine reachable? | `count` | Reachable, packet loss, latency |
| `tcp` | Is this port open? | `ports` | Per port: open or not, connect time, failure class |
| `http` | Does it answer over HTTP? | `scheme` (default `https`), `port`, `path` (default `/`), `expect_status`, `expect_body`, `connect_to`, `proxy` | Status code, redirect target, timings (DNS, connect, TLS, first byte, total) |
| `tls` | What certificate and TLS does it present? Host and port only. | `port` (default `443`), `sni`, `connect_to`, `starttls`, `client_cert`, `expect_issuer`, `expect_san`, `expect_fingerprint`, `expect_public_key`, `warn_days`, `crit_days`, `proxy` | Negotiated TLS version and cipher, full chain, names, issuer, root authority, certificate fingerprint, public-key pin, days to expiry, hostname match, which CA bundle trusts it, whether a client certificate is requested |
| `cipher_scan` | Which TLS versions and ciphers does it accept? | `port`, `sni`, `connect_to`, `starttls` | Every accepted TLS version and cipher; violations of the cipher policy |
| `compatibility` | Can this client talk to this server? | `server`, `client` (7.9) | What each side supports, what they share, verdict, reasons |

Rules for specific checks:

- **`dns`: `nameservers`.** When given, the check asks exactly those servers and no others. When omitted, it uses the profile's default servers. An unknown group name is rejected.
- **`dns`: `expect` is optional.** Without it the check passes whenever the name resolves. Forms: `{ip: <address>}`, `{cname: <name>}` (the alias chain must include it), `any`, `nxdomain` (the name must not resolve).
- **`dns`: response codes** NOERROR, NXDOMAIN, no data, SERVFAIL, REFUSED, and timeout are stored as distinct values.
- **`dns`: disagreement** between the servers asked by one check is a `warn`.
- **`dns_server`: any reply counts as responding,** including "name not found". No reply to any test name is a `fail`. A wrong answer where `expect` is stated, or a reply slower than `slow_ms`, is a `warn`.
- **`dns_zone`:** a missing, extra, or changed name server against `expect_nameservers` is a `fail`. With the profile's `query_authoritative: true`, each name server is also asked directly; one that cannot be reached is `unknown`, and differing SOA serials are a `warn`.
- **`http`: one plain request.** `GET` only, never a request body. The path is `/` unless stated.
- **`http`: `expect_status` is optional.** Without it, any response is a `pass` and the status code becomes part of known-good.
- **`tls`: host and port only.** It performs a handshake and reads the certificate; it makes no HTTP request.
- **`tls`: collect first, judge second.** Certificate details are collected even when validation fails. Trust, hostname match, and expiry are separate result fields.
- **`tls`: expiry.** `warn_days` and `crit_days` apply to every certificate in the chain.
- **`tls`: `connect_to`** connects to that address while still announcing the real host name (SNI). The result records the address used.
- **`tls`: pins.** A mismatch with any `expect_*` value is a `fail` until the target is edited.
- **`tls`: `starttls`** supports `smtp`, `imap`, `ldap`, and `postgres`.
- **`cipher_scan`** runs only where the profile enables it.

### 7.5 Profiles

A profile is one YAML file in `config/profiles/`. Four are shipped:

| Profile | Covers | Reached |
|---|---|---|
| `internal` | Systems inside the organization's network | Directly |
| `dmz` | The organization's systems in the zone between the internal network and the internet | Directly |
| `external` | Internet systems the organization does not run | Through a proxy |
| `cdn` | The organization's own public endpoints, delivered through a CDN | Through a proxy, or directly to a stated address |

- **Sections:** `allowed_checks`, `limits`, `defaults`, `dns`, `proxy`, `network`, `http`, `tls`, `cipher_scan`, `change_detection`, `mongo`, `alerting`.
- **`allowed_checks`** lists the check types permitted in the profile. A target that asks for another type is rejected with a clear message. This exists because some checks cannot work from some positions (ping and raw TCP cannot pass through an HTTP proxy) and because full cipher scans belong only on the organization's own systems.
- **Inheritance.** A profile may `extends` one other profile and state only what differs. Missing or circular parents are rejected.
- **Layering.** Built-in defaults → `defaults` in `app.yaml` → parent profile → profile → target → check.
- **DNS section** is shaped like `resolv.conf`: `nameservers` (default servers), `groups` (named sets a check can ask for), `search` (domain endings), `options` (timeout, attempts).
- **Full names.** `search` is used only at onboarding, to expand a short name once; the full name is shown before saving. Checks never use it at run time.
- **Version.** Each resolved profile has a hash; every result records the profile name and hash.
- **Published.** Each probe writes its resolved profile to `profiles` so the dashboard and API can show it.
- **New profile, no code.** Adding a profile is adding a YAML file and starting a probe for it.

Shipped `allowed_checks`:

| Check | `internal` | `dmz` | `external` | `cdn` |
|---|---|---|---|---|
| `dns` | Yes | Yes | Yes | Yes |
| `dns_server` | Yes | Yes | Yes | Yes |
| `dns_zone` | Yes | No | Yes | Yes |
| `ping` | Yes | No | No | No |
| `tcp` | Yes | Yes | No | No |
| `http` | Yes | Yes | Yes | Yes |
| `tls` | Yes | Yes | Yes | Yes |
| `cipher_scan` | Yes | Yes | No | Yes |
| `compatibility` | Yes | Yes | Yes | Yes |

### 7.6 Proxies

- **One file per proxy** in `config/proxies/<name>.yaml`. The project ships `default.yaml`. Any number can be added.
- **By name.** A profile names its proxy (`proxy.use`), optional `fallback` proxies, or `none`. A check may override with a proxy name or `none`. An unknown name is rejected.
- **Bypass.** Addresses matching the proxy's `no_proxy` list are reached directly.
- **Name resolution.** With `resolve_dns: proxy`, the proxy resolves the name; the result records `resolved_by: proxy`.
- **Tunnel.** TLS and cipher checks open an HTTP CONNECT tunnel through the proxy, then handshake with the target.
- **Errors.** Proxy unreachable, authentication failed, and tunnel refused are distinct proxy errors and produce `unknown` for the target, not `fail`.
- **Health.** The probe checks each proxy it uses on the proxy's own schedule and writes `proxy_down` and `proxy_recovered` events. When a proxy is down and no fallback is healthy, only the proxy alerts; targets behind it are `unknown` with cause `proxy`.
- **Fallback.** When the proxy in use is unhealthy, the first healthy fallback is used and recorded in each result.
- **Limits.** Each proxy has its own concurrency and request-rate limits.

### 7.7 Trust, TLS inspection, and certificates

- **CA bundles** are named in `app.yaml` and live in `certs/ca/`. Every certificate is tested against all of them; the result records which bundle trusts it, or none.
- **Expected trust.** A profile sets `tls.expect_trust` to a bundle name or `any`. Trusted by a different bundle than expected is a `warn`. Trusted by none is a `fail`.
- **TLS inspection.** A certificate seen through a proxy is treated as the proxy's own when its issuer is in the proxy's `known_issuers`, or when only the `internal` bundle trusts it although the profile expects `public`. The result is then a `warn` with the message "the proxy presented its own certificate; the target's real certificate was not seen" and `intercepted: true`. Such results are excluded from the certificate store and from known-good, and one `tls_intercepted` event is written per proxy.
- **Certificate store.** Every certificate seen, and every certificate in its chain, is stored in `certificates` with its details and PEM content. A new certificate is stored on the first check that sees it.
- **Download.** A certificate or its chain can be downloaded as PEM from the dashboard, the API, and the CLI.
- **Missing chain certificates.** When a server does not send a certificate its chain needs, the tool downloads it from the address named in the certificate (through the profile's proxy where one is used) and records the chain as incomplete (`warn`).
- **Trust is never changed automatically.** A newly seen issuer or root certificate is written to `certs/staged/` and a `certificate_staged` event is written. It enters a CA bundle only through an explicit admin action that is recorded.
- **Local files.** Housekeeping checks the expiry of every certificate file under `certs/` and writes a `local_cert_expiry` event when one is close to expiring.

### 7.8 Known-good state and changes

**Learning.** When a check has passed `learn_after_successes` times in a row with the same observed state, that state is saved in `known_good`.

**What is remembered:**

| Check | Fields |
|---|---|
| `dns` | response code, alias chain, addresses |
| `dns_server` | response code and answer per test name |
| `dns_zone` | name servers |
| `tcp` | open ports |
| `http` | status code, redirect target |
| `tls` | certificate fingerprint, public-key pin, issuer, root authority, names, whether a client certificate is requested |
| `cipher_scan` | accepted TLS versions, accepted ciphers |
| `compatibility` | verdict, shared TLS versions, shared ciphers |

**Detecting.** Every later passing or warning run is compared with known-good. A difference seen on `confirm_runs` runs in a row becomes a change.

**On a change, the tool does three things, once:**

1. Writes a record to `changes` with the kind, the old value, the new value, and what it can break.
2. Writes a `change_detected` event, which produces exactly one alert.
3. Makes the new state the known-good state.

There is no review or acceptance step, and a change is never re-announced.

**Change kinds and severity:**

| Kind | Severity | What it can break |
|---|---|---|
| `certificate_renewed_same_key` | info | Clients that pin the exact certificate |
| `public_key_changed` | warning | Clients that pin the key |
| `issuer_changed`, `root_authority_changed` | warning | Clients that pin the authority or do not trust the new one |
| `names_changed` | warning | Clients that use a name no longer covered |
| `tls_version_removed`, `cipher_removed` | warning | Clients that only support what was removed |
| `tls_version_added`, `cipher_added` | info | Nothing; reported for the record |
| `client_certificate_request_changed` | warning | Clients that sign in with a client certificate |
| `addresses_changed` | warning | Clients that allow-list addresses |
| `dns_answer_changed`, `alias_chain_changed` | warning | Everything that uses the name |
| `status_code_changed` | warning | Whatever calls that endpoint |
| `ports_changed`, `name_servers_changed` | warning | Whatever relies on them |
| `compatibility_changed` | warning | The client-and-server pair |

- **Ignored fields.** A profile lists fields that are never changes (`change_detection.ignore`). The `cdn` profile ignores `addresses`.
- **Stated expectations come first.** Where a check states `expect` or a pin, that rule decides pass or fail. Known-good covers everything not stated.
- **Recent changes.** The dashboard lists changes from the last 7 days by default; the full history is kept.
- **Switch.** Change detection can be turned off for a profile, a target, or a check.
- **A change is not a failure.** A failure (target down, certificate expired, pin mismatch) is an incident and follows the alerting backoff (7.10).

### 7.9 Compatibility check

A `compatibility` check answers "can this client talk to this server?" It takes two blocks:

- **`server`:** `host` and `port` (default: the target's), optional `connect_to`, and `owned` (true when the system is the organization's own).
- **`client`:** `name`, and any of: `host` and `port` (the client's own endpoint), `tls_versions`, `ciphers`, `trusts` (a CA bundle name), and `owned`.

How each side is examined:

- **Owned:** a full scan of accepted TLS versions and ciphers.
- **Not owned:** a light look only. One connection per TLS version listed in `compatibility.light_probe_versions`, to see which versions are accepted. No cipher enumeration.
- **Stated values** (`tls_versions`, `ciphers`) are used in place of looking at the endpoint.
- **Host and port only.** No URL is requested on either side.

What is compared, and the verdict:

| Item | Compared how |
|---|---|
| Reachable | Each side that has a host must answer from the monitoring server |
| TLS version | The two sides must share at least one |
| Cipher | They must share at least one, when both lists are known |
| Server certificate | Must be valid and cover the server's name; its root authority is recorded |
| Trust | The root authority must match the client's `trusts`, when stated |
| Client certificate | Whether the server asks for one is recorded |

- **`compatible`** (outcome `pass`): every item that could be compared passed.
- **`not_compatible`** (outcome `fail`): at least one item failed. The reasons are listed.
- **`cannot_tell`** (outcome `unknown`): nothing failed, but a required item could not be compared. The missing information is listed.
- **With no client details,** the check reports what a client needs to connect: accepted TLS versions, accepted ciphers, and the root authority to trust.
- **Limit.** A client's own endpoint is evidence of what that organization's software supports, not proof.

### 7.10 Alerting

**Flow:** probes and cron jobs write events → the alerter turns them into incidents and one-off notices → recipients are chosen → the channel delivers → the delivery is recorded.

**The alerter cycle (every 60 seconds):**

1. Read events not yet handled.
2. `status_change` to `warning` or `critical`: open an incident for that target and check, or raise the severity of the open one.
3. `status_change` to `ok`: close the incident and send one recovery notice, if at least one alert was sent for it.
4. `change_detected`, `access_request`, `access_decision`, `certificate_staged`: send one notice. These never open an incident.
5. Tool events (`proxy_down`, `heartbeat_missing`, `tool_error` bursts, `buffer_growing`, `local_cert_expiry`, `tls_intercepted`, `nameserver_unreachable`): open or close tool incidents.
6. For every open incident whose next alert time has arrived: send, unless it is suppressed.
7. Deliver, record every attempt in `alerts`, and write a heartbeat.

**Backoff for an open incident:**

- Alerts are sent at **0, 15, 30, 60, 120, and 240 minutes** after the incident opened.
- After the 240-minute alert, nothing is sent until **24 hours after the incident opened**. The same sequence then starts again, and again every 24 hours, until the incident closes.
- Each alert is sent on the first alerter cycle at or after its time, and says which alert of which day it is.
- A rise in severity (`warning` to `critical`) sends immediately and restarts the sequence from 0.
- The offsets and the restart period are configuration (`backoff.offsets_minutes`, `backoff.restart_after_hours`).

Example: an incident opens at 02:00. Alerts go out at 02:00, 02:15, 02:30, 03:00, 04:00, and 06:00; then at 02:00, 02:15, 02:30, 03:00, 04:00, and 06:00 the next day; and so on.

**Controls that stop alerts** (all leave the check running and the dashboard accurate, except the last):

| Control | Effect | Ends |
|---|---|---|
| Acknowledge an incident | No further alerts for that incident | When the incident closes; the next incident alerts normally |
| Mute a target, check, tag, or profile | No alerts while the mute is active | At its end time, which is required |
| `alerting: false` on a check | That check never alerts | When switched back on |
| `alerting.enabled: false` on a target | That target never alerts | When switched back on |
| `alerting.enabled: false` on a profile, or globally | Nothing in scope alerts | When switched back on |
| `enabled: false` on a check or target | It does not run at all | When switched back on |

- **No catch-up.** An alert that falls due while suppressed is recorded as suppressed and skipped. When the suppression ends, the next scheduled alert is sent; missed ones are not.
- **Admins only** may acknowledge, mute, and flip the switches, from the dashboard, the API, or the CLI. Every use is recorded with who, when, and why.
- **Visibility.** Acknowledged, muted, alert-off, and disabled items are marked wherever they are listed.

**Time to first alert** for a failure: the check's interval × the target's `after_failures`, plus up to 60 seconds. A check every 5 minutes with `after_failures: 3` alerts about 11 minutes after its first failed run.

**Severity:** `critical` and `warning` come from the status. Change notices use the severity of their kind (7.8). Tool incidents use the severities in `alerting.yaml`.

**Recipients:**

- `recipients.yaml` defines named groups with email addresses.
- Each profile names the groups that receive its alerts, per severity (`critical`, `warning`, `info`).
- Alerts and change notices about a target go to its profile's groups.
- Tool incidents, staged certificates, and access requests go to the `admins` group. Access decisions go to the requester.
- An unknown group name anywhere is a validation error.

**Channels:**

- `email` is required and is the only channel that delivers. It uses Jinja2 HTML templates.
- `chat_api` is a parked placeholder for posting to a team-chat channel through an API. Its configuration is validated and it is disabled; a profile may list it and nothing is sent through it.
- Channels are created through a factory, so a new type is a new class.

**Other rules:**

- **Storm protection.** When one cycle would send more than `storm.max_per_cycle` messages to the same group, they are combined into one summary email.
- **Delivery.** Failed deliveries retry with backoff. A delivery that still fails writes a `tool_error` event.
- **Exactly once.** Each event is handled once, and each scheduled alert is identified by incident, day, and offset, so a restart never sends a duplicate.

### 7.11 Cron jobs

**Watchdog** (`bin/watchdog.sh`, every 5 minutes) runs `src/watchdog`. It does not use MongoDB and does not depend on the alerter.

- Checks that each daemon in `watchdog.yaml` is running (pid files in `var/run/`).
- Checks that each daemon's heartbeat file in `var/heartbeat/` is newer than the allowed age; a running daemon with a stale heartbeat is stuck.
- Checks free disk space against a minimum.
- Restarts a dead or stuck daemon through `bin/start.sh`, up to a limit per hour, then only reports.
- Emails the recipient group named in its config, using the mail settings from `channels.yaml`, with a cooldown between repeats.
- Logs every run to `logs/watchdog.log`.

**Housekeeping** (`bin/housekeeping.sh`, hourly) runs `src/housekeeping`.

- Builds hourly and daily rollups per target and check (availability, average and 95th-percentile response time, failure count).
- Refreshes the environment report (same as `ampnetwork diagnose`).
- Checks local certificate files for expiry.
- Writes a `target_pending` event for targets pending longer than the configured days.
- Compares each daemon's MongoDB heartbeat with the allowed age and writes `heartbeat_missing`.

Old data is removed by MongoDB itself through expiry indexes, not by a job.

**Environment report** (`diagnose`): for each profile, whether each DNS server answers; whether direct DNS to the internet is open or blocked; for each proxy, whether it is reachable, whether authentication works, and whether it inspects TLS; whether each CA bundle and certificate file is readable and valid.

### 7.12 Dashboard

| Page | Shows | Role |
|---|---|---|
| Request access | A "you need access" message and a request form | Anyone not in `allowed_users` |
| Overview | Counts by status and profile, open incidents, recent changes, slowest targets | `readonly`, `admin` |
| Targets | Searchable list; per target: each check's status, timeline, response-time chart, latest result, known-good state | `readonly`, `admin` |
| Pending | Targets never reached, how long, and what was observed | `readonly`, `admin` |
| Changes | Changes in the last 7 days by default: kind, old and new values, what each can break; baselines and side-by-side comparison | `readonly`, `admin` |
| Compatibility | Each client-and-server pair: verdict, what each side supports, what they share, reasons | `readonly`, `admin` |
| DNS | DNS servers per profile and their health, response times, disagreements, zones | `readonly`, `admin` |
| Certificates | Expiry timeline, inventory, which bundle trusts each, PEM download, staged certificates | `readonly`, `admin` |
| Ciphers | Accepted TLS versions and ciphers per target, policy violations | `readonly`, `admin` |
| Proxies | Health, response time, TLS inspection findings, targets affected by an outage | `readonly`, `admin` |
| Incidents | Open and closed incidents, alerts sent and suppressed, next alert time; acknowledge and mute | `readonly` view, `admin` actions |
| Probes | Heartbeats, cycle durations, overruns, tool errors, buffer size, expected records per day, environment report | `readonly`, `admin` |
| Onboard targets | Add, edit, disable, and bulk-upload targets | `admin` |
| Onboard users | Pending access requests; add, change, remove users | `admin` |
| Configuration | Resolved profiles and proxies, read-only | `admin` |

- **Filters** on every monitoring page: profile, tag, check type, status, time range. Tables are paged and searchable.
- **Charts** for ranges longer than one day read from `rollups`.
- **Freshness.** Each page shows when its data was last updated and refreshes on the configured interval.
- **Stale probes.** A missing or stale daemon heartbeat is shown on every monitoring page.
- **Data access.** Monitoring data is read with a read-only MongoDB account. A second account can write only to `targets`, `allowed_users`, `access_requests`, and `events`. Acknowledge, mute, "Test now", baseline, and trust actions go through the API.

**Access:**

- `allowed_users` holds `user_id` (unique), `name`, `role` (`admin` or `readonly`), and `ts`.
- The dashboard takes the visitor's `user_id` from the configured identity source and looks it up.
- A visitor not in the collection sees only **Request access**: name, user ID, email, and a required reason. Submitting stores a pending `access_requests` record and writes an `access_request` event. A visitor with a pending request sees its status.
- On **Onboard users** an admin approves or rejects a request with a note, or adds a user directly. Decisions write an `access_decision` event.
- The role is checked on every page load.
- The first admins are inserted by hand or with `ampnetwork user add`.

**Onboard targets (admin only):**

1. **Choose a profile** from the list of available profiles with their descriptions.
2. **See how it monitors.** A read-only panel shows the profile's allowed checks, DNS servers and groups, proxy, expected trust, change-detection settings, and alert recipients.
3. **Describe the target:** name, host name or IP (or DNS zone), default port, tags. A short name is expanded with the profile's search list and the full name is shown for confirmation.
4. **Set alerting:** on or off, and failures before alerting.
5. **Add checks** from the allowed list. Each has an on/off switch, an alerting switch, a required schedule in whole minutes, and its options. A `dns` check offers the profile's default servers, a group, or specific IPs. A `compatibility` check asks for the server details and the client details.
6. **See the cost:** expected records per day and time to first alert.
7. **Validate and test.** The entry is validated with the same models the probes use; errors appear next to the field. **Test now** runs each check once and shows the result without saving.
8. **Save.** The target is written with who and when, and its checks start as `pending`.

Admins can also edit, disable, re-enable, and delete a target (delete asks for confirmation), switch a single check on or off, and upload a file of targets with per-row validation results. Every action writes an event.

### 7.13 API

Every call requires a client ID and client key (headers `X-Client-Id` and `X-Client-Key`) over HTTPS. Keys are stored only as hashes and shown once at creation. Each client has scopes: `read`, `write`, `run`.

| Method and path | Purpose | Scope |
|---|---|---|
| `GET /health`, `GET /daemons` | Service and daemon health | `read` |
| `GET /profiles`, `GET /profiles/{name}` | Resolved profiles | `read` |
| `GET /targets`, `GET /targets/{name}` | List and read targets | `read` |
| `POST /targets`, `PUT /targets/{name}`, `DELETE /targets/{name}` | Create, update, delete | `write` |
| `POST /targets/import` | Bulk create or update from a file | `write` |
| `PATCH /targets/{name}`, `PATCH /targets/{name}/checks/{id}` | Switch `enabled` or `alerting` | `write` |
| `POST /checks/run` | Run a target's checks once (optionally without saving) | `run` |
| `GET /state`, `GET /results`, `GET /rollups` | Status and history | `read` |
| `GET /known-good`, `GET /changes` | Known-good states and changes | `read` |
| `GET /certificates`, `GET /certificates/{fingerprint}/pem` | Inventory and download | `read` |
| `GET /incidents`, `GET /alerts`, `GET /events` | Alerting history | `read` |
| `POST /incidents/{id}/ack` | Acknowledge | `write` |
| `GET /mutes`, `POST /mutes`, `DELETE /mutes/{id}` | Manage mutes | `write` |
| `GET /baselines`, `POST /baselines`, `POST /compare` | Baselines and comparison | `run` |
| `GET /trust/staged`, `POST /trust` | Staged certificates; add one to a bundle | `write` |
| `GET /diagnostics`, `GET /load-estimate` | Environment report and load | `read` |

- Writes are validated with the same models as the config loader and write an event with the client ID.
- Failed sign-ins and request rates are limited per client. A client can be disabled, and keys expire.

### 7.14 Logging and errors

- **Structured logs.** Every line is JSON with: time, level, daemon, profile, target, check, run ID, error class, message. One run ID ties together the lines of one check run.
- **Outputs.** Console and rotating files under `logs/`, one per daemon and profile.
- **Errors become events.** Lines at `ERROR` and above are also written as `tool_error` events, rate-limited per identical error.
- **Exception hierarchy** in `src/core/errors.py`: `AmpNetworkError` → `ConfigError`, `CheckError` (`DnsError`, `ConnectError`, `TlsError`, `ProxyError`, `CheckTimeout`), `StorageError`, `AlertDeliveryError`, `SchedulerError`, `AuthError`.
- **Retries.** MongoDB and email calls retry with backoff and a hard stop. A check's own `retries` are visible in its result.
- **Redaction.** Passwords, tokens, client keys, credentials, and connection strings are removed before a line is written.
- **Exit codes** are documented: config invalid, MongoDB unreachable, lease held, and so on.

### 7.15 Baselines, comparison, and import

- **Snapshot.** A one-time picture of a target: DNS answer and alias chain, addresses, certificate details, accepted TLS versions and ciphers, client certificate request, and HTTP status code.
- **Baseline.** A snapshot saved under a label.
- **Compare.** A baseline against now, or two addresses for the same host name (using `connect_to`). Every difference is listed with its change kind and what it can break.
- **Export.** A comparison can be written as Markdown or CSV.
- **Import targets.** `ampnetwork target import <file>` accepts YAML, or CSV with the columns `name, profile, host, port, checks, every, tags`.
- **Import known-good.** `ampnetwork known-good import <file>` accepts JSON mapping `host:port` to `{fingerprint, public_key, issuer}`, so an existing certificate baseline can be carried over.

## 8. Data model

One database, `ampnetworktool`. All profiles share the same collections. Every model has `schema_version` and declares its collection and indexes; `ampnetwork db migrate` creates what is missing. Code outside `src/core/db` uses typed repositories only.

| Collection | Key fields | Notes |
|---|---|---|
| `targets` | `name` (unique), `profile`, `host` or `dns_zone`, `port`, `enabled`, `tags`, `alerting{enabled, after_failures}`, `checks[]`, `change_detection`, `created_by/at`, `updated_by/at` | Source of what to monitor |
| `results` | `ts`, `meta{profile, target, check_id, check_type, server_id}`, `outcome`, `status`, `duration_ms`, `error_class`, `message`, `summary`, `detail`, `profile_version` | Time-series; expires after `retention_days.results` |
| `state` | `profile`, `target`, `check_id` (unique together), `status`, `lifecycle`, `consecutive_failures`, `last_started_at`, `last_outcome`, `last_change_at`, `running` | One per check |
| `known_good` | `profile`, `target`, `check_id` (unique together), `fields`, `learned_at`, `updated_at` | One per check |
| `changes` | `profile`, `target`, `check_id`, `kind`, `severity`, `old`, `new`, `impact`, `detected_at` | History of changes |
| `events` | `ts`, `type`, `profile`, `target`, `check_id`, `data`, `handled_at` | Input to the alerter; audit trail |
| `incidents` | `profile`, `target`, `check_id`, `category`, `severity`, `opened_at`, `closed_at`, `sent[]`, `suppressed[]`, `next_alert_at`, `acknowledged{by, at, note}` | One per ongoing problem |
| `mutes` | `scope{type, value}`, `starts_at`, `ends_at`, `reason`, `created_by/at` | `type` is `target`, `check`, `tag`, or `profile` |
| `alerts` | `ts`, `incident_id` or `event_id`, `channel`, `recipients`, `subject`, `attempts`, `status` | Delivery records |
| `certificates` | `fingerprint` (unique), `public_key`, `subject`, `names`, `issuer`, `not_before`, `not_after`, `pem`, `seen_on[]`, `first_seen`, `last_seen` | Certificate store |
| `snapshots` | `target`, `label`, `taken_at`, `connect_to`, `data` | Baselines |
| `profiles` | `name`, `version`, `resolved`, `source`, `updated_at` | Published resolved profiles; profiles defined in MongoDB |
| `heartbeats` | `daemon`, `profile`, `ts`, `cycle_ms`, `checks_run`, `overruns`, `errors`, `buffered` | One per daemon |
| `rollups` | `profile`, `target`, `check_id`, `period`, `start`, `availability`, `avg_ms`, `p95_ms`, `failures` | Hourly and daily |
| `diagnostics` | `server_id`, `ts`, `report` | Latest environment report |
| `locks` | `name`, `holder`, `expires_at` | Probe leases |
| `allowed_users` | `user_id` (unique), `name`, `role`, `ts` | Dashboard users |
| `access_requests` | `user_id`, `name`, `email`, `reason`, `status`, `requested_at`, `decided_by/at`, `note` | |
| `api_clients` | `client_id` (unique), `key_hash`, `name`, `scopes`, `enabled`, `expires_at`, `last_used_at` | |

- **Profile identifier.** Every document written about a target carries `profile`; indexes lead with it.
- **Writes** are batched. Range queries are bounded by time; list queries have a limit.
- **Driver.** `pymongo` only: an async adapter for daemons and the API, a sync adapter for the dashboard.

## 9. Configuration files

Secrets are never in these files. Paths are relative to the project root (`AMPNETWORK_HOME`); `AMPNETWORK_CONFIG_DIR` can point to another config folder. Every file is validated on load, and invalid config stops the process with a clear message.

### `config/app.yaml`

```yaml
app:
  name: ampnetwork
  environment: dev                 # dev | uat | prod
  server_id: monitor-01

paths:
  profiles: config/profiles
  proxies: config/proxies
  alerting: config/alerting
  certs: certs
  staged_certs: certs/staged
  templates: templates
  logs: logs
  runtime: var

ca_bundles:                        # every certificate is tested against all of these
  internal: certs/ca/internal-ca-bundle.pem
  public: certs/ca/public-ca-bundle.pem

cycle_seconds: 60                  # how often each probe and the alerter wake up

schedule:
  minimum_every: 1m                # schedules are whole minutes; nothing faster than this
  due_tolerance_seconds: 5
  timezone: UTC                    # for cron schedules

defaults:                          # every profile starts from these
  timeout: 10                      # hard limit per check, seconds
  retries: 1
  after_failures: 3
  shutdown_grace_seconds: 20
  network:
    max_concurrency_per_host: 2
  tls:
    expect_trust: any
    verify_hostname: true
    min_version: TLSv1.2
    warn_days: 30
    crit_days: 7
    fetch_missing_chain: true
  cipher_scan:
    enabled: false
    max_concurrency: 2
    required_protocols: [TLSv1.2]
    forbidden_protocols: [SSLv2, SSLv3, TLSv1.0, TLSv1.1]
    forbidden_cipher_patterns: ["NULL", EXPORT, RC4, 3DES, MD5, anon]
  change_detection:
    enabled: true
    learn_after_successes: 3
    confirm_runs: 2
    ignore: []
  compatibility:
    light_probe_versions: [TLSv1.0, TLSv1.1, TLSv1.2, TLSv1.3]

housekeeping:
  pending_reminder_days: 7
  local_cert_warn_days: 30
  heartbeat_max_age_seconds: 180
  direct_dns_test: { server: 198.51.100.53, name: example.org }
```

### `config/mongo.yaml`

```yaml
connections:
  default:                         # probes, alerter, API, housekeeping (async)
    uri_env: AMPNETWORK_MONGO_URI
    app_name: ampnetwork
    tls: { enabled: true, ca_file: certs/ca/mongo-ca.pem }
    pool: { min_size: 5, max_size: 100 }
    timeouts_ms: { connect: 5000, server_selection: 5000, socket: 20000 }
    retry_writes: true
    write_concern: majority
  readonly:                        # dashboard: monitoring data (sync, read-only account)
    uri_env: AMPNETWORK_MONGO_URI_READONLY
    app_name: ampnetwork-dashboard
    tls: { enabled: true, ca_file: certs/ca/mongo-ca.pem }
  dashboard_rw:                    # dashboard: targets, allowed_users, access_requests, events only
    uri_env: AMPNETWORK_MONGO_URI_DASHBOARD
    app_name: ampnetwork-dashboard-admin
    tls: { enabled: true, ca_file: certs/ca/mongo-ca.pem }

database: ampnetworktool

results:
  detail: on_change                # on_change | always
  full_detail_every: 1h            # also store full detail at least this often

retention_days:
  results: 30
  events: 365
  alerts: 365
  incidents: 1095
  changes: 1095
  rollups_hourly: 400
  rollups_daily: 1095
  access_requests: 730

batching: { max_documents: 1000, max_wait_ms: 2000 }

write_buffer: { enabled: true, dir: var/buffer, max_mb: 2000 }
```

`detail: on_change` means full detail (certificate chain, alias chain, headers) is stored on a status change, on any failure, and at least once per `full_detail_every`. Other runs store only `summary`.

### `config/logging.yaml`

```yaml
level: INFO
format: json                       # json | console
outputs:
  console: { enabled: true }
  file:
    enabled: true
    dir: logs
    filename: "{daemon}-{profile}.log"
    rotate: { when: midnight, keep_days: 14 }
levels: {}                         # per-module overrides, e.g. src.checks.tls: DEBUG
redact_keys: [password, credentials, authorization, proxy-authorization, token, key, client_key, uri]
error_events:
  enabled: true
  min_level: ERROR
  rate_limit_per_minute: 5
  include_traceback: true
```

### `config/proxies/default.yaml`

```yaml
name: default
description: Default outbound proxy
url: "http://proxy.internal.example.com:8080"
auth:
  type: none                       # none | basic | negotiate
  credentials_env: null
resolve_dns: proxy                 # proxy | local
connect_timeout: 5
no_proxy: [".internal.example.com", "10.0.0.0/8"]
tls_inspection:
  known_issuers: []                # issuer names that mean "this is the proxy's certificate"
  detect_by_trust: true
limits: { max_concurrency: 100, max_requests_per_second: 200 }
health_check: { url: "https://www.example.org/", expect_status: 200, every: 2m }
```

### `config/profiles/internal.yaml`

```yaml
name: internal
description: Systems inside the organization's network, reached directly
allowed_checks: [dns, dns_server, dns_zone, ping, tcp, http, tls, cipher_scan, compatibility]

limits:
  max_concurrency: 500

defaults:
  after_failures: 3

dns:                               # shaped like resolv.conf
  nameservers: [10.0.0.53, 10.0.1.53]     # default DNS servers for this profile
  groups: {}                              # named sets a dns check can ask for
  search: [internal.example.com, corp.example.com]   # used once, at onboarding
  options: { timeout: 2, attempts: 2 }
  max_queries_per_second: 200             # per DNS server
  query_authoritative: true

proxy:
  use: none

network:
  ping_count: 3
  tcp_connect_timeout: 3

http:
  follow_redirects: true
  max_redirects: 5

tls:
  expect_trust: internal

cipher_scan:
  enabled: true

change_detection:
  enabled: true

mongo:                             # names only; connection details are in mongo.yaml
  connection: default
  database: ampnetworktool

alerting:
  enabled: true
  channels: [email]
  recipients:
    critical: [platform-ops]
    warning: [platform-ops]
    info: [platform-ops]
```

### `config/profiles/dmz.yaml`

```yaml
name: dmz
description: The organization's systems in the DMZ, reached directly
allowed_checks: [dns, dns_server, tcp, http, tls, cipher_scan, compatibility]
limits: { max_concurrency: 200 }
dns:
  nameservers: [10.0.0.53, 10.0.1.53]
  groups: {}
  search: [dmz.example.com]
  options: { timeout: 2, attempts: 2 }
  max_queries_per_second: 200
proxy: { use: none }
network: { tcp_connect_timeout: 5 }
http: { follow_redirects: true, max_redirects: 5 }
tls: { expect_trust: any, crit_days: 14 }
cipher_scan: { enabled: true }
mongo: { connection: default, database: ampnetworktool }
alerting:
  enabled: true
  channels: [email]
  recipients: { critical: [network-ops], warning: [network-ops], info: [network-ops] }
```

### `config/profiles/external.yaml`

```yaml
name: external
description: Internet systems the organization does not run
allowed_checks: [dns, dns_server, dns_zone, http, tls, compatibility]
limits: { max_concurrency: 100 }
dns:
  nameservers: [192.0.2.53]              # DNS servers that know public names
  groups:
    public: [192.0.2.53]
    internal: [10.0.0.53, 10.0.1.53]
  search: []
  options: { timeout: 3, attempts: 2 }
  max_queries_per_second: 100
  query_authoritative: false             # direct DNS to the internet is blocked
proxy:
  use: default
  fallback: []
http: { follow_redirects: true, max_redirects: 5 }
tls: { expect_trust: public, crit_days: 14 }
cipher_scan: { enabled: false }
mongo: { connection: default, database: ampnetworktool }
alerting:
  enabled: true
  channels: [email]
  recipients: { critical: [network-ops], warning: [network-ops], info: [network-ops] }
```

### `config/profiles/cdn.yaml`

```yaml
name: cdn
extends: external
description: The organization's own public endpoints, delivered through a CDN
allowed_checks: [dns, dns_server, dns_zone, http, tls, cipher_scan, compatibility]
cipher_scan: { enabled: true }
change_detection:
  ignore: [addresses]                    # CDN addresses change; never treat them as a change
```

### `config/alerting/alerting.yaml`

```yaml
enabled: true                      # global switch

backoff:
  offsets_minutes: [0, 15, 30, 60, 120, 240]   # alerts after an incident opens
  restart_after_hours: 24                      # then start the same sequence again

notify_on_recovery: true

storm:
  max_per_cycle: 20                # more than this to one group in one cycle becomes a summary

tool_severity:                     # severity of incidents about the tool itself
  proxy_down: critical
  heartbeat_missing: critical
  tool_error: warning              # opened by 5 errors within 10 minutes
  buffer_growing: warning
  nameserver_unreachable: warning
  tls_intercepted: warning
  local_cert_expiry: warning

routine_change_kinds:              # these change notices are sent as info
  - certificate_renewed_same_key
  - tls_version_added
  - cipher_added

delivery:
  retries: 3
  backoff_seconds: [5, 30, 120]

mutes:
  max_days: 30                     # a mute must end within this many days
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
    auth_env: null
    from: ampnetwork@example.com
    subject_prefix: "[ampnetwork]"
    templates:
      incident: alerts/incident.html.j2
      recovery: alerts/recovery.html.j2
      change: alerts/change.html.j2
      summary: alerts/summary.html.j2
      access_request: alerts/access_request.html.j2
      access_decision: alerts/access_decision.html.j2
      watchdog: alerts/watchdog.html.j2

  chat:                            # parked placeholder; validated, never delivers
    type: chat_api
    enabled: false
    api_url_env: AMPNETWORK_CHAT_API_URL
    auth: { client_id_env: AMPNETWORK_CHAT_CLIENT_ID, client_secret_env: AMPNETWORK_CHAT_CLIENT_SECRET }
    channel: "<channel name or ID>"
    templates: { incident: alerts/chat_message.json.j2 }
```

### `config/alerting/recipients.yaml`

```yaml
recipients:
  admins:
    description: Tool administrators
    email: [ampnetwork-admins@example.com]
  platform-ops:
    description: Owners of internal systems
    email: [platform-ops@example.com]
  network-ops:
    description: Owners of DMZ and internet-facing systems
    email: [network-ops@example.com]
```

### `config/dashboard.yaml`, `config/api.yaml`, `config/watchdog.yaml`

```yaml
# dashboard.yaml
connections: { read: readonly, admin: dashboard_rw }
refresh_seconds: 30
cache_ttl_seconds: 15
default_time_range: 24h
recent_changes_days: 7
timezone: UTC
page_size: 50
access:
  identity_source: header          # header | prompt (prompt is for development only)
  identity_header: X-Remote-User
  request_reason_min_chars: 20
api_client_env: AMPNETWORK_DASHBOARD_API_CLIENT
---
# api.yaml
host: 0.0.0.0
port: 8443
tls: { cert_file: certs/server/api.crt, key_file: certs/server/api.key }
auth:
  id_header: X-Client-Id
  key_header: X-Client-Key
  max_failed_per_minute: 10
  key_expiry_days: 365
rate_limit_per_minute: 600
scopes: [read, write, run]
---
# watchdog.yaml
expected_daemons: [probe-internal, probe-dmz, probe-external, probe-cdn, alerter, api, dashboard]
max_heartbeat_age_seconds: 180
restart: { enabled: true, max_per_hour: 3 }
min_free_disk_mb: 1024
notify: { recipients: [admins], cooldown_minutes: 30 }
```

Crontab (`deploy/cron/ampnetwork.cron`):

```
*/5 * * * * <install-dir>/bin/watchdog.sh     >> <install-dir>/logs/watchdog.log 2>&1
7   * * * * <install-dir>/bin/housekeeping.sh >> <install-dir>/logs/housekeeping.log 2>&1
```

## 10. Target examples

**Required on every target:** `name`, `profile`, `host` (or `dns_zone`), `enabled`, `alerting.enabled`, at least one check.
**Required on every check:** `type`, `enabled`, and `every` (whole minutes, at least `1m`) or `cron`.

**"Tell me about target A"** (DNS, HTTP, TLS, and ciphers on one public endpoint):

```yaml
name: public-site
profile: cdn
host: www.example.com
port: 443
enabled: true
tags: [public]
alerting:
  enabled: true
  after_failures: 2
checks:
  - type: dns
    enabled: true
    every: 5m
  - type: http
    enabled: true
    every: 5m                      # requests https://www.example.com:443/
  - type: tls
    enabled: true
    every: 1h                      # host and port only: handshake and certificate
  - type: cipher_scan
    enabled: true
    cron: "0 2 * * *"              # once a day
```

**HTTP only:**

```yaml
name: partner-status
profile: external
host: service.partner.example
enabled: true
alerting: { enabled: true, after_failures: 3 }
checks:
  - type: http
    enabled: true
    every: 5m
    path: /status
    expect_status: [200]           # optional; without it today's answer becomes known-good
```

**DNS only, through specific DNS servers:**

```yaml
name: public-api-dns
profile: cdn
host: api.example.com
enabled: true
alerting: { enabled: true, after_failures: 3 }
checks:
  - type: dns
    id: public-view
    enabled: true
    every: 5m
    nameservers: [192.0.2.53, 192.0.2.54]      # ask exactly these DNS server IPs
    expect: { cname: api.example.com.cdn-provider.example }
  - type: dns
    id: internal-view
    enabled: true
    every: 15m
    nameservers: internal                      # a group defined in the profile
    expect: nxdomain                           # must not resolve internally
```

**A DNS server** (is it responding, how fast, and correctly?):

```yaml
name: dns-internal-1
profile: internal
host: 10.0.0.53                    # the DNS server's own IP
enabled: true
alerting: { enabled: true, after_failures: 2 }
checks:
  - type: dns_server
    enabled: true
    every: 1m
    test_names:
      - { name: app01.internal.example.com, expect: { ip: 10.0.10.20 } }   # a name it holds itself
      - { name: example.org }                                              # a name it must fetch
```

**Internal host, with one check switched off and one that never alerts:**

```yaml
name: app-prod
profile: internal
host: app01.internal.example.com
enabled: true
tags: [app, prod]
alerting: { enabled: true, after_failures: 2 }
checks:
  - type: ping
    enabled: true
    every: 1m
  - type: tcp
    enabled: true
    every: 2m
    ports: [22, 8443]
  - type: tls
    enabled: true
    every: 30m
    port: 8443
    alerting: false                # checked and shown, but never alerts
  - type: http
    enabled: false                 # kept, but not run
    every: 2m
    port: 8443
    path: /health
```

**A new front, checked before DNS is switched:**

```yaml
name: gateway-new-front
profile: cdn
host: gateway.example.com
enabled: true
alerting: { enabled: false }       # watched on the dashboard during the change
checks:
  - type: tls
    enabled: true
    every: 15m
    connect_to: 203.0.113.20       # the new address; the real host name is still announced
    proxy: none
```

**DNS zone:**

```yaml
name: zone-public
profile: external
dns_zone: example.com
enabled: true
alerting: { enabled: true, after_failures: 2 }
checks:
  - type: dns_zone
    enabled: true
    every: 15m
    expect_nameservers: [ns1.dns-provider.example, ns2.dns-provider.example]
```

**Compatibility** (can this client talk to this server?):

```yaml
name: partner-a-to-gateway
profile: cdn
host: gateway.example.com
port: 443
enabled: true
alerting: { enabled: true, after_failures: 1 }
checks:
  - type: compatibility
    enabled: true
    every: 6h
    server:
      owned: true                  # ours: full scan of TLS versions and ciphers
    client:
      name: partner-a
      host: api.partner-a.example  # optional: the client's own endpoint
      port: 443
      owned: false                 # not ours: one connection per TLS version only
      trusts: public               # optional
```

## 11. Commands

```
ampnetwork config validate
ampnetwork db migrate
ampnetwork diagnose
ampnetwork load estimate [--profile <name>]
ampnetwork profile list | show <name> --resolved
ampnetwork proxy list
ampnetwork probe start --profile <name> [--once] [--shard N/M]
ampnetwork alerter start
ampnetwork api start
ampnetwork dashboard start
ampnetwork watchdog run
ampnetwork housekeeping run
ampnetwork status
ampnetwork target list | show <name> --resolved | import <file> | enable <name> | disable <name>
ampnetwork check run --target <name> [--check <id>] [--connect-to <ip>] [--no-save]
ampnetwork dns test <name> --server <ip>
ampnetwork change list [--days 7] [--target <name>]
ampnetwork known-good show <target> [--check <id>] | import <file>
ampnetwork incident list [--open] | ack <id> --note "<why>"
ampnetwork mute add --target <name> | --check <target>/<id> | --tag <tag> | --profile <name> --until <time> --reason "<why>"
ampnetwork mute list | remove <id>
ampnetwork cert fetch <target> [--chain] --out <file>
ampnetwork trust staged | add <file> --bundle <name> --note "<why>"
ampnetwork baseline capture <target> --label <label> [--connect-to <ip>] | list <target>
ampnetwork compare <target> --baseline <label> | --a <ip> --b <ip> [--report <file>]
ampnetwork user add --user-id <id> --name <name> --role admin|readonly | list | remove <id>
ampnetwork api client create --name <name> --scopes read,write,run | list | disable <client-id>
ampnetwork alert test --recipients <group>
```

## 12. Documentation deliverables

All in `docs/`, written with the code for each phase.

| File or folder | Content |
|---|---|
| `index.md`, `getting-started.md` | What the tool is; install; first profile, target, and result |
| `architecture.md`, `how-a-target-flows.md` | Processes and data flow; one target followed end to end, naming the config file read at each step |
| `glossary.md` | Every network and TLS term used, in plain language |
| `configuration/` | One page per config file; every key with type, default, and example |
| `checks/` | One page per check type: options, result fields, pass/warn/fail rules, failure causes |
| `change-detection.md`, `compatibility.md`, `certificates.md` | Sections 7.7 to 7.9 in full |
| `alerting.md` | Events, incidents, the backoff timeline, the controls, recipients, templates |
| `data-model.md` | Every collection and field, indexes, retention |
| `dashboard.md`, `api.md`, `cli.md` | Pages; endpoints and scopes; commands |
| `operations/` | Install, daemons and cron, watchdog, onboarding targets, finding DNS servers, checking a new front before a change, access, scaling, troubleshooting, upgrade |
| `operations/runbook.md` | For every incident type and change kind: what it means, what to check, what to do |
| `development/` | Adding a check, a channel, a profile; testing; coding standards |
| `security.md` | Secrets, certificates, accounts, why trust is manual |
| `decisions/` | Short records of design decisions |

## 13. Acceptance criteria

### A. Project and configuration

- [ ] The repository matches the layout in 6.3, and every script in `bin/` only calls code in `src`.
- [ ] `ampnetwork config validate` loads every config file and exits non-zero with a clear message naming the file and key on any error.
- [ ] Secrets are read only from the environment variables named in config; no config file, document, log line, or result contains a secret.
- [ ] Private keys, logs, and runtime files are excluded from version control.
- [ ] No code refers to a profile by a hard-coded name.

### B. Probe cycle and schedules

- [ ] One probe daemon runs per profile and wakes every 60 seconds.
- [ ] Each cycle reads the enabled targets of its profile and runs only the enabled checks that are due.
- [ ] A check with `every: 1m` runs on every cycle; one with `every: 5m` runs every fifth cycle.
- [ ] A `cron` check runs once in each minute its expression matches.
- [ ] A check with no schedule, a schedule under one minute, or a schedule not in whole minutes is rejected with a clear message.
- [ ] A check without `enabled`, or a target without `enabled` or `alerting.enabled`, is rejected with a clear message.
- [ ] A disabled check or target is stored and never run.
- [ ] A check still running when next due is skipped and recorded as an overrun.
- [ ] A new or edited target takes effect on the next cycle with no restart.
- [ ] A second probe for the same profile (and shard) refuses to start.
- [ ] `--once` runs every enabled check once and exits with a status code.
- [ ] A stop signal ends the daemon within the grace period with all results flushed.
- [ ] One failing or hanging check never delays the others; each has a hard timeout.
- [ ] With MongoDB unavailable, results and events are buffered to disk and flushed in order on reconnect, with nothing lost.
- [ ] Every cycle writes a heartbeat to MongoDB and to a local file.

### C. Results and status

- [ ] Every run writes one `results` document with outcome, status, duration, error class, message, profile, target, check ID, and profile version.
- [ ] A check becomes `critical` only after `after_failures` consecutive `fail` outcomes, `warning` on a `warn`, and `ok` on the first `pass` after either.
- [ ] A check that has never passed is `pending`, never becomes `critical`, and never opens an incident.
- [ ] Every status change writes a `status_change` event.
- [ ] Connection failures are classified as `no_reply`, `refused`, or `reset`, each with a plain-language hint.
- [ ] An unexpected exception in a check produces an `unknown` result and a `tool_error` event, and the probe keeps running.
- [ ] With `detail: on_change`, full detail is stored on status change, on failure, and at least once per `full_detail_every`.

### D. Checks

- [ ] All nine check types in 7.4 are implemented behind the one interface and registered by type name.
- [ ] `dns` with `nameservers` asks exactly those servers; without it, the profile's defaults; an unknown group is rejected.
- [ ] `dns` records each server's response code, answers, alias chain, and response time, and stores the six response codes as distinct values.
- [ ] `dns` passes without `expect` whenever the name resolves, and supports `ip`, `cname`, `any`, and `nxdomain`.
- [ ] `dns` reports a `warn` when the servers it asked disagree.
- [ ] `dns_server` treats any reply as responding, fails when no test name gets a reply, and warns on a wrong or slow answer.
- [ ] `dns_zone` fails on a missing, extra, or changed name server and warns on differing SOA serials.
- [ ] `ping` and `tcp` record reachability, latency, and per-port results.
- [ ] `http` sends one `GET` with no body to `/` or the stated path, and records the status code and the timing breakdown.
- [ ] `tls` connects to host and port only, makes no HTTP request, and records every field listed in 7.4.
- [ ] `tls` collects certificate details even when validation fails, and applies expiry thresholds to the whole chain.
- [ ] `tls` and `http` honor `connect_to` while announcing the real host name, and record the address used.
- [ ] `tls` supports `sni`, `starttls`, `client_cert`, and the four `expect_*` pins; a pin mismatch is a `fail`.
- [ ] `cipher_scan` lists every accepted TLS version and cipher and every cipher-policy violation, and runs only where the profile enables it.
- [ ] A check type not in the profile's `allowed_checks` is rejected with a clear message.

### E. Profiles and proxies

- [ ] The four shipped profiles load, with `cdn` extending `external`.
- [ ] Settings resolve in the layering order of 7.5, and `ampnetwork profile show --resolved` and `target show --resolved` print the result.
- [ ] A missing or circular parent, or a profile name defined both in a file and in MongoDB, is a validation error.
- [ ] A new profile file works without any code change.
- [ ] Every result records the profile name and version, and each probe publishes its resolved profile.
- [ ] Each proxy is one file; a profile or check naming a proxy with no file is rejected.
- [ ] Addresses matching `no_proxy` are reached directly.
- [ ] With `resolve_dns: proxy`, the result records `resolved_by: proxy` and a local DNS failure does not fail the check.
- [ ] Proxy unreachable, authentication failed, and tunnel refused are distinct errors and give `unknown`, not `fail`.
- [ ] When a proxy is unhealthy, the first healthy fallback is used and recorded; with none, only the proxy alerts.
- [ ] Per-proxy, per-DNS-server, and per-host limits are enforced.

### F. Trust and certificates

- [ ] Every TLS result records which CA bundle trusts the certificate, or none.
- [ ] Trusted by a different bundle than expected is a `warn`; trusted by none is a `fail`.
- [ ] A proxy's own certificate is detected by the rules in 7.7, marked `intercepted: true`, reported as a `warn` with the stated message, and kept out of `certificates` and `known_good`.
- [ ] Every certificate seen is stored with its PEM and can be downloaded from the dashboard, the API, and `ampnetwork cert fetch`.
- [ ] A missing chain certificate is downloaded from the address in the certificate, and the chain is reported as incomplete.
- [ ] A newly seen issuer or root certificate is written to `certs/staged/` with a `certificate_staged` event.
- [ ] No certificate is ever added to a CA bundle without an explicit, recorded admin action.

### G. Known-good and changes

- [ ] After `learn_after_successes` identical passing runs, the fields in 7.8 are saved as known-good.
- [ ] A difference seen on `confirm_runs` consecutive runs writes one `changes` record with kind, old value, new value, and impact.
- [ ] A certificate change is classified separately for the certificate, the public key, the issuer, and the root authority.
- [ ] Each change sends exactly one notice, with severity `info` for routine kinds and `warning` for the others, and is never re-sent.
- [ ] After a change, the new state is the known-good state with no manual step.
- [ ] A field in `change_detection.ignore` never creates a change.
- [ ] Where `expect` or a pin is stated, it decides pass or fail and known-good applies only to other fields.
- [ ] Change detection can be switched off per profile, target, or check.

### H. Compatibility

- [ ] A `compatibility` check accepts the `server` and `client` blocks of 7.9, with server host and port defaulting to the target's.
- [ ] An owned side gets a full scan; a side not owned gets one connection per configured TLS version and no cipher enumeration.
- [ ] Stated TLS versions or ciphers are used in place of looking at the endpoint.
- [ ] The result records, for each item in 7.9, what was compared and the outcome.
- [ ] The verdict is `compatible`, `not_compatible`, or `cannot_tell`, with reasons; `cannot_tell` names what is missing.
- [ ] With no client details, the result states what a client needs to connect.
- [ ] `not_compatible` is a `fail` and follows normal incident alerting.

### I. Alerting

- [ ] The alerter wakes every 60 seconds and handles every new event exactly once, including across a restart.
- [ ] A status change to `warning` or `critical` opens one incident per target and check; a change to `ok` closes it.
- [ ] An open incident sends alerts at 0, 15, 30, 60, 120, and 240 minutes after it opened, each on the first cycle at or after its time.
- [ ] After the 240-minute alert, nothing is sent until 24 hours after the incident opened; the same sequence then repeats, and again every 24 hours, until it closes.
- [ ] The offsets and restart period come from `alerting.yaml`.
- [ ] A rise in severity sends immediately and restarts the sequence.
- [ ] One recovery notice is sent when an incident closes, if at least one alert was sent.
- [ ] Acknowledging an incident stops its alerts until it closes; the next incident on the same check alerts normally.
- [ ] A mute requires an end time, may target a target, check, tag, or profile, and suppresses alerts only while active.
- [ ] `alerting: false` on a check, `alerting.enabled: false` on a target or profile, and the global switch each suppress alerts while leaving checks running and recorded.
- [ ] An alert that falls due while suppressed is recorded as suppressed and is not sent later.
- [ ] Only admins can acknowledge, mute, or flip switches; each use is recorded with who, when, and why.
- [ ] Alerts about a target go to its profile's recipient groups for that severity; tool incidents and access requests go to `admins`.
- [ ] An unknown recipient group is a validation error.
- [ ] Email is delivered with the HTML templates; the `chat_api` channel validates, stays disabled, and sends nothing.
- [ ] More than `storm.max_per_cycle` messages to one group in one cycle are combined into one summary.
- [ ] Every delivery attempt is recorded in `alerts`; a delivery that fails after retries writes a `tool_error` event.
- [ ] `ampnetwork alert test` sends a test message to a group.

### J. Cron jobs

- [ ] The watchdog runs without MongoDB and without the alerter.
- [ ] It detects a daemon that is not running and one whose heartbeat file is stale, restarts it up to the hourly limit, and then only reports.
- [ ] It checks free disk space, emails the configured group with a cooldown, and logs every run.
- [ ] Housekeeping builds hourly and daily rollups, refreshes the environment report, checks local certificate files, flags long-pending targets, and writes `heartbeat_missing` events.
- [ ] Old data is removed by MongoDB expiry indexes according to `retention_days`.
- [ ] `ampnetwork diagnose` reports every item listed under Environment report in 7.11.

### K. Dashboard

- [ ] The pages in 7.12 exist and are limited to the roles shown; the role is enforced on every page load.
- [ ] A visitor not in `allowed_users` sees only Request access; submitting stores the request and notifies admins; a pending request shows its status.
- [ ] An admin can approve or reject a request with a note, and add, change, and remove users.
- [ ] Monitoring pages filter by profile, tag, check type, status, and time range, with paged, searchable tables.
- [ ] Charts over more than one day read from `rollups`.
- [ ] The Changes page shows the last 7 days by default with old value, new value, and impact.
- [ ] The Incidents page shows alerts sent, alerts suppressed, and the next alert time, and lets an admin acknowledge and mute.
- [ ] Acknowledged, muted, alert-off, disabled, and pending items are visibly marked wherever listed.
- [ ] A stale or missing daemon heartbeat is shown on every monitoring page.
- [ ] Monitoring data is read with a read-only account; the write account can write only to `targets`, `allowed_users`, `access_requests`, and `events`.

### L. Target onboarding

- [ ] Only admins can open Onboard targets.
- [ ] Selecting a profile shows its allowed checks, DNS servers and groups, proxy, expected trust, change-detection settings, and recipients, read-only.
- [ ] Only check types allowed by the profile can be added.
- [ ] The page refuses to save a check with no schedule or with a schedule under one minute.
- [ ] A `dns` check offers the profile's default servers, a named group, or specific IPs.
- [ ] A `compatibility` check asks for server details and client details.
- [ ] A short host name is expanded with the profile's search list and shown for confirmation.
- [ ] The page shows expected records per day and time to first alert.
- [ ] Validation errors appear next to the field that caused them.
- [ ] **Test now** runs each check once and shows the result without saving.
- [ ] Saving writes the target with who and when; its probe picks it up on the next cycle.
- [ ] An admin can edit, disable, re-enable, delete (with confirmation), and bulk-upload targets, and switch a single check or its alerting on or off.
- [ ] Every action writes an event.

### M. API

- [ ] Every endpoint in 7.13 exists with the scope shown.
- [ ] A call without a valid client ID and key is rejected and logged; a call outside the client's scopes is rejected.
- [ ] Keys are stored only as hashes and shown once; clients can be disabled and keys expire.
- [ ] Failed sign-ins and request rates are limited per client; the API serves HTTPS only.
- [ ] Writes use the same validation as the config loader and write an event with the client ID.

### N. Storage, logging, and scale

- [ ] All data is in the `ampnetworktool` database, and every document about a target carries its profile.
- [ ] `ampnetwork db migrate` creates every collection, time-series option, and index.
- [ ] `pymongo` is the only driver, and driver calls exist only inside `src/core/db`.
- [ ] Every stored model has `schema_version`.
- [ ] Every log line is JSON with the fields in 7.14, and secrets are redacted.
- [ ] `ERROR` lines are also written as rate-limited `tool_error` events.
- [ ] `ampnetwork load estimate` and the Probes page show expected records per day calculated from stored targets.
- [ ] A load test with 5,000 targets and 20,000 due checks in one cycle completes each cycle within 60 seconds for one hour, with no lost results and stable memory.
- [ ] Dashboard pages and API lists respond within two seconds at that scale.

### O. Baselines, import, and documentation

- [ ] A snapshot can be captured, saved as a labeled baseline, listed, and deleted, optionally with `connect_to`.
- [ ] A comparison between a baseline and now, or between two addresses, lists every difference with its kind and impact, and exports to Markdown and CSV.
- [ ] `target import` and `known-good import` accept the formats in 7.15 and report every row they reject, with the reason.
- [ ] Every deliverable in section 12 exists; every config key and check option is documented with type, default, and example.
- [ ] No real host name, IP address, organization name, or credential appears anywhere in the repository.

## 14. Build phases

| Phase | Deliver | Criteria |
|---|---|---|
| 1. Foundation | Layout, config models and loader, `config validate`, data models, database layer, `db migrate`, logging and errors, CLI skeleton, start/stop scripts | A, N (storage and logging) |
| 2. Probe core | Probe cycle, schedules, leases, heartbeats, results and state, pending lifecycle, disk buffer; `ping`, `tcp`, `dns`, `dns_server` checks; the `internal` profile | B, C, part of D and E |
| 3. HTTP, TLS, proxies | `http`, `tls` checks; proxy tunnel, health, and fallback; trust and TLS inspection; certificate store and download; the other three profiles | rest of D and E, F |
| 4. Change detection | Known-good learning, change kinds, change records and events | G |
| 5. Alerting | Events, incidents, backoff, acknowledge, mutes, switches, recipients, email channel and templates, the alerter daemon, the `chat_api` placeholder | I |
| 6. Cron jobs | Watchdog, housekeeping, rollups, environment report | J |
| 7. API | All endpoints, client authentication, scopes, limits | M |
| 8. Dashboard | All pages, access requests and users, target onboarding | K, L |
| 9. Slow checks | `dns_zone`, `cipher_scan`, `compatibility` | rest of D, H |
| 10. Baselines and import | Snapshots, comparison, export, imports | O |
| 11. Hardening | Sharding, load test, documentation review | N (scale), O (documentation) |

## 15. Values to fill in at setup

Each goes into the file named. None requires a code change.

- DNS server IPs for each profile → `config/profiles/*.yaml`
- Proxy address and sign-in type → `config/proxies/default.yaml`
- CA bundle files → `certs/ca/`
- Recipient addresses → `config/alerting/recipients.yaml`
- Mail server → `config/alerting/channels.yaml`
- MongoDB connection strings, proxy credentials, API client for the dashboard → environment variables
- First admins → the `allowed_users` collection
- Where the dashboard gets the visitor's user ID → `config/dashboard.yaml`

## 16. Assumptions

These defaults were chosen so that nothing blocks the build. Each is a configuration value or a small, isolated rule.

- Probes and the alerter wake every 60 seconds; schedules are whole minutes with a minimum of one minute.
- A check becomes known-good after 3 identical passing runs, and a change is confirmed after 2 runs.
- A change is announced once and then becomes the new normal; recent changes stay visible for 7 days by default.
- Incident alerts follow the 0, 15, 30, 60, 120, 240 minute sequence and restart every 24 hours.
- A mute must have an end time, at most 30 days ahead.
- Raw results are kept 30 days; hourly rollups 400 days; daily rollups 3 years.
- A light look at a system that is not the organization's own is one connection per TLS version.
- Email is the only delivering channel; the chat channel is a disabled placeholder.
- Only admins can add targets, acknowledge, mute, and change trust.
