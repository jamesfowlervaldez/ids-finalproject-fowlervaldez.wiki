# Implementation Guide (Setup & Usage)

This section explains how to install, configure, and run the Host-Based Intrusion Detection System (HIDS).  
It includes system requirements, setup steps, file configuration details, and instructions for executing each component of the IDS.

---

# 1. System Requirements

The IDS is designed to run on a lightweight Linux environment.  
The following tools and packages are required:

## Software Requirements
- Ubuntu Linux (recommended)
- Bash shell
- `tshark`
- `scrot`
- `grep`, `awk`, `sed`, `md5sum` (default in most Linux distributions)
- sudo privileges

## Hardware Requirements
Minimal:
- 1 CPU core  
- 1 GB RAM  
- ~250 MB storage for screenshots and logs  

---

# 2. Installation and Setup

Follow the steps below to prepare the IDS environment on a fresh Linux system.

---

## Step 1 – Install Dependencies

Run the following commands to install required packages:

```bash
sudo apt update
sudo apt install tshark scrot -y```

**tshark** enables packet capture, and **scrot** enables screenshot generation.

## Step 2 - Clone the Repository

Download the project files from GitHub:
`git clone https://github.com/<your-username>/ids-finalproject-fowlervaldez.git`
`cd ids-finalproject-fowlervaldez`

## Step 3 - Verify Project Folder Structure

The structure should match:

ids-finalproject-fowlervaldez/
│
├── scripts/
│   ├── baseline_capture.sh
│   ├── compare_screenshot.sh
│   ├── packet_analyzer.sh
│
├── logs/
├── reports/
├── screenshots/
│   ├── baseline/
│   ├── current/
│
├── ids_config.conf
└── README.md

## Step 4 - Make All Scripts Executable

`chmod +x scripts/*.sh`
`dos2unix scripts/*.sh` 
  # optional, prevents Windows line-ending issues


## Step 5 - Configure Thresholds

All detection thresholds are stored in:
`ids_config.conf`

Example values:
SYN_THRESHOLD=10
POST_THRESHOLD=5
SSH_THRESHOLD=5
CAPTURE_DURATION=15   
# seconds

You may adjust any values depending on expected system behavior.

## 3 Running the IDS Components
The IDS consists of three primary scripts
Below are usage instructions.

## 3.1 Generating the Baseline Screenshot
The baseline screenshot is captured once at the beginning:

./scripts/baseline_capture.sh

This will:

- Capture a full-screen image
- Store it in /screenshots/baseline/
- Log the operation

## 3.2 Running Screenshot Integrity Comparison
To compare the current system state to the baseline:

`./scripts/compare_screenshot.sh`

This script:
- Captures a new screenshot
- Computes its MD5 hash
- Compares it to the baseline hash
- Reports MATCH or ALERT
- Logs results to `comparison.log`

## 3.3 Running the Packet Analyzer (Network + SSH Detection)

The main IDS engine is executed with:
`./scripts/packet_analyzer.sh`
This performs:
* SYN scan analysis
* HTTP POST anomaly detection
* SSH brute-force attempt detection
* Threshold comparison
* Report creation
* Unified log updates

Output includes:
* A detailed .txt report in /reports/
* A summary entry appended to /logs/unified.log

## 4. Viewing Reports and Logs
**Latest Report**
Navigate to the reports directory
`ls reports/`
`cat reports/report_<timestamp>.txt`

**Unified Log History**
`cat logs/unified.log`

These logs contain timestamps and detection results for every run of the IDS.

## 5. Resetting the IDS

If you need to regenerate the baseline (e.g., after UI changes):
1. Delete old baseline screenshots:
`rm screenshots/baseline/*`

2. Capture a new baseline:
`./scripts/baseline_capture.sh`

3. Clear logs (optional):
`> logs/unified.log`

## 6. Trouble Shooting

**Issue: `tshark` permissions error**
Solution:
``sudo apt install scrot``

**Issue: `scrot` command not found**
solution:
`sudo apt install scrot`

**Issue: Reports not generating**

Check for missing folders:
``logs/
`reports/`
`screenshots/baseline/`
`screenshots/current/`

## 7. Summary of Usage Commands
# Capture baseline
./scripts/baseline_capture.sh

# Compare current screenshot
./scripts/compare_screenshot.sh

# Run packet analyzer (SYN, POST, SSH)
./scripts/packet_analyzer.sh

# View logs
cat logs/unified.log

# View reports
cat reports/report_<timestamp>.txt
