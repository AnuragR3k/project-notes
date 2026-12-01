# Interview Notes

Short answers you can give for each project. Every claim below is backed by the project notes in `projects/`.

## Quick one-liners

- **Greywatch:** "A self-hosted SIEM for Linux I built to learn how log ingestion, detection, and triage work, with a FastAPI backend and React dashboard."
- **CloudPilot:** "A project and deployment dashboard with JWT login and per-user projects, built with React and Node/Express and deployed on Render."
- **VulnX:** "A toolkit that puts web reconnaissance, vulnerability checks, and result visualization in one workflow, with a Flask backend and React frontend."
- **Mini-SOAR:** "A Python tool that pulls from four threat-intelligence sources at once, scores the results, and writes JSON triage reports."
- **Threat Intel Dashboard:** "A script that filters the AbuseIPDB blacklist down to IPs with confidence 90 or above and outputs a CSV, a blocklist, and a chart."

## "Tell me about something you built and something hard you fixed"

Use Greywatch: "The Suricata collector reads a log file that keeps growing. On restart it could replay old events. I added byte-offset checkpoints so it resumes where it stopped, deduplication so repeats don't pile up, and handling for malformed records."

## "Which project shows full-stack work?"

- **CloudPilot:** React/Vite frontend, Node/Express REST API, PostgreSQL on Supabase, JWT login, live on Render.
- **Greywatch:** FastAPI backend, React/Vite dashboard, SQLite storage, CI with pytest and lint/build.

## "What do you know about testing?"

Greywatch has pytest for the backend and lint/build for the frontend, and CI runs them on every push. Be honest: the Suricata tests use synthetic records and have not been run against a live Suricata instance.

## "Why these projects?"

They are personal projects and labs, not a professional job. Say that plainly.

## Do not say

- Greywatch is production-ready or multi-tenant.
- VulnX uses NVD, CVSS, Shodan, or Go.
- Mini-SOAR cuts triage time from minutes to seconds.
- Any PR was merged, or any metric or user count you cannot show.
