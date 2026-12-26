# Host Monitor

[正體中文](README_TW.md) · [Demo](https://kageryo.github.io/host-monitor/)

A lightweight, self-hosted dashboard for checking whether servers, NAS devices, printers, and other IPv4 hosts are reachable. Host Monitor runs ICMP ping checks from your server and displays status, response time, uptime, and recent check history in a browser.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/KageRyo/host-monitor?display_name=tag)](https://github.com/KageRyo/host-monitor/releases/latest)
[![Go CI](https://img.shields.io/github/actions/workflow/status/KageRyo/host-monitor/go.yml?branch=main&label=Go%20CI)](https://github.com/KageRyo/host-monitor/actions/workflows/go.yml)
[![Demo CI](https://img.shields.io/github/actions/workflow/status/KageRyo/host-monitor/demo-pages.yml?branch=main&label=Demo%20CI)](https://github.com/KageRyo/host-monitor/actions/workflows/demo-pages.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=KageRyo_server-monitor&metric=alert_status)](https://sonarcloud.io/dashboard?id=KageRyo_server-monitor)
[![Go](https://img.shields.io/badge/Go-1.27.3-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![Storage](https://img.shields.io/badge/storage-local_JSON-blue)](#data-and-logs)
[![GitHub stars](https://img.shields.io/github/stars/KageRyo/host-monitor?style=flat)](https://github.com/KageRyo/host-monitor/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/KageRyo/host-monitor)](https://github.com/KageRyo/host-monitor/commits)

[![Host Monitor demo dashboard showing grouped synthetic hosts, uptime, response times, and heartbeat history](docs/images/demo-dashboard.png)](https://kageryo.github.io/host-monitor/)

## At a glance

| Feature             | Behavior                                                                                                          |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Reachability checks | ICMP ping every 30 seconds by default, with manual checks for one or all hosts                                    |
| Dashboard           | Grouped status cards, response times, uptime percentages, and heartbeat history                                   |
| Host management     | Add, edit, and remove IPv4 targets with names, categories, and notes                                              |
| Organization        | Custom category order and online/offline filters                                                                  |
| Appearance          | Light and dark themes; the current interface uses Traditional Chinese                                             |
| Storage             | Local JSON file; no database service required                                                                     |
| Offline frontend    | Locally generated CSS, inline SVG icons, and system fonts; no external CSS, icon, or font CDN required at runtime |

Uptime is the percentage of successful recorded checks. Each host retains its latest 60 history entries, while its cumulative check counters are stored separately. A successful ping indicates network reachability; it does not verify the health of an HTTP service or application.

Unchecked hosts show `—` for uptime and are excluded from the global average. If every host is unchecked, the average also shows `—`.

## Quick start

The production service is a standalone Go executable with the dashboard embedded.
Build with Go 1.27.3, or extract a release archive. Linux requires a working
`iputils-ping`; Windows uses the native ICMP API and does not need administrator
privileges or a separate ping tool. Node/npm are only for frontend development,
the retained legacy tests and performance comparison.

```bash
git clone https://github.com/KageRyo/host-monitor.git
cd host-monitor
go build -o host-monitor .
./host-monitor
```

On Windows use `go build -o host-monitor.exe .` then `.\host-monitor.exe`.
Open `http://localhost:3000` and add an IPv4 target. Existing `.env` and
`data/monitors.json` work unchanged: stop the Node service first, back up data,
and run Go from the same directory. Use `--dir /path` for explicit data/config paths.
See [migration details](docs/migration.md), [measured performance](docs/benchmark.md)
and [binary, Docker and systemd deployment](docs/deployment.md).

Linux background helpers (`setsid` and `/proc` required):

```bash
./start.sh
./stop.sh
```

The helpers record PID/start-time/executable identity in `logs/` and only stop the
exact Go binary they started. Legacy Node instances must be stopped through their
original process manager. Startup and LAN URLs are recorded in `logs/monitor.log`.

## Add targets from a file

You can manage targets in the dashboard, or prepare the data file before starting the server:

```bash
mkdir -p data
cp monitors.example.json data/monitors.json
```

Edit the sample addresses and names to match your devices. Stop the server before editing `data/monitors.json` manually, then restart it to load your changes.

Only IPv4 addresses are accepted by the dashboard API. Hostnames and IPv6 addresses are not currently supported.

### Data validation and recovery

Startup validates the complete JSON document before loading any monitor: IPv4/ID consistency and uniqueness, string fields, status/error fields, nonnegative safe-integer counters and their relationship to history, RTTs, timestamps, a maximum of 60 well-formed history entries, and string group order. Valid legacy files may omit IDs and optional fields; IDs are derived from IPv4 addresses, omitted counters are inferred from valid history, and category aliases/order duplicates normalize as before.

If existing data is malformed, invalid, or unreadable, startup stops before HTTP listening or checks. The original file is never replaced or truncated; a uniquely named `data/monitors.json.corrupt-<timestamp>-<uuid>` copy is attempted, and copy failure is explicitly logged while startup still stops. Only a genuinely missing file starts empty. To recover, stop the service, keep the original and archived copies, repair the invalid document or restore a known-good backup to `data/monitors.json`, then restart. There is no automatic partial discard or unchecked backup fallback. Keep separate backups; the corrupt copy is a recoverable source, not a verified working snapshot.

## Configuration

Copy [.env.example](.env.example) to `.env` to customize the defaults. Existing process environment variables take precedence over values in `.env`.

| Variable             | Default                                 | Purpose                                                                     |
| -------------------- | --------------------------------------- | --------------------------------------------------------------------------- |
| `PORT`               | `3000`                                  | HTTP listening port, 1–65535                                                |
| `HOST`               | `0.0.0.0`                               | IPv4 bind address; invalid values stop startup                             |
| `AUTH_ENABLED`       | `false`                                 | Protect dashboard, assets, and every API with HTTP Basic authentication     |
| `AUTH_USERNAME`      | Empty                                   | Required when authentication is enabled; cannot contain a colon            |
| `AUTH_PASSWORD`      | Empty                                   | Required nonempty password when authentication is enabled                  |
| `CHECK_INTERVAL`     | `30000`                                 | Automatic check interval, 1000–2147483647 milliseconds                      |
| `LOG_MAX_BYTES`      | `5242880`                               | Log rotation threshold in bytes (5 MiB)                                     |
| `LOG_MAX_FILES`      | `5`                                     | Number of rotated log backups; `0` discards the previous log on rotation    |
| `LOG_TO_STDOUT`      | `true` in a terminal, otherwise `false` | Also print application logs to the console                                  |
| `PROBE_CONCURRENCY`  | `5`                                     | Shared automatic/manual ping concurrency limit                              |
| `MAX_MONITORS`       | `100`                                   | Limit on new monitors; existing excess data remains monitored               |
| `MANUAL_CHECK_LIMIT` | `10`                                    | Process-wide manual requests per 60 seconds, shared by both check endpoints |
| `WEBHOOK_ENABLED`    | `false`                                 | Enable generic JSON webhook notifications                                   |
| `WEBHOOK_INITIAL_DOWN` | `false`                               | Also notify on the initial unknown-to-down result                          |
| `WEBHOOK_INITIAL_DOWN_THRESHOLD` | `1`                          | Consecutive confirmed initial down checks before the one-time alert        |
| `WEBHOOK_URL`        | Empty                                   | HTTP/HTTPS receiver URL                                                     |
| `WEBHOOK_TIMEOUT_MS` | `5000`                                  | Notification timeout, 1–2147483647 milliseconds                             |

Invalid integer settings fall back to defaults with a warning. Concurrency, monitor cap, and manual quota must be positive integers.

The example `.env` explicitly sets `LOG_TO_STDOUT=false`. The server loads `.env` directly without an additional dotenv dependency.

## Check limits and API behavior

Automatic and manual checks share one queue; probes for the same monitor never overlap. All-host checks share any existing single-host work. Duplicate single/all checks return `429`. Manual requests use a process-wide fixed 60-second window, including rejected duplicate requests; exhausted quotas return `429` with `Retry-After`. Automatic checks do not consume the manual quota. Adding beyond the monitor cap returns `409`; editing and deleting remain available.

Creating/updating monitors and saving group order require a JSON object. Missing, malformed, or non-object bodies return `400 { error }`. `stats.avgUptime` is a number or `null`; `null` means no recorded checks, while 0 means 0%. Failed check writes restore status, history, and counters; those checks do not contribute to uptime, and only persisted results trigger notifications. Built-in category labels normalize to `server`, `nas`, `printer`, and `edge`. Legacy data normalizes on load and is written back on the next successful save.

Category reorder mode shows all categories. Moves update immediately and save the full order; controls temporarily disable during saving to prevent overlapping changes. Polling preserves the edited order, leaving reorder mode keeps the saved order, and failed saves restore the last persisted order with an error message.

## Webhook notifications

Checks distinguish `up`, `down`, `unknown` (not yet measured), and `error` (measurement execution failed). Missing/forbidden ping tools, unexpected probe exceptions, unsupported/unparseable output, abnormal exit codes, and the 5-second process deadline produce `error`, not downtime. A valid no-reply/100% packet-loss result remains `down`. The API exposes `checkError: "probe_execution_failed"` and `stats.error`; the dashboard displays an actionable ping/permissions message without raw process output. Error history entries use `alive: null`, `rtt: null`, and the same error code. They stay in the rolling 60-entry history but do not increment `totalChecks` or `upChecks`, so uptime remains based only on confirmed results (or `null` before any confirmed result). They never trigger status webhooks. The last confirmed reachability is persisted separately, so an eventual confirmed transition still alerts even after errors or a restart; failed saves restore all previous state.

Set `WEBHOOK_ENABLED=true` and `WEBHOOK_URL`, then restart. After successfully persisting a result, the server sends `up→down` and `down→up` transitions. Initial unknown states remain silent by default. Set `WEBHOOK_INITIAL_DOWN=true` to also send one initial-down event after `WEBHOOK_INITIAL_DOWN_THRESHOLD` consecutive confirmed down checks (positive integer, default 1). The dashboard reports down immediately; the threshold delays only the initial notification. The payload uses the same `monitor.status_changed` event with `previousStatus: "unknown"` and `status: "down"`, and `checkedAt` identifies the check that reached the threshold. Pending counts survive restart, execution errors reset the consecutive count, and failed saves roll it back. The first up result ends the initial policy, so later ordinary transitions remain immediate. Initial-up, already-notified unchanged-down, failed saves, and the demo do not send notifications. Persisted state prevents repeated initial alerts after restart; legacy already-checked hosts do not receive retroactive initial alerts. An HTTP/HTTPS receiver gets this generic JSON:

```json
{"event":"monitor.status_changed","monitor":{"id":"192-0-2-1","ip":"192.0.2.1","name":"Router","group":"server"},"previousStatus":"up","status":"down","checkedAt":"2026-10-08T00:00:00.000Z","responseTime":null}
```

Delivery runs in the background with two workers and up to 100 waiting events. Queue overflow drops new events with a warning. Timeouts and HTTP failures do not block monitoring and are not retried; restarts discard waiting events. Invalid URLs disable notifications with a safe warning. URLs, tokens, and response bodies are never logged. The configurable failure threshold applies only to initial-down notifications; later confirmed transitions are immediate. There is no cooldown or durable redelivery. Discord/Slack require a bridge that accepts generic JSON.

## Data and logs

* `data/monitors.json` stores targets, notes, category order, cumulative check counters, and recent history.
* `logs/monitor.log` stores application logs, with rotated backups named `monitor.log.1` through `monitor.log.5` by default.
* `logs/startup.log` captures startup output when using `start.sh`.

Both `data/` and `logs/`, along with local environment files, are ignored by Git. Back up `data/monitors.json` if you need to preserve your configuration and counters. With the default check interval, 60 history entries cover approximately 30 minutes.

To follow application logs:

```bash
tail -f logs/monitor.log
```

## Deployment

Run Host Monitor on a machine that can reach the devices you want to check. `HOST=0.0.0.0` remains the default for existing LAN installations and listens on all IPv4 interfaces when the firewall permits it. Set `HOST=127.0.0.1` behind a local reverse proxy to restrict the listener to loopback, or set a specific local IPv4 address. Hostnames and IPv6 bind addresses are not supported; invalid values stop startup rather than falling back to a wider binding. Startup URLs reflect the selected address; loopback mode does not advertise LAN URLs. Binding restricts network exposure but does not authenticate callers.

Binding and rate limits do not authenticate callers. Authentication is opt-in for compatibility: use an authenticated reverse proxy or enable the built-in mode before exposing inventory beyond a trusted network.

## Optional authentication

Set `AUTH_ENABLED=true`, `AUTH_USERNAME`, and a strong unique `AUTH_PASSWORD` in the untracked `.env`, then restart. Missing credentials, control characters, a colon in the username, or an invalid `AUTH_ENABLED` stop startup. Browsers show a native login prompt; API clients send an `Authorization: Basic …` header. All dashboard files and read/write endpoints, including `/api/health`, require authorization. Credentials are never accepted in URLs or returned by the API, and authenticated responses are not cached. Cross-site browser writes are rejected to protect browsers' cached credentials.

Basic authentication encodes rather than encrypts credentials. For remote access, terminate HTTPS at a reverse proxy and bind Host Monitor to `HOST=127.0.0.1`; do not publish port 3000 directly. For example, with Caddy managing certificates for a hostname you own:

```caddyfile
monitor.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

Keep the original `Host` header when configuring other proxies so same-origin browser operations remain valid. Alternatively, leave built-in authentication disabled and enforce authentication for **every path** at the HTTPS proxy, for example with Caddy's `basic_auth` and a password hash generated by `caddy hash-password`:

```caddyfile
monitor.example.com {
    basic_auth {
        operator <generated-password-hash>
    }
    reverse_proxy 127.0.0.1:3000
}
```

Replace the placeholders before deploying; never put a plaintext password in committed proxy configuration, query strings, or logs. The public GitHub Pages demo is intentionally unauthenticated and uses only synthetic browser-local data. Built-in Basic auth provides one shared account; it does not provide roles, sessions, or brute-force rate limiting. Use the proxy's access controls and rate limiting when needed.

For long-running installations, see the [systemd and Docker examples](docs/deployment.md).

## Interactive demo

The static demo reuses the dashboard with eight synthetic hosts, mixed online/offline states, and simulated checks every 30 seconds. You can add, edit, and delete hosts, run manual checks, reorder categories, filter statuses, and switch themes. **No entered address is contacted.** A visible banner distinguishes the demo from a real monitoring deployment.

Demo changes are saved in the visitor's browser using a separate localStorage key. **重設 Demo** (Reset demo) restores the sample hosts. If browser storage is unavailable, the demo works in memory and resets on reload.

Styling is generated locally with Tailwind CSS, icons use inline SVGs, and fonts use the system font stack. The demo does not require external CSS, icon, or font CDNs at runtime.

Build and preview the demo locally:

```bash
npm install
npm run build:demo
python3 -m http.server 8080 --directory demo-dist
```

Open `http://localhost:8080`. For a self-hosted installation, `http://localhost:3000/?demo=1` also opens the simulation; opening the normal URL uses the real API.

### Publish on GitHub Pages

The [Demo Pages workflow](.github/workflows/demo-pages.yml) tests and builds the demo on pull requests. It publishes only the generated frontend assets on a push to `main` or a manual run on `main`.

1. In the repository, open **Settings → Pages** and select **GitHub Actions** as the source.
2. Merge the demo change into `main`, or run **Actions → Demo Pages → Run workflow** on `main` if it is already merged.
3. After a successful deployment, open [the demo](https://kageryo.github.io/host-monitor/).

The URL becomes available after Pages is enabled and the first deployment succeeds. See [GitHub's custom workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) for setup details. Real ICMP checks and the Go API still require a self-hosted server.

## Development

The backend uses Go's standard HTTP, process, JSON and concurrency libraries.
`golang.org/x/text` preserves Traditional Chinese collation; no database is needed.
The vanilla JavaScript/Tailwind frontend and all runtime assets remain local.

```bash
go test -race ./...
go vet ./...
go run .
```

For frontend development and migration regression checks (Node 22, npm, Python 3,
and a C compiler for race-instrumented Go tests):

```bash
npm ci --include=dev --ignore-scripts
npm test
npm run test:go-contract
npm run browser:install -- --with-deps
TEST_BROWSER=1 npm run test:go-contract
```

Use `npm run build:css` after style changes and `npm run build:demo` for the static
Pages demo. Frontend assets are checked in and embedded by `go build`; Node is not
required for production builds. `npm run start:legacy` retains the original Node
backend for rollback and comparison; never run it against a live Go data file.
See [verification coverage and compatibility limits](docs/migration.md).

## Security

Report vulnerabilities privately, not in a public issue. See the [security policy](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Chien-Hsun Chang.
