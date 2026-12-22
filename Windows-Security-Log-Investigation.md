# Windows Security Log Investigation

## 1. Objective

The purpose of this investigation was to examine Windows Security Event Logs to identify potentially suspicious login activity and understand how Windows records security-related events.

## 2. Environment

- Operating System: Windows
- Tool: Windows Event Viewer
- Log Source: Windows Security
- Privacy note: Personal account, computer, domain, session, and exact timestamp details have been redacted from this public portfolio.

## 3. Events Investigated

- **Event ID 5382:** Credential Manager activity.
- **Event ID 4625:** Failed logon attempt.

## 4. Findings

### Event ID 5382 — Credential Manager

- Account Name: [REDACTED]
- Account Domain: [REDACTED]
- Logon ID: [REDACTED]
- Timestamp: [REDACTED]
- Audit status: Audit Success

The event was recorded as Audit Success. This indicates that the audited activity succeeded; it does not, by itself, establish whether the activity was authorized or malicious. The account and session identifiers were redacted because this investigation was performed on a personal computer.

### Event ID 4625 — Failed Logon

- Account Name: `fakeuser` (controlled test account name)
- Timestamp: [REDACTED]
- Failure Reason: Unknown username or bad password
- Status: `0xc000006d`
- Substatus: `0xc0000064`
- Logon Type: 2 (Interactive)
- Workstation: [REDACTED]
- Source Network Address: `::1` (IPv6 loopback)

The event was generated during a controlled test using a nonexistent username. The source address `::1` indicates that the attempt originated locally on the same computer.

## 5. Security Assessment

The failed logon was consistent with the controlled test performed during this investigation. A single failed login does not establish a brute-force attack.

The Event ID 5382 record showed Audit Success, but that status alone does not prove that the credential-related activity was malicious or benign.

Additional monitoring and event correlation would be necessary to determine whether similar activity occurs outside the controlled test.

## 6. Conclusion

This investigation demonstrated how Windows Security Event Logs can be used to examine authentication and credential-related activity.

I located and investigated Event IDs 5382 and 4625 using Windows Event Viewer. I practiced identifying event details, interpreting logon types and failure codes, and distinguishing observed evidence from potential security threats.

This exercise provided practical experience in basic security event analysis and documenting findings while protecting personal information.
