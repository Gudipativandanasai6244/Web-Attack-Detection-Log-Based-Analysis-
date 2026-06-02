# Web-Attack-Detection-Log-Based-Analysis-
Web Attack Detection Log-Based Analysis is a cybersecurity project that analyzes web server logs to detect malicious activities like SQL injection, XSS, brute force, and suspicious requests using pattern-based detection to improve threat detection, monitoring, and web application security.

# Web Attack Detection and Log-Based Analysis Using Wireshark, MITRE ATT&CK Navigator, and Apache Logs

## Project Overview

This project focuses on detecting and analyzing web-based attacks through network traffic monitoring and web server log analysis. By using Wireshark to capture packets and Apache logs to investigate web requests, suspicious activities are identified and mapped to the MITRE ATT&CK framework for threat classification and reporting.

## Project Objective

To detect web attacks by analyzing Apache web server logs and network traffic, then map identified attack techniques to the MITRE ATT&CK framework for security investigation and reporting.

## Tools Used

* Wireshark
* MITRE ATT&CK Navigator
* Apache Web Server Logs
* Windows/Linux System

## Architecture

Web Traffic → Apache Server Logs → Wireshark Packet Analysis → Attack Detection → MITRE ATT&CK Mapping → Investigation Report

## Methodology

1. Generate web traffic by browsing websites.
2. Capture network packets using Wireshark.
3. Analyze HTTP requests and responses.
4. Review Apache server logs for suspicious activities.
5. Detect attack patterns such as:

   * SQL Injection
   * Cross-Site Scripting (XSS)
   * Directory Traversal
   * Brute Force Attacks
6. Investigate timestamps, source IPs, targeted resources, and response codes.
7. Map detected attacks to MITRE ATT&CK techniques.
8. Create findings and security reports.

## MITRE ATT&CK Mapping

| Attack Type                       | Technique ID | Technique Name                    |
| --------------------------------- | ------------ | --------------------------------- |
| Brute Force                       | T1110        | Brute Force                       |
| Public-Facing Application Exploit | T1190        | Exploit Public-Facing Application |
| Credential Access                 | T1078        | Valid Accounts                    |

## Sample Finding

* Attack Type: Brute Force
* Source IP: 192.168.1.10
* Target: login.php
* MITRE Technique: T1110
* Severity: Medium

## Expected Outcomes

* Detection of suspicious web requests
* Identification of attack patterns
* MITRE ATT&CK technique mapping
* Security investigation report generation

## Conclusion

This project demonstrates how network traffic analysis and web server log investigation can be used to detect web attacks, understand attacker behavior, and improve security monitoring through the MITRE ATT&CK framework.

## Results

The project successfully captured and analyzed web traffic using Wireshark and Apache server logs. Network packets and web requests were examined to identify potential security threats and suspicious activities.

During the analysis, HTTP requests, source and destination IP addresses, URLs, timestamps, and response codes were reviewed. The collected data was checked for indicators of common web attacks such as SQL Injection, Cross-Site Scripting (XSS), Directory Traversal, and Brute Force attempts.

No suspicious or malicious activities were identified during the monitoring period. All observed traffic appeared to be legitimate user-generated web browsing activity. Although no attacks were detected, the project demonstrated the complete process of packet capture, log analysis, attack investigation, and MITRE ATT&CK mapping.

The project provided hands-on experience in network traffic monitoring, web server log analysis, and cybersecurity investigation techniques, helping to build practical skills in threat detection and incident analysis.

Author :
Gudipati Vandana Sai

Cybersecurity Enthusiast | SOC Analyst Aspirant

GitHub: https://github.com/yourusername
LinkedIn: https://www.linkedin.com/in/yourprofile
Email: gvandanasai@gmail.com
Acknowledgments

This project was developed for learning and demonstrating practical skills in network traffic analysis, web attack detection, log analysis, and MITRE ATT&CK framework mapping.

