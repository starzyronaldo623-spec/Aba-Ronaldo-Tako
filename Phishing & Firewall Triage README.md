# TryHackMe SOC Simulator - Phishing & Firewall Triage

## What I Did
Triaged 4 SOC alerts in the TryHackMe SOC Simulator. Investigated phishing emails and firewall blocks. Classified each alert as True Positive or False Positive based on evidence.

## Results
- True Positive Rate: 100%
- False Positive Rate: 100%
- Alerts Closed: 4
- Mean Time to Resolve: 6 minutes

## Alerts Investigated

### 8815 - Phishing - True Positive
- Evidence: Phishing email with malicious indicators
- Action: Escalated, blocked IOCs

### 8816 - Firewall - True Positive
- Evidence: Firewall blocked connection to blacklisted URL
- Source: 10.20.2.17
- Destination: 67.199.248.11
- Action: Escalated, blocked destination

### 8817 - Phishing - True Positive
- Evidence: Email impersonating Microsoft
- Sender: no-reply@m1crosoftsupport.co
- Fake URL: https://m1crosoftsupport.co/login
- Trick: Used number 1 instead of letter i in microsoft
- Fake Alert: Unusual sign-in from Lagos, Nigeria
- Action: Blocked domain, escalated for password reset check

### 8814 - Phishing - False Positive
- Evidence: No malicious indicators found
- Action: Closed as False Positive

## Skills Used
- Phishing Analysis
- IOC Extraction
- Firewall Log Analysis
- Incident Classification
- Escalation & Remediation

<img width="604" height="432" alt="image" src="https://github.com/user-attachments/assets/efee2efb-a62b-47c7-adfe-5bef0fcc05af" />

<img width="546" height="355" alt="image" src="https://github.com/user-attachments/assets/beec931a-009c-4ad6-993c-c856a746a598" />


**Verified TryHackMe Result:** [View Public Summary](https://tryhackme.com/soc-sim/public-summary/3460fb910948f83466f0a7c45c6cf896dff6e8d1f2228289526b61581fe3677df92d44a1f326d7df367a7726ce82624c)



































