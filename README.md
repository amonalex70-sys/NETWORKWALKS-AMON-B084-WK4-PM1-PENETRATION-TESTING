
<div align="center">

# Web Application Penetration Testing
Conducting a black-box penetration test and vulnerability assessment to identify and evaluate security weaknesses in a web application.

<p align="center">
  <img src="https://img.shields.io/badge/Project-Penetration%20Testing-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Assessment-Black--Box-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Web%20Security-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-PenTools-404040?style=flat-square&labelColor=C00000" />  
  <img src="https://img.shields.io/badge/Testing-Web%20Application-404040?style=flat-square&labelColor=0070C0" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Program-NetworkWalks-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Week-04-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Practice-Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-C00000?style=flat-square" />
</p>

</div>

## 🛡️ Penetration Testing Project Overview

This project documents a **black-box penetration test and vulnerability assessment** of a web application to identify, analyse, and evaluate potential security weaknesses within an authorized testing environment.

The assessment follows a structured five-phase penetration-testing methodology, covering reconnaissance and footprinting, vulnerability assessment and scanning, gaining and maintaining access, covering tracks, and documentation. Each phase involves practical security testing, evidence collection, and analysis to evaluate the target's security posture.

The project aims to demonstrate the practical application of penetration-testing techniques, identify potential security risks, assess their impact, and provide appropriate remediation recommendations to improve the overall security of the target environment.

## 🎯 Penetration Testing Objectives

The primary objectives of this project are to:

- Perform reconnaissance and identify potential attack surfaces.
- Identify and assess security vulnerabilities within the target environment.
- Evaluate the effectiveness of existing security controls.
- Validate identified vulnerabilities through authorized security testing.
- Assess potential security risks and their impact.
- Document findings and provide appropriate remediation recommendations.

  
## 🛡️ Penetration Testing Purpose and Security Scope

This project provides a structured approach to conducting a **black-box penetration test and vulnerability assessment** in an authorized environment.

It supports hands-on security testing in the following areas:

- Reconnaissance and information gathering
- Network scanning and service enumeration
- Vulnerability identification and assessment
- Web application security testing
- Authorized exploitation and access validation
- Security analysis, evidence collection, and reporting

**⚠️ Security Notice:** All testing must be conducted within the explicitly authorized scope. Unauthorized access, denial-of-service attacks, social engineering, and testing outside the agreed scope are prohibited.


## ⚙️ Penetration Testing Environment Specifications

| 🧩 Component               | ⚙️ Configuration                    |
| -------------------------- | ----------------------------------- |
| 🖥️ Host OS                | Kali Linux 2026.3 (Virtual Machine) |
| 🧠 Allocated RAM           | 4 GB (4096 MB)                      |
| ⚡ Processor                | Intel Core i5 (Host Processor)      |
| 🧰 Virtualization Platform | Oracle VirtualBox                   |
| 🐉 Security Distribution   | Kali Linux 2026.3                   |
| 🔍 Assessment Type         | Black-box Penetration Testing       |
| 🌐 Target Domain           | medirozahospital.com                |
| 🛠️ Primary Toolset        | PenTools                            |
| 🎯 Assessment Focus        | Web Application Security            |


## Step 1: Information Gathering - (Reconnaissance)

**Domain Information Lookup**

Identify the target domain's IP address and retrieve basic DNS information to understand how the domain resolves across the internet.

```bash
nslookup medirozahospital.com
```
| Information | Finding |
|---|---|
| DNS Server | 8.8.8.8 |
| Target Domain | medirozahospital.com |
| Resolved IP | `199.188.201.16` |
| Local DNS (10.0.0.1) | Request timed out |

**Domain Registration Information**

Retrieve publicly available domain registration details, including registrar information, registration dates, and nameserver records.

```bash
whois medirozahospital.com
```

**Web Technology Fingerprinting**

Identify publicly detectable technologies and application components, including web server details, frameworks, scripts, and HTTP headers.

```bash
whatweb medirozahospital.com
```

<img width="1366" height="657" alt="Whateweb" src="https://github.com/user-attachments/assets/7a2f8d97-fdc3-4d55-afc1-9cc0d4d0e953" />

**HTTP Response and Header Analysis**

Examine the HTTP response, status code, and response headers to understand how the web server handles incoming requests and communicates with clients.

```bash
curl -i https://medirozahospital.com
```

**Web Application Firewall Detection**

Determine whether the target is protected by a detectable Web Application Firewall (WAF) and identify its provider, if possible.

```bash
wafw00f https://medirozahospital.com
```
<img width="628" height="394" alt="WAF_Pic" src="https://github.com/user-attachments/assets/6af76ee3-1ae0-417f-87cf-0c5060b9d28e" />

## Step 2: Vulnerability Scanning and Vulnerability Assessment

This phase involved identifying reachable hosts, exposed network ports, running services, and potential security weaknesses to understand the target's externally visible attack surface.

### Host Discovery

Verify target availability using ICMP requests.

```bash
ping 199.188.201.16
```
### Port Scanning

Identify open and filtered TCP ports using Nmap.

```bash
nmap -T4 -F 199.188.201.16
```

| Information | Result |
|---|---|
| Target IP | 199.188.201.16 |
| Host Status | Up |
| Open Ports | 67 |
| Filtered Ports | 9 |
| Tool | Nmap 7.991 |

<img width="944" height="556" alt="67portscan" src="https://github.com/user-attachments/assets/0197e9ff-35e9-4b3b-9a7f-bea12d7a180d" />

### Service and Version Detection

A follow-up Nmap scan was performed on selected open ports to identify the running services and their reported software versions.

```bash
nmap -sV -p 21,22,23,80,443 199.188.201.16
```

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | Pure-FTPd |
| 22 | SSH | Not identified |
| 23 | Telnet | Not identified |
| 80 | HTTP Proxy | HAProxy 2.0.0 or later |
| 443 | HTTPS Proxy | HAProxy 2.0.0 or later |

<img width="857" height="350" alt="Nmap Service Detection" src="https://github.com/user-attachments/assets/1f69cb40-99b3-483f-b1cf-af762e0b86eb" />

### Web Server Vulnerability Scanning

Nikto was used to identify potentially exposed resources and web server configuration weaknesses.

```bash
nikto -h https://medirozahospital.com/
```

<img width="882" height="673" alt="Nikto Scan" src="https://github.com/user-attachments/assets/445552f0-74a6-4f15-9e50-420b6b26ec21" />\

### SQL Injection (SQLi) Vulnerability Testing

Assess the website for potential SQL injection vulnerabilities by testing valid application input parameters using SQLmap. This helps identify whether user-supplied input may be vulnerable to SQL injection.

### Consolidated Vulnerability Assessment

Nmap and Nikto findings were reviewed to identify areas requiring further security investigation.

| Assessment Area | Finding |
|---|---|
| Network Exposure | Multiple open TCP ports |
| Remote Access | FTP, SSH and Telnet |
| Database Services | MySQL, MS-SQL and PostgreSQL ports reported |
| Directory Indexing | `/patient/`, `/old/`, `/staff/` |
| Sensitive Resources | Potential `.env` and JSON exposure |
| Webmail | IlohaMail 0.8.10 identified |
| Administrative Interfaces | Control panel and JAMonAdmin paths |
| HTTP Security | Five recommended security headers missing |

**Note**: Automated scan results require verification before being classified as confirmed vulnerabilities. Services detected on the hosting IP may not all belong to the target application.

## Step 3: Gaining Access

This phase involved accessing the web application's authenticated environment and examining the functionality available after login.

### Application Access – Laboratory Reports

Following authentication, the application displayed the **My Lab Reports** dashboard, providing access to laboratory report listings and individual PDF download options.

**Observed functionality:**
- Access to the laboratory reports dashboard.
- Display of pathology report records.
- Password-protected PDF reports.
- Individual report download options.

### Evidence

## Step 3: Gaining Access

This phase involved accessing the web application's authenticated environment and examining the functionality available after login.

Following authentication, the application displayed the **My Lab Reports** dashboard, providing access to laboratory report listings and individual PDF download options.

**Observed functionality:**
- Access to the laboratory reports dashboard.
- Display of pathology report records.
- Password-protected PDF reports.
- Individual report download options.

<img width="1093" height="491" alt="GainAccess" src="https://github.com/user-attachments/assets/b6de14ac-82f3-4259-a1c4-bfec910d1258" />

### PDF Password Cracking

Evaluate PDF document password security using **NetworkWalks Hash Calculator**, **NetworkWalks Password Cracker**, and **John the Ripper (JtR)**.

**Activities:**
- PDF hash extraction.
- Hash identification.
- Dictionary-based password cracking.
- Password recovery assessment.

### PDF Metadata Analysis

Used **ExifTool** to inspect PDF metadata from for additional document information. Found /old senstive information 

### Database Information Disclosure – `/old/`

Database-related information was discovered within the exposed `/old/` directory during the assessment.

**Activities:**
- Inspection of exposed directory contents.
- Identification of database-related information.
- Documentation of exposed database information.
- Assessment of potential information disclosure risks.




