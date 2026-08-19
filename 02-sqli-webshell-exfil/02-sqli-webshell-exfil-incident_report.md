# Incident Report — SQL Injection, Webshell Upload & Data Exfiltration

**Incident Classification:** True Positive

**Case Report:**
On 2026-08-11, source IP `45.155.204.19` conducted a SQL injection attack against the `id` parameter of `products.php`, using automated tooling (`sqlmap/1.7.11`). After confirming injectability via boolean-based probes (`AND 1=1` / `AND 1=2`) and enumerating columns via `ORDER BY`, the attacker executed a UNION-based SQL injection to extract the `username` and `password` columns from the `users` table, obtaining the credential `admin:5f4dcc3b5aa765d61d8327deb882cf99` (MD5 hash). The hash was cracked offline — not directly observable in server logs, but inferred from the timeline — to the plaintext value `password`, which the attacker used to authenticate to `/admin/login.php` at 15:47:33.

Once authenticated, the attacker abused the admin media upload function to upload a PHP webshell disguised with a double extension, `logo.php.jpg`, bypassing weak upload-type validation that only checked for a `.jpg`-like filename. A web server misconfiguration allowed this file to execute as PHP despite residing in the `/uploads/` directory. The attacker then used the webshell (`?cmd=` parameter) to run reconnaissance commands (`whoami`, `id`, confirming `www-data` level access), read the application's database credentials directly from `config.php` (`DB_USER=webapp`, `DB_PASS=Summer2026!`), and finally archived the entire web root (`tar -czf /tmp/db.tar.gz /var/www/html/`) before exfiltrating it via `curl` to an attacker-controlled server at `45.155.204.19:9001/collect`.

**Time of Activity:** 2026-08-11, 15:41:07 UTC – 15:55:30 UTC (~14 minutes, initial probe through exfiltration)

**List of Affected Entities:**
- Web application server (e-commerce site), `/var/www/html/`
- Database: `users` table (credentials exposed)
- Admin account: `admin`
- Application-layer database account: `webapp`

**Reason for Classifying as True Positive:**
Confirmed successful SQL injection with verified data extraction, confirmed unauthorized admin authentication immediately following credential theft, confirmed webshell upload and active remote command execution (verified via real OS command/response pairs), and confirmed outbound transfer of an archived copy of the web root to an external, attacker-controlled IP.

**Reason for Escalating the Alert:**
Full compromise of the web application with attacker-controlled remote code execution; theft of live database credentials that remain valid until rotated; confirmed exfiltration of the entire web application source and configuration, which may contain customer or business data — elevating this from a technical intrusion to a potential data breach with possible compliance and disclosure implications.

**Recommended Remediation Actions:**
- Remove the webshell (`/uploads/logo.php.jpg`) and audit `/uploads/` for other planted files
- Disable script execution in the `/uploads/` directory at the web server level
- Force credential rotation: the `admin` panel password and the `webapp` database account
- Patch `products.php` to use parameterized queries / prepared statements to eliminate the root-cause SQL injection
- Harden file upload validation to check actual file content/MIME type, not just filename string matching
- Restrict permissions on and audit `config.php` for further exposure
- Block `45.155.204.19` at the firewall/WAF
- Review logs for any further lateral movement or additional exfiltration beyond this archive

**List of Attack Indicators (IOCs):**
- Source IP: `45.155.204.19`
- Exfiltration destination: `45.155.204.19:9001`
- User-Agent: `sqlmap/1.7.11#stable`
- Malicious file: `/uploads/logo.php.jpg`
- Compromised credential: `admin:5f4dcc3b5aa765d61d8327deb882cf99`
