# Windows Security Log Investigation

## 1. Objective

The purpose of this investigation was to examine Windows Security Event Logs to identify potentially suspicious login activity and understand how Windows records security-related events.

## 2. Environment

- Operating System: Windows
- Tool: Windows Event Viewer
- Log Source: Windows Security

## 3. Events Investigated

- **Event ID 5382:** Credential Manager activity.
- **Event ID 4625:** Failed logon attempt.

## 4. Findings

**Event ID 4625**

- Account Name: `fakeuser`
- Timestamp: 12/22/2026 11:11:49 AM
- Failure Reason: Unknown username or bad password
- Logon Type: 2 (Interactive)
- Workstation: [REDACTED]
- Source Network Address: `::1`

## 5. Security Assessment

The failed login attempt involved an unrecognized account name. The source address `::1` indicates that the attempt originated locally on the workstation.

The activity was consistent with a controlled test performed during this investigation. A single failed login does not establish a brute-force attack.

Additional monitoring and event correlation would be necessary to determine whether similar activity occurs outside the controlled test.

## 6. Conclusion

This investigation demonstrated how Windows Security Event Logs can be used to examine authentication activity.

I successfully located and investigated Event IDs 5382 and 4625 using Windows Event Viewer. I learned how to identify account information, logon types, timestamps, and failure reasons.

This exercise provided practical experience in basic security event analysis and recognizing activity that may require further investigation.
