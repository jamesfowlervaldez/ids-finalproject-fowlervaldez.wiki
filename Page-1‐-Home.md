# Host-Based Intrusion Detection System (IDS)
## Final Project – CIS 3370 (Fall 2025)
**Author:** James Mason Fowler-Valdez  
**Instructor:** Dr. Gonzalo D. Parra  
**Course:** Intrusion Detection Systems (IDS)

---

## 📌 Overview

This project implements a **lightweight Host-Based Intrusion Detection System (HIDS)** using Bash scripting, Linux utilities, and simple statistical thresholds.  
It monitors:

- **Network-level indicators** (SYN scans, abnormal HTTP POST activity)  
- **Host-level indicators** (desktop integrity via screenshot hashing)  
- **Authentication attacks** (SSH brute-force attempts)

Results are saved into timestamped **reports** and a consolidated **unified log**, forming a complete, auditable record of system security events.

This Wiki serves as the **official final report** for the project.

---

## 🧩 Features

- **Baseline & Current Screenshot Comparison** (MD5 hashing)
- **Network Traffic Inspection** using `tshark`
- **SYN Scan Detection**  
- **HTTP POST Rate Anomaly Detection**  
- **SSH Brute-Force Detection** (`auth.log` parsing)
- **Configurable Thresholds** (`ids_config.conf`)
- **Automated Report Generation**
- **Modular Script Architecture**

---

## 📂 Project Directory Structure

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
│ └── current/
│
├── ids_config.conf
└── README.md


---

## 📘 Wiki Contents

Use the sidebar (or click below) to navigate:

- [[System Architecture]]  
- [[Detection Logic]]  
- [[Implementation Guide (Setup & Usage)]]  
- [[Results & Analysis]]  
- [[Appendix (Screenshots, Logs, and Reports)]]

---

## 🎯 Project Mission

To build a **functional, host-based IDS** from scratch using simple Linux tools while demonstrating:

- Understanding of IDS concepts  
- Ability to monitor network and host activity  
- Skills in Bash scripting and automation  
- Production of analyzable logs and reports  

This project demonstrates not only detection capability but also documentation, reporting, and system organization.

---

## 🏁 Final Deliverables

The final IDS system includes:

- Fully functional monitoring scripts  
- Configuration file  
- Testing logs  
- Final report (this Wiki)  
- Project board with Issues & Story Points  
- README documentation  


