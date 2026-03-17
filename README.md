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

## 🔍 Detection in Wazuh

### Search Query:

```bash
data.win.system.eventID: 4625
