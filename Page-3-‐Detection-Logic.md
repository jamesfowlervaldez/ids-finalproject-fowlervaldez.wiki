# Detection Logic

This section describes the detection mechanisms used by the Host-Based Intrusion Detection System (HIDS).  
Each module is designed to identify a specific category of suspicious activity occurring on the host system.

The IDS analyzes three major indicators:

1. **Screenshot integrity** (detecting unexpected visual changes)  
2. **Network traffic anomalies** (SYN scans, POST bursts)  
3. **Authentication failures** (SSH brute-force attempts)

---

# 1. Screenshot Integrity Detection

The IDS performs a visual integrity check by comparing a newly captured screenshot against a known baseline.  
This mechanism helps reveal unauthorized desktop changes, GUI tampering, or remote access activity.

## **Method**

1. A baseline screenshot is captured using `scrot` and stored in:  
`/screenshots/baseline/`


2. During each IDS run, a new screenshot is captured and saved to:  
`/screenshots/current/`


3. MD5 hashes are computed for each image using:
```bash```
md5sum <file>

4. Hash values are compared to detect visual differences.

**Detection Outcomes**

**MATCH **– No change detected; desktop integrity is preserved.
**ALERT **– Hash mismatch; unexpected or unauthorized visual change detected.

## 2. SYN Scan Detection

SYN scans are commonly used by attackers to enumerate open ports.
The IDS detects potential scanning activity by identifying incomplete TCP handshakes.

**Method**
`tshark` is executed with the following filter:
`tcp.flags.syn == 1 && tcp.flags.ack == 0`

This detects SYN packets that did not receive a SYN/ACK response—behavior typical of tools such as Nmap.

**Threshold-Based Alerting**

The number of SYN packets captured is compared to the threshold defined in:
`ids_config.conf`

Example:
SYN_THRESHOLD=10

If the observed count exceeds the threshold, the IDS flags a possible SYN scan.

## 3. HTTP POST Activity Detection
Unusual HTTP POST behavior may indicate:
* Unauthorized file uploads
* Data exfiltration attempts
* Abnormal web application interaction

**Method**
tshark monitors POST requests using:
`http.request.method == "POST"`

**Threshold-Based Alerting**
POST count is compared against:
`POST_THRESHOLD=<value>`

If exceeded, the IDS reports an HTTP POST anomaly.

## 4. SSH Brute-Force Detection
Multiple failed SSH login attempts often indicate brute-force attacks.

**Method**
The IDS examines the system authentication log:
`/var/log/auth.log`

Searching for failures:
`grep "Failed password" /var/log/auth.log`

The count is compared to:
`SSH_THRESHOLD=<value>`
If the number of failures exceeds the threshold, a brute-force warning is generated.

## 5. Unified Reporting
Each detection module writes results to a consolidated report created by:
`packet_analyzer.sh`

**Report Output**
Reports are saved in:
`/reports/report_<timestamp>.txt`

**Unified Historical Log**
A cumulative log is maintained at:
`/logs/unified.log`

**Report Contents**
Each report includes:
* Timestamp
* Screenshot integrity status
* SYN scan analysis
* HTTP POST anomaly analysis
* SSH brute-force results
* Summary of threshold violations
This unified reporting structure provides a complete snapshot of system activity for each IDS run.
