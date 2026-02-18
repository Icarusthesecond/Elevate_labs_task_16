# Task 16: Incident Response Simulation

## 🚩 Project Overview
This project simulated a "Compromised User" scenario to practice the full Incident Response (IR) lifecycle. Following the **PICERL** framework, I detected a brute-force attack, contained the unauthorized user, removed malicious artifacts, and restored the system to a secure state.

## 🛠️ Tools Used
* **Linux CLI:** For detection (`w`, `grep`) and remediation (`passwd`, `pkill`).
* **Logs:** `/var/log/auth.log` for forensic timeline reconstruction.

## 🔍 Methodology (PICERL)
1.  **Preparation:** Created a test user account.
2.  **Identification:** Detected anomalous login patterns and an active session from an unauthorized IP.
3.  **Containment:** Terminated the active SSH process and locked the compromised account credential.
4.  **Eradication:** Deleted the dropped file (`/tmp/malware.sh`) and reset the user password.
5.  **Recovery:** Unlocked the account and verified system integrity.
6.  **Lessons Learned:** Documented the incident to recommend stricter password policies.

## 💻 Commands Executed
### Detection
```bash
w                           # Check active users
grep "Failed password" /var/log/auth.log