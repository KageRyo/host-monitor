# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.2.x (Go) | Yes. Please check the latest release first. |
| 0.1.x and the Node.js backend (`npm run start:legacy`) | No. The Node.js code is kept only for rollback and comparison. |

## Report a vulnerability

Do not open a public issue. Send a [private report](https://github.com/KageRyo/host-monitor/security/advisories/new) with:

- the version or commit, your operating system, and how you run it (binary, Docker or systemd)
- the settings that matter, such as `HOST`, `AUTH_ENABLED` and your reverse proxy setup
- the steps to reproduce the problem
- what an attacker could do with it

Remove passwords, webhook URLs, and real IP addresses and host names first. Check logs and `data/monitors.json` too.

## In scope

- Getting past built-in authentication when `AUTH_ENABLED=true`, including its check against cross-site writes
- Running commands, or reading and writing files the service should not touch, through the dashboard or API
- Script injection in the dashboard, for example through a host name or note
- Passwords or webhook URLs showing up in logs or API responses
- An API request that crashes the service
- Problems in the release archives or in the Docker setup in this repository

## Out of scope

- Open access while authentication is off. This is the documented default.
- Missing roles, sessions, HTTPS or login attempt limits in built-in authentication. These are [known limits](README.md#optional-authentication).
- Problems that affect only the Node.js backend
- The public demo, which uses sample data and has no server

## Safe deployment

By default, Host Monitor listens on every IPv4 interface and authentication is off. Anyone who can reach the port can see and change your host list.

- **One computer:** set `HOST=127.0.0.1`. With Docker, leave `HOST` alone and change the port in `compose.yml` to `127.0.0.1:3000:3000`.
- **Remote access:** put it behind an HTTPS reverse proxy, and turn on authentication in Host Monitor or at the proxy. Basic authentication does not encrypt the password.
- **Password:** everyone shares one account, and login attempts are not limited. Use a long, unique password and limit login attempts at the proxy.
- **Files:** keep `.env`, `data/` and `logs/` private. They can hold passwords and details of your network.

See [Deployment](README.md#deployment), [Optional authentication](README.md#optional-authentication) and the [deployment guide](docs/deployment.md) for examples.
