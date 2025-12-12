# Host-Based Intrusion Detection System (IDS)
**Final Project – CIS 3370 (Fall 2025)**  
**Author:** James Mason Fowler-Valdez  
**Instructor:** Dr. Gonzalo D. Parra  
**Course:** Intrusion Detection Systems (IDS)

---

## 📌 Overview
This project implements a lightweight **Host-Based Intrusion Detection System (HIDS)** using Bash scripting, Linux utilities, and configurable statistical thresholds.  
The system monitors:

- **Network-level indicators:** SYN scans, abnormal HTTP POST activity  
- **Host-level indicators:** desktop integrity via screenshot hashing  
- **Authentication-based attacks:** SSH brute-force attempts  

All results are saved into timestamped reports and a consolidated unified log, forming a complete, auditable record of system activity.

This Wiki serves as the **official final report** for the project.

---

## 🧩 Features

- Baseline & current screenshot comparison (MD5 hashing)  
- Network traffic inspection using `tshark`  
- SYN scan detection  
- HTTP POST anomaly detection  
- SSH brute-force detection (`auth.log` parsing)  
- Configurable thresholds (`ids_config.conf`)  
- Automated report generation  
- Modular script architecture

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

Use the sidebar, or click below to navigate:

- [[System Architecture]]
- [[Detection Logic]]
- [[Implementation Guide (Setup & Usage)]]
- [[Results & Analysis]]
- [[Appendix]]

---

## 🎯 Project Mission

To build a functional, host-based IDS from scratch using standard Linux tools, demonstrating:

- Understanding of IDS principles and detection logic  
- Ability to monitor host and network activity  
- Skills in Bash scripting and automation  
- Creation of analyzable logs and structured reporting  

This project highlights both detection capabilities **and** strong documentation practices.

---

## 🏁 Final Deliverables

The final IDS system includes:

- Fully functional monitoring scripts  
- Configuration file  
- Testing logs & reports  
- Complete final report (this Wiki)  
- GitHub Project Board with Issues & Story Points  
- Full README documentation

---

