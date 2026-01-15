# -Directory-Brute-Forcing
Day 22 of 100 days Challenge ( BRUTE FORCE)

Day 22: Directory Brute-Forcing 🔍
Overview

On Day 22, the focus was on directory brute-forcing, a common web reconnaissance technique used to identify hidden directories, admin panels, and sensitive files that are not intended to be publicly accessible.

This activity highlighted how server and application misconfigurations can unintentionally expose critical resources to attackers.

Key Learnings

Discovered hidden admin panels through directory enumeration

Identified sensitive files and folders exposed due to improper access controls

Understood how misconfigured servers increase attack surface

Learned the importance of restricting directory listing and access permissions

Tools & Techniques

Directory enumeration using brute-force wordlists

Manual validation of discovered endpoints

Analysis of HTTP response codes (200, 301, 403)

Identifying false positives vs valid paths

Security Impact

Improperly secured directories can lead to:

Unauthorized administrative access

Leakage of configuration files or backups

Information disclosure aiding further attacks

Defensive Measures

Disable directory listing

Remove unused or default admin paths

Enforce proper authentication and authorization

Regularly audit exposed endpoints

Use Web Application Firewalls (WAFs)
