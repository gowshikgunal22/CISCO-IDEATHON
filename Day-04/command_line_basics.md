# Day 4 – Command Line & File Navigation Basics (Windows)

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 4 |
| **Shells Covered** | Windows Command Prompt (`cmd.exe`) & Windows PowerShell (`5.1.26100.10248`) |
| **Practice Directory** | `Day-04\practical_exercises\lab_sandbox\` |

---

## 1. Command Prompt (`cmd`) vs. PowerShell

| Feature | Command Prompt (`cmd.exe`) | Windows PowerShell |
| :--- | :--- | :--- |
| **Design** | Classic text-based DOS-heritage shell | Modern object-oriented shell & scripting engine |
| **Output** | Plain text streams | Structured .NET objects (pipeable with `|`) |
| **Commands** | Short commands (`dir`, `copy`, `move`, `ren`) | Verb-Noun cmdlets (`Get-ChildItem`, `Copy-Item`) with short aliases (`ls`, `cp`, `mv`, `cat`, `pwd`) |
| **Best For** | Simple legacy batch scripts & quick classic commands | System administration, automation, modern Windows labs |

*Tip:* Always quote paths that contain spaces: `cd "D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON"`.

---

## 2. Core Safe Commands Reference

| Task | Command Prompt (`cmd`) | PowerShell (Cmdlet / Alias) | Safety Note |
| :--- | :--- | :--- | :--- |
| **Print working directory** | `cd` (no args) | `Get-Location` / `pwd` | Read-only |
| **Change directory** | `cd <path>` | `Set-Location <path>` / `cd` | Read-only navigation |
| **List directory contents** | `dir` | `Get-ChildItem` / `ls` / `dir` | Read-only |
| **Create directory** | `mkdir <name>` | `New-Item -ItemType Directory` / `mkdir` | Safe in practice folder |
| **Show directory tree** | `tree /F /A` | `tree /F /A` | Read-only |
| **Copy file** | `copy <src> <dst>` | `Copy-Item` / `cp` | Avoid overwriting important files |
| **Move file** | `move <src> <dst>` | `Move-Item` / `mv` | Practice only in sandbox |
| **Rename file** | `ren <old> <new>` | `Rename-Item` / `ren` | Practice only in sandbox |
| **Display file contents** | `type <file>` | `Get-Content` / `cat` / `type` | Read-only |
| **Locate executable** | `where <tool>` | `where.exe <tool>` / `Get-Command` | Read-only *(in PS, plain `where` aliases `Where-Object`)* |
| **System summary** | `systeminfo` | `systeminfo` | Read-only (redact private IDs before sharing) |
| **Network interface summary** | `ipconfig` | `ipconfig` | Read-only (redact IP/MAC before publishing) |

---

## 3. Useful PowerShell Tips

- Use `Tab` to auto-complete filenames and commands (prevents typos).
- Use `Up Arrow` / `Down Arrow` to browse previous commands.
- Use `Get-Help <cmdlet>` to read built-in documentation.
- In PowerShell, use `where.exe git` (not `where git`) because `where` is an alias for `Where-Object`.
- Avoid destructive commands (`del`, `rmdir /s`, `Remove-Item -Recurse -Force`) outside throwaway practice folders, and **never** run unfamiliar commands copied blindly from the internet.

---

## 4. Safety Rules Followed During Day 4

- No administrator elevation used.
- No system folders (`C:\Windows`, `Program Files`) modified.
- No security settings, firewall rules, or registry values altered.
- All file-creation, copy, rename, and move operations performed exclusively inside `Day-04\practical_exercises\lab_sandbox\`.
- Personal IP addresses, MAC addresses, usernames, and volume serial numbers redacted from public documentation.

---

## Screenshot Evidence Checkpoints

Captured & verified in `Evidences/`:
1. `Day-04-Command-Line-Navigation.png` — PowerShell navigation (`pwd`, `ls`, `where.exe git`, `where.exe python`).
2. `Day-04-Directory-Structure.png` — `tree /F /A` inside `Day-04\practical_exercises\lab_sandbox`.
3. `Day-04-File-Operations.png` — Safe `copy`, `ren`, `move`, `type`, and `dir -Recurse` inside the practice sandbox.
