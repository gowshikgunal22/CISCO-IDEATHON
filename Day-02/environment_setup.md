# Day 2 – Environment Setup & Tool Verification

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 2 |
| **Device** | Victus by HP Gaming Laptop 15-fb3xxx |
| **Operating System** | Microsoft Windows 11 Home Single Language (64-bit, Build 26300) |
| **Verification Date** | 2026-12-28 |
| **Status** | Verified (Read-Only Inspection) |

> **Safety Note:** No unnecessary installations were performed, no security controls were disabled, and no passwords, product keys, serial numbers, MAC addresses, or private credentials are recorded in this document.

---

## 1. Windows 11 System Information (Verified)

| Property | Verified Value |
| :--- | :--- |
| **Edition** | Microsoft Windows 11 Home Single Language |
| **Version / Build** | `10.0.26300` (Build `26300`) |
| **Architecture** | 64-bit (`x64-based PC`) |
| **Manufacturer / Model** | HP – Victus by HP Gaming Laptop `15-fb3xxx` |
| **OS Install Date** | `2025-10-03` |
| **Last Boot Time (at check)** | `2026-12-28 19:10:47` |

---

## 2. Windows Security & Antivirus Status (Verified)

Inspected via read-only PowerShell (`Get-MpComputerStatus`).

| Security Feature | Verified Status |
| :--- | :--- |
| **Antivirus Enabled** | `True` |
| **Real-Time Protection** | `True` |
| **Antispyware Enabled** | `True` |
| **Behavior Monitor** | `True` |
| **Signature Version** | `1.469.7.0` |
| **Signatures Last Updated** | `2026-12-28 14:58:53` |
| **Quick Scan Age (days)** | `1` |
| **User Account Control (UAC)** | Enabled (`EnableLUA = 1`) |
| **PowerShell Execution Policy (`CurrentUser`)** | `RemoteSigned` |

**Assessment:** Microsoft Defender Antivirus is active, up to date, and ran a quick scan within the past day. UAC is enabled. No settings were altered.

---

## 3. Windows Firewall Status (Verified)

Inspected via read-only PowerShell (`Get-NetFirewallProfile`).

| Network Profile | Firewall Enabled | Inbound Default | Outbound Default |
| :--- | :---: | :--- | :--- |
| **Domain** | `True` | Windows Default (`Block`) | Windows Default (`Allow`) |
| **Private** | `True` | Windows Default (`Block`) | Windows Default (`Allow`) |
| **Public** | `True` | Windows Default (`Block`) | Windows Default (`Allow`) |

*Note: PowerShell reported `NotConfigured` for explicit group-policy overrides on Inbound/Outbound actions, meaning standard Windows Defender Firewall defaults apply (block unsolicited inbound, allow outbound).*

**Firewall Awareness:**
- Keep **all three profiles enabled** at all times.
- Classify café, airport, or campus guest Wi-Fi as **Public** to restrict device discovery and file sharing.
- Review app firewall prompts carefully before clicking *Allow access*.

---

## 4. Windows Update Status (Verified)

Recent installed updates inspected via `Get-HotFix`:

| HotFix ID | Type | Installed On |
| :--- | :--- | :--- |
| `KB5143899` | Update | `2026-12-12` |
| `KB5135565` | Security Update | `2026-12-11` |
| `KB5137299` | Update | `2026-12-11` |
| `KB5121794` | Update | `2026-10-15` |
| `KB5054156` | Update | `2025-10-11` |

**Best Practice:** Check **Settings → Windows Update** weekly and restart promptly after cumulative/security patches.

---

## 5. Installed Development Tools & Command-Line Availability

| Tool / Utility | Status | Verified Version / Path |
| :--- | :---: | :--- |
| **Windows PowerShell** | Available | `5.1.26100.10248` (`C:\windows\System32\WindowsPowerShell\v1.0\powershell.exe`) |
| **Command Prompt (`cmd`)** | Available | `C:\Windows\System32\cmd.exe` |
| **Git** | Available | `git version 2.53.0.windows.1` |
| **Visual Studio Code** | Available | `1.149.0` |
| **Python** | Available | `Python 3.14.3` |
| **Node.js** | Available | `v24.14.1` |
| **GCC (MSYS2)** | Available | `15.2.0` |
| **Winget (Package Manager)** | Available | `v1.30.320` |
| **Microsoft Edge** | Available | `159.0.4402.78` |
| **Google Chrome** | Available | `159.0.8154.113` |
| **Java (`java`)** | Not installed | Not on `PATH` (not required for Week 1) |
| **WSL** | Not installed | Optional for future weeks (not required for Week 1) |

### Basic System Utilities Check

All core built-in Windows utilities required for Week 1 are verified available:
- `taskmgr` (`C:\windows\system32\Taskmgr.exe`)
- `msinfo32` (`C:\windows\system32\msinfo32.exe`)
- `explorer` (`C:\windows\explorer.exe`)
- `notepad` (`C:\windows\system32\notepad.exe`)
- `ipconfig` (`C:\windows\system32\ipconfig.exe`)
- `systeminfo` (`C:\windows\system32\systeminfo.exe`)
- `tree` (`C:\windows\system32\tree.com`)
- `where` (PowerShell alias / `where.exe`)

---

## 6. Readiness Conclusion

The existing HP Victus Windows 11 environment already contains all approved tools needed for Week 1 (Git, VS Code, PowerShell, CMD, modern browsers, `winget`, Python, Node.js, and built-in system utilities). **No additional software installations were required.**

---

## Screenshot Evidence Checkpoint

Captured & verified in `Evidences/` (observed snapshot: `2026-12-28`):
1. `Day-02-System-Information.png` — Windows 11 system information (`msinfo32` / About).
2. `Day-02-Windows-Security.png` — Windows Security dashboard (*Virus & threat protection* and *Firewall & network protection*).
3. `Day-02-Lab-Safety-Notes.png` — Reviewed [lab_safety.md](lab_safety.md) notes.
