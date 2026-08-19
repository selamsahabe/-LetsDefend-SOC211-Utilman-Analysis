# LetsDefend-SOC211-Utilman-Analysis
### LetsDefend SOC211 - Utilman.exe Winlogon Exploit Attempt Write-up

---

## 🚨 Alert Overview
An automated security alert was triggered on endpoint host `Henry` due to an anomalous and highly suspicious process execution flow mapped to the Windows accessibility framework (`utilman.exe`) originating from the Windows logon process (`winlogon.exe`).

## 📊 Incident Metrics

| Field | Value |
| :--- | :--- |
| **Alert ID / Event ID** | 161 |
| **Rule Name** | SOC211 - Utilman.exe Winlogon Exploit Attempt |
| **Severity** | Medium |
| **Attack Type / Tactic** | Persistence / Living off the Land (LOLBin) |
| **Target Hostname** | Henry |
| **Target IP Address** | 172.16.17.149 |
| **Process Name** | Utilman.exe |
| **Parent Process** | Winlogon.exe |
| **Trigger Reason** | Command Launched from Winlogon |
| **Device Action** | Allowed |
| **MITRE ATT&CK** | [T1546.008 - Accessibility Features](https://mitre.org) |
| **Final Status** | True Positive (Contained) |

---

## 🔍 Log Investigation & Forensics Analysis
Because the endpoint security telemetry logged the execution status as **Allowed**, the command successfully ran in the environment. I executed a deep-dive host forensics analysis within the **Endpoint Security (EDR)** and **Log Management** modules.

### 📌 Timeline & Attack Reconstruction (Command History)
By auditing the workstation's command execution history, a clear adversarial footprint was established:

1. **Backdoor Setup Phase:** The adversary gained initial command execution access on the system and changed directories to perform binary hijacking:
   ```cmd
   cd C:\Windows\System32
   rename utilman.exe utilman.old
   copy cmd.exe utilman.exe
   ```
   *Analyst Note: This is a classic Windows persistence technique. By replacing the legitimate Accessibility Utility (`utilman.exe`) with the Command Prompt (`cmd.exe`), the attacker creates a backdoor that can be triggered from the Windows lock screen without any prior authentication.*

2. **Trigger Phase:** The attacker immediately forced the host system to hibernate or restart to enforce the lock screen state:
   ```cmd
   shutdown /h /t 0
   ```

3. **Execution & Privilege Escalation Phase:** Once the lock screen loaded, the attacker executed the modified utility, which spawned a persistent shell inheriting `NT AUTHORITY\SYSTEM` integrity via `winlogon.exe`. The attacker then checked current system configurations:
   ```cmd
   net user
   whoami
   ```

4. **Account Creation & Elevation:** Leveraging the SYSTEM-level shell, the attacker created a local backdoor account and nested it within the local administrators' group for permanent, high-privileged access:
   ```cmd
   net user superman onepunch123 /add
   net localgroup administrators superman /add
   ```

5. **UAC Suppression & Secondary Persistence:** To ensure seamless secondary execution, the attacker suppressed User Account Control restrictions and dropped a script into the newly created user's startup directory:
   ```cmd
   C:\Windows\explorer.exe /NOUACCHECK
   C:\Users\superman\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\RunWallpaperSetupInit.cmd
   ```

---

## 🛑 Impact Assessment & Triage
* **Execution Status:** **Successful.** The local operating system successfully carried out all registry, file system, and user management requests.
* **Network Context:** Network logs revealed persistent internal communication from a internal source address (`172.31.19.74`) hitting the machine during the precise timeline of binary alteration, indicating the vector of remote execution.

---

## 💡 Playbook Logic & Analyst Lessons Learned
* **The Classification Trap:** While this attack achieves immediate local privilege escalation, the primary defensive categorization for a permanent binary replacement of an accessibility tool under MITRE ATT&CK framework is **Persistence**. The threat actor's ultimate intent was to maintain long-term access over the asset across system reboots.
* **Proactive Defense:** Security boundaries must monitor any writes or modification privileges over system binaries inside `C:\Windows\System32\`, especially tools linked to `winlogon.exe`.

---

## 🎯 Remediation & Incident Response Actions
I closed the investigation with a successful playbook conclusion by completing the following tactical steps:

* **Host Network Isolation:** Immediately engaged EDR containment protocols to **Isolate Host `Henry`** from the enterprise network. This stopped active adversary hands-on-keyboard maneuvers and eliminated the risk of internal lateral movement.
* **Threat Erasure Recommendations:** Issued an internal escalation ticket targeting the endpoint management team to:
  1. Administrative purge and deletion of the unauthorized `superman` local account.
  2. Removal and analysis of the persistent startup payload `RunWallpaperSetupInit.cmd`.
  3. Reversal of the hijacked binary state (restore original `utilman.exe` and drop `utilman.old`).

**Final Status:** True Positive | Host Isolated | Backdoor Account Identified | Escalate for System Re-imaging.
