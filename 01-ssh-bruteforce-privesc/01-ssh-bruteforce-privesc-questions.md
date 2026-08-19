# Investigation Questions — SSH Brute Force & Privilege Escalation

**Scenario:** Your team gets an alert that `webserver01` is running slow. Investigate the attached auth log.

1. What's the source IP behind the brute-force attempts?
2. How many failed login attempts happened before the attacker got in?
3. Which username was successfully compromised, and at what time?
4. How did the attacker escalate from that account to root?
5. What did the attacker do immediately after gaining root (persistence mechanism)?
6. Is there a second, unrelated suspicious login attempt in this log? From where?
7. Is the `deploy` login later in the log something you'd flag, or dismiss? Why?
8. Write a full incident report (see `incident_report.md` for the completed version).
