```
Alert: SSH Brute Force Detection

Search:
index=* event=ssh_login is_success=false earliest=-2m
| stats count values(user) as users by remote_ip
| where count >= 7
| sort -count

Schedule:
*/1 * * * *

Trigger:
Number of Results > 0

Actions:
Add to Triggered Alerts
```
