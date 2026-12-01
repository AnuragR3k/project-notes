# Threat Intel Dashboard

- **Status:** verified against the public README (github.com/AnuragR3k/threat-intel-dashboard-abuseipdb), checked 2026-11-20.
- **One-line:** A Python script that pulls the AbuseIPDB blacklist and keeps only high-confidence malicious IPs.

## What it does

- Pulls the AbuseIPDB blacklist.
- Keeps IPs with an abuse confidence score of 90 or higher.
- Writes a CSV report.
- Writes a plain text blocklist.
- Draws a bar chart of the top attacking countries.

## Why it exists

Built to practice SOC threat-intelligence work: high-risk IPs, blocklists, and attack trends by country.

## Interview angles

- Data filtering: an explicit confidence threshold of 90.
- Output formats: CSV for analysis, plain text blocklist for blocking, and a chart for trends.
- API use: AbuseIPDB integration.

## Not included / unverified

- No confirmed web UI, database, scheduling, or alerting. Do not claim them.
