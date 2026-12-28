# Day 3 – Operating System Basics (Windows 11)

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 3 |
| **Verified OS** | Microsoft Windows 11 Home Single Language, 64-bit, Build `26300` |
| **Verification Date** | 2026-12-28 |

---

## 1. Purpose of an Operating System

An **Operating System (OS)** is the core system software that manages hardware resources and provides a secure, consistent environment for applications and users. Key functions:

- **Resource management:** Schedules CPU time, allocates RAM, and coordinates storage and I/O.
- **Abstraction:** Offers clean interfaces (APIs, GUIs, CLIs) so applications don't talk directly to raw hardware.
- **Multitasking & isolation:** Keeps programs from corrupting each other's memory or crashing the system.
- **Security:** Enforces user authentication, permissions, firewall rules, and UAC prompts.

## 2. Processes and Services (Verified Snapshot)

- **Process:** An active instance of a running program with its own memory space and PID (Process ID).
- **Service:** A long-running background process that supports OS/application functionality (often without a visible window).

Snapshot recorded via PowerShell (`Get-Process`, `Get-Service`):
- **Total running processes:** `403`
- **Windows services:** `168` Running, `154` Stopped

Top 5 processes by memory working set at inspection time:

| Process Name | PID | Memory (MB) | Role |
| :--- | :---: | :---: | :--- |
| `Memory Compression` | `4412` | `2430.5` | Windows kernel feature compressing inactive RAM pages |
| `chrome` | `25052` | `360.9` | Google Chrome browser tab/process |
| `MsMpEng` | `7140` | `348.5` | Microsoft Defender Antivirus core engine |
| `Code` | `3596` | `327.8` | Visual Studio Code editor |
| `TeamViewer` | `30960` | `314.7` | Remote-access background application |

*Security observation:* Always review active remote-access/startup applications (like `TeamViewer`) and keep them disabled or closed when not actively needed.

## 3. Memory Management Basics

- **RAM allocation:** Each process receives virtual memory addresses mapped by the OS to physical RAM frames.
- **Memory Compression:** Windows compresses less-recently-used pages in RAM before writing them to disk, keeping multitasking fast.
- **Paging / Virtual Memory:** When RAM pressure rises, Windows moves inactive pages to the page file (`pagefile.sys`) on the NVMe SSD.
- **Cleanup:** When a process terminates, the OS reclaims its memory.

## 4. Device Drivers

A **device driver** translates generic OS requests into hardware-specific commands. Examples observed on this laptop:
- **GPU drivers:** NVIDIA (`610.91`), AMD Radeon (`32.0.32031.5009`).
- **Network drivers:** Realtek 8852BE-VT Wi-Fi 6 and Realtek GbE Ethernet.
- **Audio & input drivers:** Realtek HD Audio, ELAN touchpad driver.

*Safety rule:* Install drivers only from Windows Update, HP Support Assistant, or official hardware vendor sites (AMD/NVIDIA/Realtek).

## 5. User Accounts and Permissions

Windows separates privileges across account types:
- **Built-in `Administrator`:** Verified `Enabled: False` (good default security posture).
- **Built-in `Guest`:** Verified `Enabled: False` (prevents anonymous local access).
- **Standard / Primary User Accounts:** Used for daily tasks.
- **User Account Control (UAC):** Verified enabled (`EnableLUA = 1`), prompting for confirmation before system-wide changes occur.

*Security recommendation:* Verify that your primary login is protected by a strong password and/or Windows Hello PIN/biometrics, and avoid running daily tools elevated as Administrator. *(Specific local usernames and SIDs are intentionally omitted for privacy.)*

## 6. Windows File System Basics (`NTFS`)

All three partitions on this laptop (`C:`, `D:`, `E:`) use **NTFS** (New Technology File System). Key advantages of NTFS:
- **Access Control Lists (ACLs):** Fine-grained read, write, modify, and execute permissions per user/group.
- **Journaling:** Tracks metadata changes to reduce corruption risk after unexpected power loss.
- **Large file & volume support:** Handles modern multi-gigabyte files seamlessly.
- **Reliability features:** Supports compression, encryption (on supported editions), and hard/symbolic links.

---

## Safe Verification Commands

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
(Get-Process).Count
Get-Service | Group-Object Status | Select-Object Name, Count
Get-Volume | Where-Object { $_.DriveLetter } | Select-Object DriveLetter, FileSystem, HealthStatus
```

## Screenshot Evidence Checkpoint

- `Evidences/Day-03-Operating-System.png` — Captured & verified screenshot of **Task Manager → Processes** / OS runtime snapshot (`2026-12-28`).
