# VulnX

- **Status:** verified against the public README (github.com/AnuragR3k/vulnx), checked 2026-12-01.
- **One-line:** An automated web vulnerability scanning and reconnaissance toolkit for security testing.

## Stack

- Frontend: React, Vite
- Backend: Python, Flask
- Database: SQLite
- Environment: Linux

## Features

- Web reconnaissance
- Automated vulnerability checks
- XSS testing
- SSL/TLS certificate analysis
- Scan result visualization
- Automated security testing workflow
- SQLite-based result storage

## What it does

It combines security checks, reconnaissance, and scan results into a single workflow, stores results in SQLite, and visualizes them in the React/Vite frontend.

## Setup (from README)

```bash
git clone https://github.com/AnuragR3k/vulnx.git
cd vulnx

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py

# second terminal
cd frontend
npm install
npm run dev
```

## Use cases (from README)

Web application security testing, bug bounty reconnaissance, vulnerability assessment, security research, learning web application security, and automating repetitive workflows.

## Disclaimer

Intended for authorized security testing, research, and educational purposes only. Only scan systems you own or have explicit permission to test.

## Interview angles

- Full-stack: Flask backend, React/Vite frontend, SQLite storage.
- Workflow design: reconnaissance, checks, and visualization in one tool.
- Responsible use: authorized-testing disclaimer in the README.

## Not included / unverified

- NVD, CVSS, Shodan, and Go are **not** in the README. Do not claim them.
- Roadmap items (more detection modules, improved reconnaissance, automated reports, better scan visualization, parallel scanning, Docker support) are planned, not built.
