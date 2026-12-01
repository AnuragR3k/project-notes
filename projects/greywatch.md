# Greywatch

- **Status:** verified against the public README (github.com/AnuragR3k/greywatch), checked 2026-12-01.
- **One-line:** A small, self-hosted SIEM for Linux that ingests SSH/sudo logs and Suricata alerts, runs detection rules, and shows alerts in a React dashboard.
- **Why it exists:** Built to learn how a SIEM works: ingestion, normalization, detection, and triage. It runs well on a single host. It is a learning project, not a replacement for Wazuh or Splunk. In active development, not production-ready.

## Stack

- Backend: Python, FastAPI, SQLite
- Frontend: React, Vite
- Tests and CI: pytest, frontend lint and build, GitHub Actions
- Other: Caddy (TLS and basic auth), systemd journal, Suricata `eve.json`

## What it does

- Ingests log lines over an HTTP API and normalizes them into events.
- Detects repeated failed SSH logins from one source and raises alerts with the evidence attached.
- Reads authentication events (SSH, PAM, sudo) from the systemd journal.
- Reads Suricata `eve.json` records: alerts, DNS, HTTP, TLS, and flow.
- Lets you search events, open an alert, see the raw logs behind it, and resolve it.

## How it fits together

```
journal / eve.json / HTTP  ->  collectors  ->  normalize  ->  SQLite
                                                               |
                                              detection rules -> alerts -> React dashboard
```

Backend is FastAPI + SQLite, frontend is React + Vite. Everything runs on one machine.

## Detection rules

- `SSH_BRUTE_FORCE`: repeated failed SSH logins from one source.
- `SURICATA_ALERT`: any Suricata alert; repeats of the same signature and 5-tuple within 60 minutes are grouped into one alert.

Rule definitions live in `rules/`.

## Collectors

Both collectors are off by default.

- **Journal:** reads PAM, SSH, and sudo events from systemd.
- **Suricata:** reads `eve.json`; enabled with `GREYWATCH_SURICATA_ENABLED=1`.
- Internals noted in the verified project facts: byte-offset checkpoints, deduplication, malformed-record handling, and status endpoints.

## Security model

- Single-operator, self-hosted software for a single host. One SQLite database in WAL mode with a single writer. Not multi-tenant.
- Dashboard access uses one shared credential through Caddy basic auth. Caddy terminates TLS and injects the API token server-side, so the browser never sees the token.
- Agent ingestion uses per-agent ingest keys (`gw_...`), revocable and rotatable, restricted to `POST /api/v1/events/ingest`.
- The backend is bound to loopback only; TLS is terminated at Caddy.
- No alert delivery yet. Webhook and email delivery are planned for v0.2.1, not built.

## Setup (from README)

Requires Linux, Python 3.14+ (CI-tested; untested below 3.12), and Node `^20.19.0 || >=22.12.0`.

```bash
git clone https://github.com/AnuragR3k/greywatch.git
cd greywatch

python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000

# second terminal
cd frontend
npm install
npm run dev
```

Check the API with `curl http://127.0.0.1:8000/health`, then open the URL Vite prints.

Try it with sample data (no Suricata needed):

```bash
GREYWATCH_SURICATA_EVE_PATH=$(pwd)/sample-logs/eve.json \
  python -m backend.app.suricata --once
```

## Tests

- Backend: `python -m pytest backend/tests -q`
- Frontend: `cd frontend && npm run lint && npm run build`
- CI runs the same checks on every push. Tests use synthetic Suricata records. It has not yet been run against a live Suricata instance.

## Known limitations

- Single-writer SQLite, one host, WAL mode with `busy_timeout=5000`.
- Only Suricata `alert` records create alerts. DNS, HTTP, TLS, and flow are stored as context.
- Tested on Fedora so far.
- The README lists two detection rules but also says "only one hand-written detection rule so far". Treat this as a documentation inconsistency, not a verified feature count.

## What was hard / how it was solved

- The Suricata log file keeps growing. A restart could replay old events or miss new ones. Byte-offset checkpoints make the collector resume where it stopped; deduplication stops repeats; malformed records are skipped.
- Keeping the API token away from the browser: Caddy terminates TLS and injects the token server-side, while the backend stays on loopback.

## Interview angles

- Full-stack: FastAPI backend, React/Vite dashboard, SQLite storage.
- Debugging: duplicate events on restart, fixed with checkpoints and deduplication.
- Testing: CI runs backend tests and frontend lint/build on every push.
- Security basics: loopback binding, per-agent keys, server-side token injection.

## Not included / unverified

- Roadmap items (more detection rules, end-to-end test against live Suricata, Docker Compose, GeoIP/IP reputation, collector health in the dashboard) are planned, not built.
- No alert delivery yet.
- Do not claim production use, multiple hosts, or multi-tenancy.
