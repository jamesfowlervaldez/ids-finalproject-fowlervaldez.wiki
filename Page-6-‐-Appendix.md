# Appendix  
This appendix includes supporting artifacts referenced throughout the project, such as screenshots, sample logs, example reports, and additional notes about the IDS environment.

---

# 1. Baseline & Current Screenshots

The IDS uses screenshots to detect changes in the desktop environment.

### Baseline Screenshot (Example)
*(Insert the baseline image here)*

### Current Screenshot (Example)
*(Insert the current image here)*

### Hash Comparison Output

Baseline MD5: 92ab3c1d4e9f...
Current MD5: 92ab3c1d4e9f...
Result: MATCH

_Note: Due to VM rendering limitations, captured screenshots may appear black when viewed outside the virtual machine. The hash-comparison logic still functions correctly._


---

# 2. Sample Comparison Log

Location:
  
logs/comparison.log


Example:

[2025-12-07 13:11:42] Baseline hash: 92ab3c1d4e9f
[2025-12-07 13:11:42] Current hash: 92ab3c1d4e9f
[2025-12-07 13:11:42] MATCH - No visual changes detected.


---

# 3. Sample Packet Analyzer Report

Location:  

reports/report_<timestamp>.txt


Example:

**===== IDS REPORT (2025-12-07 14:33:27) =====
Screenshot Integrity: MATCH
SYN Scan Count: 27 (Threshold: 10) --> ALERT
HTTP POST Count: 8 (Threshold: 5) --> ALERT
SSH Failures: 12 (Threshold: 5) --> ALERT**


---

# 4. Unified IDS Log (Excerpt)

Location:  
logs/unified.log


Example:

[2025-12-07 14:33:27] MATCH - No visual changes.
[2025-12-07 14:33:27] SYN = 27 (ALERT)
[2025-12-07 14:33:27] HTTP POST = 8 (ALERT)
[2025-12-07 14:33:27] SSH FAILURES = 12 (ALERT)


---

# 5. Directory Structure Reference

ids-finalproject-fowlervaldez/
│
├── scripts/
│ ├── baseline_capture.sh
│ ├── compare_screenshot.sh
│ ├── packet_analyzer.sh
│
├── logs/
│ └── unified.log
│
├── reports/
│ └── report_<timestamp>.txt
│
├── screenshots/
│ ├── baseline/
│ ├── current/
│
├── ids_config.conf
└── README.md


---

# 6. Configuration File Example

SYN_THRESHOLD=10
POST_THRESHOLD=5
SSH_THRESHOLD=5
CAPTURE_DURATION=15


---

# 7. Testing Environment

- OS: Ubuntu Linux (Virtual Machine)  
- Tools Installed: `tshark`, `scrot`, default Bash utilities  
- User Privileges: sudo required for packet capture  
- All testing performed inside a controlled academic VM environment  

---

# End of Documentation  
Thank you for reviewing this project.  


