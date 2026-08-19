# Investigation Questions — SQL Injection, Webshell Upload & Exfiltration

**Scenario:** Your web app monitoring flags unusual outbound traffic from your e-commerce server. Investigate the attached access log.

1. What's the source IP conducting the attack?
2. What web application vulnerability is being exploited, and on which endpoint?
3. What evidence tells you the SQLi attempt was successful, and what data got extracted?
4. How did the attacker get from "extracted data" to logging into the admin panel?
5. The attacker uploaded a file called `logo.php.jpg` — why does that filename matter? What's the attacker exploiting?
6. What is a webshell, and how do you know one is active in this log?
7. What sensitive data did the attacker read off the server using the webshell?
8. What happened in the final two requests before the attack ends — describe it, and name what stage of an attack this is.
9. Is the last unrelated visitor IP in the log something to flag? Why or why not?
10. Write a full incident report (see `incident_report.md` for the completed version).
