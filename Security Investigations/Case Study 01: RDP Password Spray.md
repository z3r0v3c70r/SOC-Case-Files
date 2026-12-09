# Scenario 01: RDP Password Spray on FIN-SRV01

## Data Notice

This investigation uses simulated lab data for learning and portfolio purposes. No real company logs or data are included.

## Summary

An attacker gained access to FIN-SRV01 through a password spraying attack over RDP from external IP 203.0.113.45. After 37+ failed logons against different usernames, the attacker logged in as svc_backup at 02:14:52 UTC. The attacker ran `whoami /all` to check the account's privileges, ran an encoded PowerShell command, and used certutil to download t.zip from 198.51.100.7 to `C:\Users\Public`. It is unknown what t.zip contains, what the PowerShell command did, and whether the attacker accessed other accounts or hosts.

## Timeline (UTC)

| Time | What happened | What it means |
|---|---|---|
| 02:11:02–02:14:47 | 37+ failed RDP logons (4625, Type 10) from 203.0.113.45 against different usernames | Attacker sprayed passwords across many accounts (T1110.003) |
| 02:14:52 | Successful logon (4624) as svc_backup from 203.0.113.45 | Attacker got in using a valid account (T1078) |
| 02:16:10 | `whoami /all` run as svc_backup | Attacker checked the account's privileges (T1033) |
| 02:17:30 | `powershell.exe -enc` with a Base64 command | Attacker ran a hidden PowerShell command (T1059.001) |
| 02:18:05 | certutil -urlcache downloaded t.zip from 198.51.100.7 to `C:\Users\Public` | Attacker downloaded a tool or payload onto the host (T1105) |
| 08:42:31 | m.lopez logon (Type 3) from 10.0.5.22 | Normal logon, not linked to the attack: different user, internal IP, about 6 hours later |

## Scope and Impact

- **Affected host:** FIN-SRV01 (finance file server)
- **Compromised account:** svc_backup
- **Not in scope:** m.lopez logon at 08:42:31 (different user, internal IP 10.0.5.22, about 6 hours after the attack)
- **Possible impact:** the attacker could read and exfiltrate finance data on FIN-SRV01, including employee and client information. t.zip may be a tool for further access.
- **Unknown:** what t.zip contains, what the PowerShell command did, whether data left the server, and whether the attacker accessed other accounts or hosts.

## Indicators of Compromise
| Type | Value | Role in the attack |
|---|---|---|
| IP | 203.0.113.45 | Password spray source; successful RDP login as svc_backup |
| IP | 198.51.100.7 | Hosted t.zip; downloaded to FIN-SRV01 with certutil |
| Account | svc_backup | Compromised via password spraying; used to run whoami /all, encoded PowerShell and certutil |
| Host | FIN-SRV01 | Target of the RDP spray; t.zip downloaded to C:\Users\Public |
| File | C:\Users\Public\t.zip | Downloaded from 198.51.100.7 with certutil; contents unknown |

## Containment, Eradication and Recovery

**Containment**
- **Account:** disable svc_backup. Backups pause; Tier 2 and the backup owner are told.
- **Host:** isolate FIN-SRV01 and keep it powered on.
- **Network:** block 203.0.113.45 and 198.51.100.7, and close RDP from the internet.

**Eradication**
- Hash and quarantine t.zip from `C:\Users\Public`, then remove it.
- Check FIN-SRV01 for new services, scheduled tasks, Run keys and new user accounts created after 02:14:52 UTC.

**Recovery**
- **Account:** reset the svc_backup password to a new long one, re-enable it, and confirm backups run again.
- **Host:** reconnect FIN-SRV01 once eradication comes back clean.
- **Watch for:** new persistence, svc_backup logons from unknown IPs, and any traffic to 203.0.113.45 or 198.51.100.7.
