# SOC Analyst - Alert Triage & Incident Response

SOC alert investigation and triage - TryHackMe simulated enterprise environment.

## Performance
- Alerts Investigated: 32
- True Positive Identification: 100%
- False Positive Identification: 95%
- Mean Time to Resolve (MTTR): 2 minutes
- Mean Dwell Time: 14 minutes
- Verdict: Excellent

## Scenario 1: Data Exfiltration via DNS Tunneling

**Host:** win-3450
**User:** michael.ascot
**Attack Chain:**

1. **Initial Access / Discovery:** PowerShell execution
2. **Drive Mapping:** `net.exe use Z: \\FILESRV-01\SSF-FinancialRecords`
3. **Data Staging:** `Robocopy.exe Z:\ -> C:\Users\michael.ascot\downloads\exfiltration /E`
4. **Exfiltration:** `nslookup.exe` DNS tunneling to `haz4rdw4re.io`
5. **Cleanup:** `net.exe use Z: /delete`

**Impact:** Sensitive Financial Records from FILESRV-01 were staged and exfiltrated via DNS. Immediate host isolation, credential reset, and domain blocking required.

**Response:** Host isolated, malicious processes terminated, `haz4rdw4re.io` blocked, exfiltration folder preserved for forensics, credential reset and AD hunt for lateral movement.

## 📊 False Positives - TryHackMe Results

All 5 classified correctly.

| ID | Alert Rule | Severity | Type | Time to Resolve | Classification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1012 | Suspicious Parent Child Relationship | Low | Process | 1.37 minutes | ✅ Correct |
| 1013 | Suspicious email from external domain. | Low | Phishing | 1.28 minutes | ✅ Correct |
| 1015 | Suspicious Parent Child Relationship | Low | Process | 1.23 minutes | ✅ Correct |
| 1016 | Suspicious Parent Child Relationship | Low | Process | 1.18 minutes | ✅ Correct |
| 1014 | Suspicious email from external domain. | Low | Phishing | 1.1 minutes | ✅ Correct |

### False Positive Identification Rate: 95%

## 🎯 True Positives - TryHackMe Results

All 5 classified correctly.

| ID | Alert Rule | Severity | Type | Time to Resolve | Classification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1031 | Suspicious Parent Child Relationship | High | Process | 1.2 minutes | ✅ Correct |
| 1032 | Suspicious Parent Child Relationship | High | Process | 1.15 minutes | ✅ Correct |
| 1022 | Network drive mapped to a local drive | Medium | Execution | 0.92 minutes | ✅ Correct |
| 1023 | Suspicious Parent Child Relationship | Low | Process | 0.92 minutes | ✅ Correct |
| 1025 | Suspicious Parent Child Relationship | High | Process | 0.83 minutes | ✅ Correct |

### True Positive Identification Rate: 100%

## Skills Demonstrated
- Alert Triage (True Positive vs False Positive)
- Attack Chain Correlation
- DNS Tunneling / Exfiltration Analysis
- PowerShell, Robocopy, net.exe Abuse Detection
- Incident Escalation & Remediation
- Business Impact Assessment

## Lessons Learned
- Correlate alerts by Parent PID (3728) and host, not in isolation
- Low severity does not mean False Positive - Robocopy staging was part of active exfiltration
- Always add business context: what data / system was at risk and why that target matters




RESULT LINhttps://tryhackme.com/soc-sim/public-summary/ac6d518cec4c0c5be81aed61b72630d1f8f24cfe3fa4c0e830861d289254162927263921d43c0c73c8d34beb976af14cK; 

<img width="472" height="455" alt="image" src="https://github.com/user-attachments/assets/0c99bf1e-aed6-4597-b0a8-b9b9054dc40c" />

<img width="480" height="397" alt="image" src="https://github.com/user-attachments/assets/8660201a-ef8d-4673-948a-6823a6231045" />




















