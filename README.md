 ## Splunk-SOC-BruteForce-Detection-Lab 🛡️ SOC Home Lab: Brute-Force Attack Detection & SIEM Investigation

## 📌 Project Overview
This project demonstrates an end-to-end **Security Operations Center (SOC)** workflow—from network setup and log ingestion to attack simulation, SPL log investigation, automated alerting, and executive dashboarding using **Splunk Enterprise**.

## 🏗️ Lab Architecture
* **SIEM Server:** Splunk Enterprise on Windows 11 Host (`192.168.56.1`)
* **Attacker Machine:** Kali Linux (`192.168.56.102`)
* **Target Machine:** Metasploitable 2 Linux (`192.168.56.101`)
* **Network:** Isolated VirtualBox Host-Only Adapter (`192.168.56.0/24`)
* **Log Ingestion:** Real-time Linux security log forwarding (`vsftpd.log` / `auth.log`) via UDP Port `5140`

---

## ⚔️ Attack Simulation (Red Team)
1. **Reconnaissance:** Used **Nmap** (`nmap -sV -p 21,22,23,80 192.168.56.101`) to enumerate open services on the target.
2. **Brute-Force Attack:** Used **Hydra** (`hydra -l msfadmin -P pass.txt ftp://192.168.56.101 -t 4`) to simulate an automated password-guessing attack against the FTP service (**MITRE ATT&CK: T1110 - Brute Force**).

---

## 🔍 SOC Investigation & SPL Queries (Blue Team)

### 1. Filter Failed Authentication Attempts
```spl
source="udp:5140" "FAIL LOGIN"
````

## 📸 Project Screenshots
<img width="1356" height="718" alt="Screenshot 2026-12-30 185451" src="https://github.com/user-attachments/assets/de2599fd-8acc-455c-9f29-ca26c2227595" />

<img width="1365" height="664" alt="Screenshot 2026-12-30 184411" src="https://github.com/user-attachments/assets/9ef16b2c-5b37-4671-8233-8df07f1d526d" />

