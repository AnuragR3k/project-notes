# Mini-SOAR

- **Status:** verified against the public README (github.com/AnuragR3k/mini-soar-triage), checked 2026-11-20.
- **One-line:** An automated Python SOAR tool for Tier 1 SOC phishing and malware triage with threat-intelligence enrichment.

## What it does

- Queries VirusTotal for file hashes.
- Queries AbuseIPDB for IP reputation.
- Queries GreyNoise to separate background noise from targeted traffic.
- Queries WHOIS for domain age, used as a phishing signal.
- Runs the lookups concurrently.
- Applies weighted scoring and labels results `MALICIOUS` or `BENIGN`.
- Writes JSON reports with triage notes and timestamps, meant for SIEM integration.

## Scoring weights (confirmed)

- AbuseIPDB confidence above 80% adds 30.
- A malicious VirusTotal verdict adds 50.
- A known GreyNoise scanner subtracts 20.

The combined score decides the `MALICIOUS` or `BENIGN` label.

## Output

JSON reports with triage notes and timestamps. Intended for Splunk, Sentinel, or ServiceNow.

## Interview angles

- Automation: concurrent calls to four different intelligence sources.
- Decision logic: explicit weighted scoring instead of ad-hoc judgment.
- Integration: JSON output designed for SIEM tools.

## Not included / unverified

- Do **not** claim a "minutes to seconds" triage-time improvement. The README says it, but it was never measured.
- No confirmed pytest, PostgreSQL, retry/backoff, or OpenAI summary.
