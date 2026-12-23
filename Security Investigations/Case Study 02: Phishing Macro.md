# Case Study 02: Phishing Macro on HR-WS07

## Data Notice

This investigation uses simulated lab data for learning and portfolio purposes. No real company logs or data are included.

## Summary
At 14:05:37 UTC, j.reyes on HR-WS07 opened a malicious .docm file from the look-alike domain billing@inv0ice-portal.com. The file launched PowerShell, which connected to 45.137.xx.xx on port 443 and downloaded upd.exe to AppData\Roaming. The j.reyes account was disabled, HR-WS07 was isolated, and 45.137.xx.xx was blocked. What upd.exe did is still unknown.

## Timeline (UTC)

| Time | What happened | What it means |
|---|---|---|
| 14:02:11 | j.reyes received a .docm attachment from billing@inv0ice-portal.com | Phishing delivery from a look-alike domain (T1566.001) |
| 14:05:37 | j.reyes opened the .docm in Microsoft Word | The user ran the malicious attachment, which started the attack (T1204.002) |
| 14:05:52 | PowerShell started with encoded commands, launched by WINWORD | Word does not normally start PowerShell, so the macro ran hidden commands on HR-WS07 (T1059.001) |
| 14:06:03 | HR-WS07 connected out to 45.137.xx.xx:443 | The PowerShell command contacted the attacker's server over normal web traffic to get instructions (T1071.001) |
| 14:09:40 | upd.exe was downloaded to AppData\Roaming on HR-WS07 | The attacker downloaded a second program onto HR-WS07, likely to stay on the machine or do more (T1105) |

## Scope and Impact
- **Affected host:** HR-WS07 (HR workstation)
- **Compromised account:** j.reyes
- **Possible impact:** the attacker has a foothold on HR-WS07 and could read HR files, steal j.reyes's credentials, or use upd.exe to stay on the machine.
- **Unknown:** what upd.exe and the PowerShell command did, whether j.reyes's password was stolen, whether any data left HR-WS07, and whether other hosts were affected.


## Indicators of Compromise
| Type | Value | Role in the attack |
|---|---|---|
| Domain | inv0ice-portal.com | Look-alike sender domain that delivered the .docm |
| Email | billing@inv0ice-portal.com | Sent the phishing email with the malicious .docm at 14:02:11 |
| IP | 45.137.xx.xx | Attacker's command-and-control server; HR-WS07 connected to it at 14:06:03 over port 443 |
| File | AppData\Roaming\upd.exe | Second program downloaded at 14:09:40; purpose unknown |
| Host | HR-WS07 | Compromised workstation; macro ran PowerShell, contacted 45.137.xx.xx and downloaded upd.exe |
| Account | j.reyes | Received the phishing email and opened the malicious .docm at 14:05:37 |

## Containment, Eradication and Recovery

**Containment**
- **Account:** disable j.reyes.
- **Host:** isolate HR-WS07 and keep it powered on.
- **Network:** block 45.137.xx.xx and the domain inv0ice-portal.com.

**Eradication**
- Hash and quarantine upd.exe from AppData\Roaming, then remove it.
- Remove the phishing email from all mailboxes.
- Check HR-WS07 for new scheduled tasks, services and Run keys created after 14:05:37 UTC.

**Recovery**
- **Account:** reset the j.reyes password and re-enable the account.
- **Host:** reconnect HR-WS07 once eradication comes back clean.
- **Watch for:** traffic to 45.137.xx.xx and mail from inv0ice-portal.com.
