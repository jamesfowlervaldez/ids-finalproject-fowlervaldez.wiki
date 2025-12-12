# System Architecture

This page explains the architecture of the Host-Based Intrusion Detection System (HIDS), including its modular components, internal data flow, script interactions, and reporting pipeline.

The system is built around **three primary subsystems**, all of which feed into a unified reporting engine:

1. **Visual Integrity Monitoring**  
2. **Network Traffic Analysis**  
3. **Authentication Log Analysis**

All detection outputs are consolidated into timestamped reports and a persistent unified log.

---

## 🏗️ High-Level Architecture Diagram

Below is the logical workflow of the IDS.

*(You may replace this text diagram with a PNG created in Draw.io or Google Drawings.)*

              ┌───────────────────────┐
              │   baseline_capture.sh  │
              └───────────┬───────────┘
                          │
                          ▼
              Baseline Screenshot Saved
                          │
                          ▼
         ┌─────────────────────────────────┐
         │     compare_screenshot.sh        │
         └───────────────┬─────────────────┘
                         │ (MD5 Hash Check)
                         ▼
                   MATCH or ALERT
                         │
                         ▼


┌──────────────────────────────────────────────────────────┐
│ packet_analyzer.sh │
│ ---------------------------------------------------------│
│ • SYN Scan Detection │
│ • HTTP POST Rate Analysis │
│ • SSH Brute-Force Detection │
│ • Loads thresholds from ids_config.conf │
└───────────────────────┬──────────────────────────────────┘
│
▼
┌──────────────────────────────────────────┐
│ Consolidated IDS Report (.txt) │
└──────────────────────────────────────────┘
│
▼
┌──────────────────────────────────────────┐
│ Unified Log (unified.log) │
└──────────────────────────────────────────┘


---

## 🔧 Component Breakdown

### **1. baseline_capture.sh**
Captures and stores the baseline screenshot representing the system’s normal desktop state.

**Key Functions**
- Uses `scrot` for image capture  
- Saves image to `/screenshots/baseline/`  
- Logs the operation in `baseline.log`  

**Purpose:**  
Provides the visual reference used for all future integrity comparisons.

---

### **2. compare_screenshot.sh**
Captures a current screenshot and compares it to the baseline using MD5 hashing.

**Key Functions**
- Uses `md5sum` to compute image checksums  
- Compares baseline vs. current hash values  
- Logs results to `comparison.log`  
- Issues a **MATCH** or **ALERT** depending on integrity status  

**Purpose:**  
Detects unexpected GUI changes—potential signs of tampering, unauthorized access, or screen-level manipulation.

---

### **3. packet_analyzer.sh** *(Main Detection Engine)*

Runs multiple detection modules and generates full IDS reports.

#### ✔ SYN Scan Detection
Uses a `tshark` filter to detect incomplete TCP handshakes:

```bash```
tcp.flags.syn==1 && tcp.flags.ack==0

✔ **HTTP POST Anomaly Detection**

Counts POST requests during the capture period and compares them to the threshold.

✔ **SSH Brute-Force Detection**
Parses authentication logs for repeated failed attempts:

`Failed password`

✔ Threshold Loading

Automatically imports detection thresholds from:
`ids_config.conf`

✔ **Report Generation**
Produces:

`/reports/report_<timestamp>.txt`

Appends summary lines to /logs/unified.log

🗂️ ##Configuration File: ids_config.conf

Example parameters:
SYN_THRESHOLD=10
POST_THRESHOLD=5
SSH_THRESHOLD=5
CAPTURE_DURATION=15  # seconds

**Purpose**:
Allows the IDS to be tuned without modifying script logic—similar to real security tools that separate logic from configuration.

🔄 ## Data Flow Summary

1. Baseline screenshot is captured once.
1. Current screenshot is captured and compared during IDS execution.
1. Network traffic is analyzed for SYN and POST anomalies.
1. SSH authentication failures are counted.
1. All results are aggregated into a single structured report.
1. A continuous unified log maintains historical detection events.

📌 ##Why This Architecture Works
* **Modular**: Each subsystem is independent yet integrated into one workflow.
* **Lightweight**: Uses standard Linux tools—no heavy frameworks required.
* * Explainable: Easy to describe, demonstrate, and defend during presentations.
* **Extensible**: New detection modules can be added with minimal changes.

This architecture satisfies the expectations for a Beginner–Intermediate IDS, while clearly demonstrating understanding of real intrusion detection concepts.

🔗 Next Section

➡ Detection Logic
