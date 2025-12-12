# Results & Analysis
This section summarizes the detection results produced by the IDS during testing.  
Each test demonstrates how the system responds to different types of activity, including normal behavior and simulated threats.

---

# 1. Screenshot Integrity Results

The IDS successfully detected whether the desktop environment changed between runs.

### Sample Output

MATCH - No visual changes detected.
or
ALERT - Screenshot differs from baseline.


### Interpretation  
- A MATCH indicates a stable system state.  
- An ALERT signals potential tampering or unexpected GUI activity.

---

# 2. SYN Scan Detection Results

Using simulated Nmap SYN scans, the IDS captured elevated SYN-only traffic.

### Sample Output
SYN packets detected: 27
Threshold: 10
Status: ALERT - Possible SYN scan activity.


### Interpretation  
The system correctly identifies scanning behavior when packet counts exceed the configured threshold.

---

# 3. HTTP POST Activity Results

During normal traffic, POST counts remained low.  
A simulated burst of POST activity triggered the IDS.

### Sample Output

HTTP POST requests: 8
Threshold: 5
Status: ALERT - Abnormal POST activity detected.


### Interpretation  
This module is useful for identifying unusual web interactions or possible data exfiltration attempts.

---

# 4. SSH Brute-Force Detection Results

By generating repeated invalid SSH login attempts, the IDS detected brute-force behavior.

### Sample Output

SSH failed logins: 12
Threshold: 5
Status: ALERT - Potential brute-force attack.


### Interpretation  
This confirms the ability of the IDS to detect authentication-based attacks.

---

# 5. Consolidated Report Example

A typical generated report includes all detection results in one file:
**===== IDS REPORT (2025-12-07 14:33:27) =====
Screenshot Integrity: MATCH
SYN Scan Count: 27 (Threshold: 10) --> ALERT
HTTP POST Count: 8 (Threshold: 5) --> ALERT
SSH Failures: 12 (Threshold: 5) --> ALERT**


---
