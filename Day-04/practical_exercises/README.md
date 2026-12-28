# Day 4 – Practical Exercises Log (CLI Navigation & File Operations)

All exercises below were executed safely inside:
`D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\Day-04\practical_exercises\`

No administrator privileges or destructive commands were used.

## Resulting Sandbox Structure

```text
lab_sandbox/
├── archive/
│   └── cli_notes.txt
├── docs/
└── notes/
    └── welcome.txt
```

## Exercises Summary

| # | Objective | Command(s) Used | Expected Output | Actual Result | Screenshot |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Verify current working directory | `(Get-Location).Path` / `pwd` | Practice folder absolute path | `D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\Day-04\practical_exercises` | `Day-04-Command-Line-Navigation.png` |
| 2 | Create nested practice folders | `mkdir lab_sandbox\docs`, `notes`, `archive` | Three subdirectories created | Created successfully (`docs`, `notes`, `archive`) | `Day-04-Directory-Structure.png` |
| 3 | Create sample text file | `Set-Content notes\welcome.txt ...` | 3-line practice text file | Created (`154` bytes) and read back cleanly | `Day-04-File-Operations.png` |
| 4 | Copy file to another folder | `Copy-Item notes\welcome.txt docs\welcome_copy.txt` | Duplicate created in `docs\` | `True` (file exists) | `Day-04-File-Operations.png` |
| 5 | Rename copied file | `Rename-Item docs\welcome_copy.txt cli_notes.txt` | Renamed to `cli_notes.txt` | `True` (file exists) | `Day-04-File-Operations.png` |
| 6 | Move file to `archive\` | `Move-Item docs\cli_notes.txt archive\cli_notes.txt` | File moved out of `docs\` into `archive\` | `True` (`docs\` now empty, file in `archive\`) | `Day-04-File-Operations.png` |
| 7 | List all items recursively | `cd lab_sandbox; Get-ChildItem -Recurse` | Folders & both 154-byte files listed | Listed `archive`, `docs`, `notes`, `archive\cli_notes.txt`, `notes\welcome.txt` | `Day-04-Command-Line-Navigation.png` |
| 8 | Render directory tree | `tree /F /A` | ASCII tree of `lab_sandbox` | Matches expected tree structure | `Day-04-Directory-Structure.png` |
| 9 | Read file contents via CLI | `type archive\cli_notes.txt` | Prints 3-line message | Exact 3 lines printed | `Day-04-File-Operations.png` |
| 10 | Locate installed executables | `where.exe git`, `python`, `powershell` | Full paths to executables | All resolved cleanly | `Day-04-Command-Line-Navigation.png` |
| 11 | Inspect OS/hardware summary | `systeminfo` (filtered subset) | Windows 11 Build `26300`, HP Victus, `x64-based PC` | Matched Day 2/3 specs (`AMI F.15`, `15,599 MB` RAM) | *(Optional supporting)* |
| 12 | Inspect network adapter list | `ipconfig` (adapter headers only) | Active Wi-Fi, Ethernet, VMware & VPN adapters listed | Ran cleanly (`68` lines; IPs redacted for privacy) | *(Optional supporting)* |

## How to Reproduce for Your Screenshots

Open PowerShell in `D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\Day-04\practical_exercises\lab_sandbox` and run:

- **For `Day-04-Command-Line-Navigation.png`:**
  ```powershell
  pwd
  ls
  where.exe git
  where.exe python
  ```
- **For `Day-04-Directory-Structure.png`:**
  ```powershell
  tree /F /A
  ```
- **For `Day-04-File-Operations.png`:**
  ```powershell
  type .\notes\welcome.txt
  type .\archive\cli_notes.txt
  dir -Recurse
  ```
  *(Avoid displaying `ipconfig` full output with live IP addresses in screenshots uploaded to a public repository.)*
