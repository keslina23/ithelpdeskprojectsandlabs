# 🛠️ Job Ticket 2: Cannot Access Websites – DNS Error

## 📌 Overview
This project documents the troubleshooting and resolution of a DNS issue where a user was unable to access websites. The system appeared to be properly configured, but the DNS server was not responding.

---

## 🎯 Objective
Diagnose and resolve the issue preventing the user from accessing websites by identifying and fixing DNS-related problems.

---

## 🖥️ Environment
- Windows 10/11 client machine  
- Domain environment (Active Directory)  
- Remote Desktop Connection (RDP)  
- Jira Ticketing System  

---

## 📩 Ticket Description
User reported they were unable to access any websites.  
Browser displayed error:
> "Server IP address could not be found"

---

## 🔧 Troubleshooting Steps

### 1. Remote Access
- Connected to the user's machine using **Remote Desktop Connection (RDP)**
- Used hostname/IP address from the domain controller/admin system

---

### 2. Run Network Diagnostics
- Launched **Windows Network Diagnostics**
- Result:
  > “The DNS server is not responding”

---

### 3. Check Network Configuration
Opened Command Prompt and ran:

```bash
ipconfig /all
