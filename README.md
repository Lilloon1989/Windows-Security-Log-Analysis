# Windows Security Log Analysis

Hands-on Windows Security Event Log investigation and SOC Analyst fundamentals.

## Project Overview

This project documents a practical investigation of Windows Security events using **Windows Event Viewer**. The lab focused on understanding credential-related activity and examining a controlled failed logon attempt.

The goal was to practice evidence-based analysis: identify what the event records show, distinguish observed facts from assumptions, and document findings without exposing personal device information.

## Skills Demonstrated

- Navigating Windows Event Viewer
- Filtering and reviewing Windows Security logs
- Investigating Windows Event IDs 5382 and 4625
- Interpreting authentication failure details and logon types
- Recognizing local versus remote source addresses
- Separating observed evidence from potential threat scenarios
- Writing investigation notes while protecting sensitive information

## Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows |
| Investigation Tool | Windows Event Viewer |
| Log Source | Windows Security |
| Investigation Type | Hands-on security event analysis |

**Privacy:** This lab was performed on a personal computer. Personal account names, computer/domain identifiers, session identifiers, and selected timestamps have been redacted from public screenshots and documentation.

## Events Investigated

| Event ID | Description | Lab result |
|---|---|---|
| 5382 | Credential Manager credential-read activity | Reviewed an event recorded as Audit Success |
| 4625 | Failed logon | Generated and investigated one controlled failed logon using a nonexistent test username |

## Investigation Findings

### Event ID 5382 — Credential Manager

The event description indicated that a stored vault credential was read. The event was marked **Audit Success**, meaning the audited action succeeded. This status alone does not establish whether the activity was authorized or malicious.

Personal identifiers were redacted before publishing the screenshot.

### Event ID 4625 — Failed Logon

A controlled test was performed using a nonexistent username. The resulting event showed:

- Test account name: `fakeuser`
- Failure reason: Unknown username or bad password
- Logon Type: 2 (Interactive)
- Source address: `::1` (IPv6 loopback)
- Status: `0xc000006d`
- Substatus: `0xc0000064`

The source address `::1` is the IPv6 loopback address, indicating that this test logon attempt originated locally on the same computer. The event was consistent with the controlled test; it was not evidence of an external attack.

## Screenshots

### Event ID 4625 — Controlled Failed Logon

![Redacted Event ID 4625 screenshot](screenshots/event-4625-redacted.png)

### Event ID 5382 — Credential Manager

![Redacted Event ID 5382 screenshot](screenshots/event-5382.png)

## Security Analysis

A single failed logon does not establish a brute-force attack. Repeated failures, followed by a successful logon, may warrant further investigation and correlation with other events.

Likewise, an internal or local source address should be evaluated in context. Analysts should avoid labeling activity malicious without supporting evidence.

## Investigation Report

See the full [Windows Security Log Investigation](Windows-Security-Log-Investigation.md) for the documented findings and assessment.

## Future Improvements

- Investigate successful logon events (4624).
- Correlate failed and successful authentication events.
- Examine additional Windows security events.
- Practice analyzing exported event logs and correlating activity.
- Explore centralized security monitoring and SIEM tools.

---

**Project Type:** Cybersecurity / SOC Analyst Training  
**Status:** Day 1 Completed
