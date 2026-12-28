# Day 4 – Baseline Report: Command Line & File Navigation

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 4 |
| **Execution Date** | 2026-12-28 |
| **Environment** | Windows PowerShell `5.1.26100.10248` / `cmd.exe` on Windows 11 Build `26300` |
| **Status** | All 12 Safe Practical Exercises Executed & Verified |

---

## 1. Execution Results Summary

All 12 safe CLI exercises were completed inside `Day-04\practical_exercises\lab_sandbox\`.

- **Directory & Navigation:** `pwd`, `cd`, `mkdir`, `dir`/`ls`, and `tree /F /A` all executed cleanly.
- **File Operations:** Created `notes\welcome.txt` (`154` bytes), copied to `docs\welcome_copy.txt`, renamed to `cli_notes.txt`, moved to `archive\cli_notes.txt`, and verified contents with `type`.
- **Tool Discovery (`where.exe`):**
  - `git` → `C:\Program Files\Git\cmd\git.exe`
  - `python` → `C:\Users\<USER>\AppData\Local\Microsoft\WindowsApps\python.exe` and `C:\Users\<USER>\AppData\Local\Python\bin\python.exe` *(username redacted)*
  - `powershell` → `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- **System Info (`systeminfo`, filtered safe fields):**
  - OS Name: `Microsoft Windows 11 Home Single Language`
  - OS Version: `10.0.26300 N/A Build 26300`
  - System Manufacturer / Model: `HP` / `Victus by HP Gaming Laptop 15-fb3xxx`
  - System Type: `x64-based PC`
  - BIOS Version: `AMI F.15, 27-04-2026`
  - Total Physical Memory: `15,599 MB`
- **Network Adapters (`ipconfig`, redacted summary):**
  - Ran cleanly (`68` lines returned).
  - Adapters reported: `Ethernet`, `Wi-Fi` (active), `Wi-Fi 4`, `Wi-Fi 5`, `VMware Network Adapter VMnet1`, `VMware Network Adapter VMnet8`, `Bluetooth Network Connection 3`, `OpenVPN TAP-Windows6`, `OpenVPN Data Channel Offload`, `Local Area Connection`.
  - *(Exact IP addresses, subnet masks, and default gateways intentionally omitted for public repository privacy.)*

---

## 2. Key Learning Outcomes

1. Understood the practical difference between `cmd.exe` text commands and PowerShell object cmdlets/aliases.
2. Noted an important Windows gotcha: in PowerShell, plain `where` is an alias for `Where-Object`, so locating executables requires `where.exe`.
3. Practiced quoting paths with spaces (`"D:\OPEN HIRING\..."`).
4. Confirmed how to run safe, non-destructive diagnostics (`systeminfo`, `ipconfig`) while protecting privacy before sharing outputs publicly.

---

## 3. Observations & Evidence Status

- **Strength:** Local CLI environment and all core Windows utilities work without issues.
- **Note:** Python appears in two locations (`WindowsApps` app execution alias and `AppData\Local\Python\bin\python.exe`); good awareness point for Week 2 scripting setups.
- **Captured & Verified Evidence:**
  - `Evidences/Day-04-Command-Line-Navigation.png`
  - `Evidences/Day-04-Directory-Structure.png`
  - `Evidences/Day-04-File-Operations.png`

See [practical_exercises/README.md](practical_exercises/README.md) for exact command details and screenshot instructions.
