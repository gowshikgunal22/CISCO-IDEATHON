# Day 3 – File Management Fundamentals

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 3 |
| **Practice Location** | `D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\` |

---

## 1. Files, Directories, and Extensions

- **File:** A named unit of stored data (document, script, image, executable).
- **Directory (Folder):** A container organizing files into a structured tree hierarchy.
- **File Extension:** The suffix after the final dot telling Windows the format and default application.

Common extensions used in this challenge:

| Extension | Type / Purpose |
| :---: | :--- |
| `.md` | Markdown documentation file |
| `.txt` | Plain text file |
| `.png` | Image file (lossless PNG, used for screenshot evidence) |
| `.ps1` | PowerShell script |
| `.bat` / `.cmd` | Windows Command Prompt batch script |
| `.gitignore` | Special dotfile instructing Git which files not to track |

*Tip:* Enable **File Explorer → View → Show → File name extensions** so double extensions (like `report.pdf.exe`) are always visible!

## 2. Absolute vs. Relative Paths

- **Absolute Path:** Starts from the drive root and uniquely locates a file regardless of your current directory.
  - Example: `D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\Day-03\file_management.md`
- **Relative Path:** Expressed relative to the current working directory.
  - `.` = current directory (e.g., `.\file_management.md`)
  - `..` = parent directory (e.g., `..\Evidences\Day-03-File-Management.png`)

*Tip:* Paths containing spaces (like `D:\OPEN HIRING\...`) must be wrapped in quotes (`"..."`) in Command Prompt and PowerShell.

## 3. File Properties

Right-click any file → **Properties** (or inspect with `Get-Item` in PowerShell) to check:
- File name, type, extension, and location.
- Size on disk vs. logical size.
- Created, Modified, and Accessed timestamps.
- Attributes (Read-only, Hidden, Archive).
- **Security tab:** NTFS permissions for users and groups.

## 4. Core File Operations (GUI & CLI Equivalents)

| Operation | File Explorer (GUI) | Command Prompt (`cmd`) | PowerShell |
| :--- | :--- | :--- | :--- |
| **Copy** | `Ctrl + C` then `Ctrl + V` | `copy src dst` | `Copy-Item src dst` (`cp`) |
| **Move** | `Ctrl + X` then `Ctrl + V` | `move src dst` | `Move-Item src dst` (`mv`) |
| **Rename** | `F2` | `ren old new` | `Rename-Item old new` (`ren`) |
| **Delete** | `Delete` (Recycle Bin) | `del file` *(permanent!)* | `Remove-Item file` *(permanent!)* |

> **Caution:** Command-line deletes bypass the Recycle Bin. Only run file-modification exercises inside a dedicated practice folder (`Day-04/practical_exercises/`).

## 5. File Permissions (NTFS Basics)

Standard Windows permission levels:
- **Read:** View file contents and list directory contents.
- **Write:** Create new files or modify existing contents.
- **Read & Execute:** Read files and run executable programs.
- **Modify:** Read, write, execute, and delete files.
- **Full Control:** All permissions plus ability to change ownership/permissions.

You can inspect permissions safely (read-only) with:
```powershell
icacls "D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\README.md"
```

## 6. Organization & Backup Best Practices

1. **Use clear, consistent names:** Avoid spaces or ambiguous names like `final_v2_new(1).txt`. Use `Day-01/`, `Day-02/`, `snake_case`, or `kebab-case`.
2. **Separate workspace from OS drive:** Storing active project repositories on `D:\` (separate partition from `C:\Windows`) keeps project data cleanly organized.
3. **Track changes with Git:** Commit milestones with clear messages so you can revert mistakes safely.
4. **Maintain off-site backups:** Push verified commits to GitHub (excluding secrets/credentials).
5. **Audit evidence before uploading:** Crop sensitive tabs/emails before saving screenshots to `Evidences/`.

---

## Screenshot Evidence Checkpoint

- `Evidences/Day-03-File-Management.png` — Captured & verified screenshot of **File Explorer** showing the organized project folder with extensions visible and file *Properties*.
