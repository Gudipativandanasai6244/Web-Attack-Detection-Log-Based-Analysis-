Web Attack Detection and Log-Based Analysis Using Wireshark, MITRE ATT&CK Navigator, and Apache Logs

Web-Attack-Detection-Log-Based-Analysis/
│
├── README.md
├── screenshots/
│   ├── wireshark_capture.png
│   ├── http_analysis.png
│   ├── apache_logs.png
│   └── mitre_mapping.png
│
├── logs/
│   └── apache_access.log
│
├── captures/
│   └── traffic_capture.pcapng
│
└── report/
    └── investigation_report.pdf

  ## Screenshots

### Wireshark Packet Capture
![Wireshark Capture](screenshots/wireshark_capture.png)

### Apache Log Analysis
![Apache Logs](screenshots/apache_logs.png)

### MITRE ATT&CK Mapping
![MITRE Mapping](screenshots/mitre_mapping.png)


# Project Explanation

## Web Attack Detection and Log-Based Analysis Using Wireshark, MITRE ATT&CK Navigator, and Apache Logs

This project was developed to understand how cybersecurity analysts monitor network traffic, investigate web server logs, and identify potential security threats. The project combines packet analysis, log analysis, and threat intelligence frameworks to simulate a real-world Security Operations Center (SOC) investigation process.

Network traffic was captured using Wireshark while browsing websites and generating web requests. The captured packets were analyzed to examine source and destination IP addresses, protocols, request methods, URLs, and communication patterns. This helped in understanding how web traffic flows across a network and how suspicious activities can be identified.

Apache web server logs were reviewed to investigate user requests, response codes, timestamps, and accessed resources. The logs were analyzed for indicators of common web attacks such as SQL Injection (SQLi), Cross-Site Scripting (XSS), Directory Traversal, and Brute Force login attempts. Detection was performed by searching for suspicious patterns, unusual requests, and repetitive access attempts.

The investigation process involved correlating network packets with web server log entries to gain better visibility into user activity and potential threats. Any identified attack behavior could then be mapped to relevant techniques within the MITRE ATT&CK framework, providing a structured approach to understanding attacker tactics and techniques.

During the analysis period, no malicious or suspicious activities were detected. All observed traffic appeared to be legitimate web browsing activity. However, the project successfully demonstrated the complete workflow of packet capture, log investigation, attack detection methodology, and MITRE ATT&CK mapping.

This project highlights practical cybersecurity skills including network traffic analysis, web log investigation, threat hunting, attack pattern recognition, incident investigation, and security monitoring. The knowledge gained from this project is directly applicable to SOC Analyst, Cybersecurity Analyst, and Threat Detection roles.
