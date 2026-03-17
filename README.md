# 🔐 Wazuh Brute Force Detection Lab

---

## 📌 Overview
This project demonstrates how to detect a brute-force attack using **Wazuh SIEM** and a **Windows 11 endpoint**. The lab simulates multiple failed login attempts and analyzes how Wazuh detects and visualizes these events.

---

## 🛠️ Tools Used

- Wazuh SIEM
- Windows 11 (Wazuh Agent)
- VMware Workstation
- Kali Linux (optional attacker)

---

## 🧪 Lab Setup

| Component | Description |
|----------|------------|
| SIEM | Wazuh Server |
| Endpoint | Windows 11 |
| Attacker | Manual login attempts |
| Platform | VMware |
| Network | NAT |

---

## 🎯 Objective

- Simulate brute-force login attempts
- Detect failed authentication events
- Analyze logs using Wazuh
- Visualize attack patterns in SIEM dashboard

---

## ⚔️ Attack Simulation

### Step 1: Generate Failed Logins

On Windows:

- Press `Win + L`
- Enter incorrect password multiple times (10–20 attempts)

---


### Search Query:
## 🔍 Detection in Wazuh

Navigate to:


Security Events → Events


### Search Query:


data.win.system.eventID: 4625


---

## 🔎 Event Analysis

- **Event ID:** 4625  
- **Event Type:** Failed Logon  
- **Description:** Logon failure - Unknown user or bad password  
- **Log Source:** Windows Security Event Log  
- **Severity Level:** Medium (Level 5 in Wazuh)

---

## 🧠 MITRE ATT&CK Mapping

| Technique | Description |
|----------|-------------|
| T1110    | Brute Force |
| T1078    | Valid Accounts |
| T1531    | Account Access Removal |

---

## 📊 Results & Visualization

### 🔹 Wazuh Dashboard View
![Dashboard](screenshots/wazuh-brute-force-dashboard.png)

---

### 🔹 Security Event Logs (Filtered 4625)
![Events](screenshots/events.png)

---

### 🔹 Event Details (Expanded View)
![Details](screenshots/event-details.png)

---

## 📈 Key Observations

- Multiple failed login attempts detected within short time interval  
- Consistent pattern of authentication failures  
- Events grouped under `authentication_failed` rule group  
- Visual spike observed in dashboard timeline  
- Logs mapped to MITRE ATT&CK techniques  

---

## 🧠 Skills Demonstrated

- SIEM deployment and configuration  
- Endpoint monitoring using Wazuh agent  
- Windows event log analysis  
- Threat detection and investigation  
- Brute-force attack simulation  
- Security event correlation  
- MITRE ATT&CK mapping  

---

## 💥 Conclusion

This lab demonstrates how a Security Information and Event Management (SIEM) system like **Wazuh** can effectively detect and analyze brute-force attacks using Windows security logs. It replicates real-world SOC workflows including log monitoring, alert analysis, and threat identification.

---
