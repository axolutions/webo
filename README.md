<img width="1380" height="865" alt="image" src="https://github.com/user-attachments/assets/512d3f4d-7c97-42c4-8212-5cd8a44b2ba9" />

# webo

A health and project panel for your server — CPU, memory, disk, temperature,
battery and network on a single screen, plus the projects running on the
machine: their containers, deploys, logs, errors, databases and domains.
Genuinely lightweight (one Rust binary, < 50 MB of RAM), with a JSON API and
an MCP server ready for automation and agents.

```
docker compose -f deploy/docker-compose.yml up -d --build
# panel at http://your-server:5050
```

## What it shows

**The machine**

- **CPU** — usage, load, 24 h sparkline
- **Memory** — used/total, sparkline
- **Disk** — used/total/free of the root filesystem
- **Temperature** — CPU, with a visual alert at 85 °C
- **Battery** — charge, status and charge limit (laptop servers)
- **Network** — download/upload rates
- **System** — OS, kernel, architecture, process count

Cards for metrics your hardware doesn't have (a battery in a datacenter, say)
simply disappear.

**The projects**

- Every project on the server: stack, up or down, domain, CPU/memory, open
  errors and last deploy
- One project in full: containers, uptime, restarts, disk, last build
- Indexed logs and issues grouped by cause, with stack traces
- The project's database: tables, rows, SQL, and backups
- Deploys from a GitHub repo, environment variables (values always masked),
  and custom domains

## API (the same contract the panel uses)

| Endpoint | Returns |
|---|---|
| `GET /api/v1/snapshot` | everything about the current moment |
| `GET /api/v1/history?minutes=1440` | CPU/RAM/network series (15 s samples, 24 h in memory) |
| `GET /api/v1/system` | machine identity (hostname, OS, kernel, hardware) |
| `GET /api/v1/processes` | the process table |
| `GET /api/v1/docker` | images, volumes, what a prune would free |
| `GET /api/v1/projects` | every project with its live numbers |
| `GET /api/v1/projects/{slug}` | one project in full |
| `GET /api/v1/projects/{slug}/logs` | indexed logs (`q`, `level`, `container`) |
| `GET /api/v1/projects/{slug}/errors` | issues grouped by cause |
| `GET /healthz` | `ok` — public |

Nothing is UI-only: everything the panel shows comes from these endpoints —
they are how an MCP server (or any automation) sees the machine. The full
reference, including project creation, deploys, databases and login, is in
[`docs/api.md`](docs/api.md).

## MCP and CLI

webo serves MCP at `POST /mcp` (JSON-RPC 2.0): 19 tools — reading the
machine and the projects, plus guarded writes (SQL with a backup first,
deploys, environment variables, domains, deleting a project) — 3 prompts
and 2 resources. Every writing call is logged in webo's own logs. See
[`docs/mcp.md`](docs/mcp.md).

For the terminal there is a CLI in [`cli/`](cli/) that speaks the same MCP
endpoint, one subcommand per tool (`webo projects`, `webo status <slug>`…),
so a tool added to the server shows up in the CLI without a new release.

## Configuration

| Env | Default | What |
|---|---|---|
| `WEBO_BIND` | `0.0.0.0:5050` | listen address |
| `WEBO_SAMPLE_SECS` | `15` | sampling interval |
| `WEBO_NET_DEV` | `/proc/net/dev` | network rates source (in a container, mount the host's) |
| `WEBO_HOSTNAME` | — | overrides the reported hostname |
| `WEBO_PUBLIC_URL` | the request's host | public address used in the agent install guide, the skill and the browser error snippet |
| `WEBO_NAME` | `webo` | name the MCP server and skill get in an agent; set one per server when someone uses several |

The compose mounts (`/sys`, `/proc/net/dev`, `/etc/hostname`, `/etc/os-release`)
are optional — without them webo still works and just hides the corresponding
metrics.

## Security

webo can run with sign-in (Google, via Clerk), personal tokens and
device approval for agents — see [`docs/authentication.md`](docs/authentication.md).
Writing tools are guarded: a SQL write takes a backup first, restoring a
backup and deleting a project need explicit confirmation, and secret values
are masked in both directions.

Even with login on, don't expose port 5050 directly to the internet: put an
authenticating proxy, Cloudflare Access, or a VPN/private network in front
of it.

## License

[MIT](LICENSE)

Built by [Axolutions](https://www.axolutions.com.br), a Brazilian software company that builds websites, systems, apps and AI agents, and publishes part of its tooling as open source at [github.com/axolutions](https://github.com/axolutions).
