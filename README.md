# windows-log-analysis-attack-simulation
 Windows Event Viewer log analysis and brute force attack simulation lab

https://www.youtube.com/watch?v=PMInMI2CjMg 

 Project Overview
This technical lab demonstrates end-to-end competency in security monitoring, log analysis, and incident response within a Windows environment. The project simulates a malicious brute force attack via Remote Desktop Protocol (RDP) to analyze the resulting authentication events and telemetry inside Windows Event Viewer.

 Key Objectives & Methodology
* **Telemetry Configuration:** Configured local security policies to audit account logon events for both successes and failures.
* Simulated a multi-stage brute force attack locally and over RDP to trigger account lockouts.
* Filtered and interpreted Event IDs (4625 and 4624) to locate attacker workstation names and source IP addresses.
* Outlined containment strategies, including temporary IP blocking via firewalls to stop active threats.

---

  Tools & Technologies Used
* Windows 11 Virtual Machine (VM)
* Windows Event Viewer, Local Security Policy
* Remote Desktop Protocol (RDP)
*  NIST SP 800-61 (Incident Handling Guide)

---

  Step-by-Step Lab Walkthrough

### 1. Enabling Security Auditing
To ensure high-quality log telemetry, I configured the Windows Local Security Policy to explicitly log all account lockout and logon successes/failures.
<img width="542" height="390" alt="image" src="https://github.com/user-attachments/assets/b04366ed-2d2c-4a44-a76b-ef1369cdcbf6" />


### 2. Simulating the Brute Force Attack
I executed repeated failed login attempts to test the local account lockout threshold policy (configured to 3 invalid attempts before triggering a 2-minute lockout penalty). 
<img width="716" height="532" alt="image" src="https://github.com/user-attachments/assets/d2a3c688-cd7d-46ee-89de-36fc6cfac4dd" />


### 3. Log Infiltration and Triage
Using Windows Event Viewer, I opened the security logs to isolate the attack activity. Because of high log noise, I leveraged advanced filtering using specific Windows Event IDs:
* **Event ID 4625:** An account failed to log on (Audit Failure).
* **Event ID 4624:** An account successfully logged on (Audit Success).

By analyzing a successful login immediately following a wave of 4625 events, I validated an account compromise scenario.
<img width="716" height="541" alt="image" src="https://github.com/user-attachments/assets/aa6e54eb-6f80-447c-b015-31d563b52b56" />


### 4. Extracting Attacker Telemetry (RDP Simulation)
To mimic a realistic external threat vector, I initiated a brute force attack over RDP from a host machine. By deep-diving into the XML/General properties of Event ID 4625, I successfully extracted:
* Workstation Name - The source device name of the attacker.
* Source Network Address - The specific IP address initiating the connection.

### 5. Containment & Remediation Action Plan
In a live Security Operations Center (SOC) environment, this telemetry enables immediate remediation. The identified source IP address would be fed into a firewall rule blocklist to immediately neutralize the attack vector and defend system integrity.

<img width="964" height="602" alt="image" src="https://github.com/user-attachments/assets/3f739394-c03e-4010-9c1d-c84d782b898e" />

