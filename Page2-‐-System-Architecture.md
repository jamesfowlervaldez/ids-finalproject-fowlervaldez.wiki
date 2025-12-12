# System Architecture
This page explains the architecture of the Host-Based Intrusion Detection System (HIDS), including its modular components, data flow, interactions, and reporting pipeline.

The system consists of **three primary subsystems**:

1. **Visual Integrity Monitoring**  
2. **Network Traffic Analysis**  
3. **Authentication Log Analysis**

All subsystems feed into a unified reporting engine to produce timestamped alerts and logs.

---

## 🏗️ High-Level Architecture Diagram

Below is the full logical workflow of the IDS.  
(You may replace this with a PNG diagram created in Draw.io or Google Drawings.)


                      ┌───────────────────────┐
                      │ baseline_capture.sh   │
                      └───────────┬───────────┘
                                  │
                                  ▼
                      Baseline Screenshot Saved
                                  │
                                  ▼
                 ┌─────────────────────────────────┐
                 │     compare_screenshot.sh       │
                 └───────────────┬─────────────────┘
                                 │  (MD5 Hash Check)
                                 ▼
                       MATCH or ALERT Logged
                                 │
                                 ▼
    ┌─────────────────────────────────────────────────────────┐
    │                   packet_analyzer.sh                    │
    │ --------------------------------------------------------│
    │ - SYN Scan Detection                                    │
    │ - HTTP POST Rate Analysis                               │
    │ - SSH Brute-Force Detection                             │
    │ - Loads thresholds from ids_config.conf                 │
    └───────────────────────┬─────────────────────────────────┘
                            │
                            ▼
      ┌──────────────────────────────────────────┐
      │       Consolidated IDS Report (.txt)      │
      └──────────────────────────────────────────┘

                            │
                            ▼
      ┌──────────────────────────────────────────┐
      │           Unified Log (unified.log)       │
      └──────────────────────────────────────────┘


---

## 🔧 Component Breakdown

### **1. baseline_capture.sh**
Captures and stores a *baseline screenshot* representing the system’s normal desktop state.

- Uses `scrot` for image capture  
- Saves image to `/screenshots/baseline/`  
- Logs baseline creation in `baseline.log`

**Purpose:**  
Provides a reference point for integrity comparison.

---

### **2. compare_screenshot.sh**
Captures a *current screenshot* and compares it against the baseline using MD5 hashing.

- Uses `md5sum` to compute image checksums  
- Compares baseline vs. current  
- Logs result in `comparison.log`  
- Alerts if desktop environment has changed unexpectedly

**Purpose:**  
Detects unauthorized GUI manipulation, tampering, or remote access activity.

---

### **3. packet_analyzer.sh**
The main detection engine.  
Runs multiple detection modules:

#### ✔ SYN Scan Detection  
Uses `tshark` filter:


tcp.flags.syn==1 && tcp.flags.ack==0


#### ✔ HTTP POST Anomaly Detection  
Counts POST requests over the configured capture window.

#### ✔ SSH Brute-Force Detection  
Parses `/var/log/auth.log` for repeated failures:

Failed password

#### ✔ Threshold Loading  
Imports user-defined thresholds from `ids_config.conf`.

#### ✔ Report Generation  
Creates:
- `/reports/report_<timestamp>.txt`  
- Appends summary to `/logs/unified.log`

---

## 🗂️ Configuration File: `ids_config.conf`

Example parameters:

SYN_THRESHOLD=10
POST_THRESHOLD=5
SSH_THRESHOLD=5
CAPTURE_DURATION=15 # seconds


**Purpose:**  
Makes the IDS flexible by enabling tunable detection thresholds without modifying the scripts.

---

## 🔄 Data Flow Summary

1. **Baseline** is captured once.  
2. **Current screenshot** is captured and compared.  
3. **Network traffic** is monitored.  
4. **Authentication failures** are analyzed.  
5. All results are aggregated into a **single report**.  
6. A persistent **unified log** maintains security event history.

---

## 📌 Why This Architecture Works

- **Modular:** Each component is independent but integrated.  
- **Lightweight:** Uses standard Linux tools, no heavy frameworks.  
- **Explainable:** Easy to defend during a live presentation.  
- **Extensible:** Additional detection modules can be added easily.  

This architecture satisfies the requirements for a **Beginner-to-Intermediate level IDS** while demonstrating understanding of real IDS concepts.

---

## 🔗 Next Section  
Continue to:  
➡ [[Detection Logic]]

