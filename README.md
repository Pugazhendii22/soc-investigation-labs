# SOC Investigation Labs

A collection of synthetic SOC investigation scenarios, built and solved as hands-on practice for SIEM log analysis, threat investigation, and incident report writing. Each scenario includes raw log data, an investigation question set, and a completed incident report.

## Tools used
- Splunk Enterprise
- Elastic Stack (Elasticsearch + Kibana)

## Scenarios

| # | Scenario | Attack Type | Skills Demonstrated | Difficulty |
|---|---|---|---|---|
| 01 | [SSH Brute Force & Privilege Escalation](./01-ssh-bruteforce-privesc) | Credential attack, privilege escalation, persistence | Field extraction, SPL/KQL querying, timeline reconstruction, baseline analysis, IR reporting | Beginner |
| 02 | [SQL Injection, Webshell & Exfiltration](./02-sqli-webshell-exfil) | Web application attack, remote code execution, data exfiltration | Log correlation, IOC extraction, attack chain reconstruction, IR reporting | Intermediate |

## Repo structure

Each scenario folder follows the same layout:
```
0X-scenario-name/
├── logs/                  # raw log file(s) used for the investigation
├── questions.md           # investigation questions (unanswered)
├── incident_report.md     # completed incident report
└── analyst-notes.md       # what I learned / found tricky in this scenario
```

## Incident report format

All reports follow a standard SOC case-closure format:
- Incident Classification (True/False Positive)
- Case Report (narrative)
- Time of Activity
- List of Affected Entities
- Reason for Classifying as True Positive
- Reason for Escalating the Alert
- Recommended Remediation Actions
- List of Attack Indicators (IOCs)

## About

Built as part of hands-on SOC analyst skill development, alongside detection-engineering work in [wazuh-malware-detection-lab](#), [wazuh-fim-lab](#), and [suricata-wazuh-dvwa-lab](#).
