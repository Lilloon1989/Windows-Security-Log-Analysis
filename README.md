# Windows-Security-Log-Analysis
Hands-on Windows Security Event Log investigation and SOC Analyst fundamentals.

# Windows Security Log Analysis

## Project Overview

This project documents a hands-on Windows Security Event Log investigation using Windows Event Viewer.

The objective was to understand Windows authentication events, investigate failed login attempts, and identify activity that could require further security investigation.

## Skills Demonstrated

- Windows Event Viewer navigation
- Windows Security Event Log analysis
- Authentication event investigation
- Failed login analysis
- Understanding Windows Event IDs
- Basic security incident assessment
- Identifying potential insider threats
- Technical documentation

## Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows |
| Investigation Tool | Windows Event Viewer |
| Log Source | Windows Security |
| Investigation Type | Hands-on security log analysis |

## Events Investigated

| Event ID | Description |
|---|---|
| 5382 | Windows Credential Manager activity |
| 4625 | Failed logon |

## Investigation Findings

### Event ID 5382 — Credential Manager

Examined a Windows credential-related security event and reviewed the account, logon session identifier, timestamp, and audit status.

The event was recorded as Audit Success. This does not independently establish whether the activity was malicious.

### Event ID 4625 — Failed Logon

Generated a controlled failed login attempt using a nonexistent test username.

Findings:
- Account: `fakeuser`
- Failure reason: Unknown username or bad password
- Logon Type: 2 (Interactive)
- Source address: `::1` (IPv6 loopback)

The event was consistent with the controlled test performed during the lab.

## Security Analysis

This exercise demonstrated why security analysts must investigate authentication events rather than automatically classify every failed login as an attack.

Multiple failed login attempts followed by a successful login could indicate suspicious activity, including a potential brute-force attack.

Internal network addresses also require investigation because security threats can originate from inside an organization's network.

## Conclusion

This project provided practical experience examining Windows Security Event Logs and investigating authentication activity.

I learned how to identify important Windows Event IDs, interpret failed login events, examine logon types, and distinguish observed evidence from potential security threats.

## Future Improvements

- Investigate successful login events (4624).
- Correlate failed and successful authentication events.
- Analyze additional Windows security events.
- Explore centralized security monitoring and SIEM tools.

---

**Project Type:** Cybersecurity / SOC Analyst Training  
**Status:** Day 1 Completed
