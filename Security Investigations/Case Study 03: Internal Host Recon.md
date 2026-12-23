# Case Study 03: Internal Host Reconnaissance

## Data Notice
This investigation uses data generated in my own isolated home lab for
learning and portfolio purposes. The activity was performed by me against
systems I own, in a host-only network. No real company logs or data are
included.

## Summary
On 2026-12-21 at 12:00:01 EST, discovery commands were executed on host
TARGET. The commands originated from internal IP xx.xx.xx.131. The commands
run were whoami (to identify the user and privileges) and ipconfig /all (to
enumerate the host's network configuration). This indicates reconnaissance
by an actor who already had access to TARGET.

## Timeline (EST)
| Time     | What happened                                      | What it means                                               |
|----------|----------------------------------------------------|-------------------------------------------------------------|
| 12:00:01 | whoami executed on TARGET from xx.xx.xx.131         | Reconnaissance of the user context by an actor inside (T1033) |
| 12:20:01 | ipconfig /all executed on TARGET from xx.xx.xx.131  | Reconnaissance of the host's network configuration (T1016)  |

## Scope and Impact
- Affected host: TARGET
- Compromised account: labadmin (local account on TARGET)
- Impact: The actor obtained the logged-in user's identity, the host's
  account privileges, and the host's own network configuration. No data was
  exfiltrated and no files were modified.
- Unknown: the exact command execution times (alerts fired on a 5-minute
  scheduled search, not at execution), and how the actor first gained access
  to TARGET.

## Indicators of Compromise
| Type | Value        | Role in the attack                                     |
|------|--------------|--------------------------------------------------------|
| IP   | xx.xx.xx.131 | Internal source of the discovery commands on TARGET    |

Note: whoami and ipconfig are built-in Windows tools, not blockable
indicators. This activity is best caught by behavioral detection, not IOC
matching.

## Containment, Eradication and Recovery

**Containment**
- Account: disable labadmin on TARGET.
- Host: isolate TARGET from the network, keep it powered on.
- Network: block and monitor traffic from internal source IP xx.xx.xx.131.

**Eradication**
- Check TARGET for persistence created around the recon activity: new
  scheduled tasks, services, and Run keys. No persistence is seen in the
  evidence, so this verifies the host is clean.
- Determine and close how the actor first gained access to TARGET.

**Recovery**
- Account: reset the labadmin password and re-enable the account.
- Host: reconnect TARGET once eradication comes back clean.
- Watch for: repeat discovery activity (whoami, ipconfig) and traffic from
  xx.xx.xx.131
