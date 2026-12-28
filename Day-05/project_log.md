# Day 5 – Week 1 Project Log (Mandatory Weekly Task)

| Field | Details |
| :--- | :--- |
| **Organizer** | Cisco |
| **Challenge** | BIT Open Hiring Challenge – Ideathon 2026 |
| **Challenge ID** | `48` |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week** | Week 1 (Days 1–5) |
| **Student GitHub** | `jonekavish-dot` |
| **Repository URL** | `https://github.com/jonekavish-dot/OPEN-HIRING_CISCO-IDEATHON.git` |
| **Branch** | `main` |
| **Device / OS** | Victus by HP Gaming Laptop `15-fb3xxx` / Windows 11 Home Single Language (Build `26300`) |
| **Log Updated** | 2026-12-28 |

---

## 1. Mandatory Week 1 Objective

- **Mandatory Weekly Task:** Create a project log and record baseline results.
- **Expected Deliverable:** Learning report with supporting proofs (real screenshots uploaded to `Evidences/`).

---

## 2. Week 1 Objectives

1. Complete a transparent computing fundamentals and digital safety assessment (distinguishing post-walkthrough answers from independent baseline scoring).
2. Verify the existing Windows 11 laptop environment, security posture, and approved tools without unnecessary installations.
3. Document real hardware, operating system, and file-management basics directly from the HP Victus machine.
4. Practice safe, non-destructive Windows command-line navigation and file operations inside an isolated sandbox folder.
5. Consolidate all activities, factual findings, pending evidence, and next learning goals into a professional GitHub portfolio.

---

## 3. Day-Wise Activity Log

| Day | Date | Planned Activity | Status | Outputs Created | Evidence Status |
| :---: | :---: | :--- | :---: | :--- | :---: |
| **Day 1** | 2026-12-28 | Computing & digital safety baseline assessment | Completed (Guided Walkthrough: A+B `20/20`; C+D Reference Notes) | `Day-01/baseline_assessment.md`, `computing_fundamentals.md`, `digital_safety.md` | Captured (2/2 items; 4 PNGs) |
| **Day 2** | 2026-12-28 | Approved tools & lab safety review | Completed (Verified) | `Day-02/environment_setup.md`, `lab_safety.md` | Captured (3/3) |
| **Day 3** | 2026-12-28 | Computer hardware, OS & file basics | Completed (Verified) | `Day-03/hardware_basics.md`, `operating_system.md`, `file_management.md` | Captured (3/3) |
| **Day 4** | 2026-12-28 | Command line & file navigation practice | Completed (12/12 Safe Exercises Run) | `Day-04/command_line_basics.md`, `practical_exercises/`, `baseline_report.md` | Captured (3/3) |
| **Day 5** | 2026-12-28 | Project log, baseline results & final report | Completed (All Evidence Captured) | `Day-05/project_log.md`, `baseline_report.md`, `Week-01-Baseline-Report.md`, `README.md` | Captured (4/4) |

---

## 4. Topics Learned

- **Computing Fundamentals:** Input-Process-Storage-Output cycle, hardware vs. software, OS responsibilities, files/extensions/paths, DNS/IP/router/HTTPS basics.
- **Digital Safety:** CIA Triad, passphrases & MFA, phishing red flags, malware types, least privilege, public Wi-Fi hygiene, Git secret hygiene.
- **Environment & Security Verification:** Windows Defender & Real-Time Protection status, Firewall profiles, UAC (`EnableLUA = 1`), PowerShell execution policy, Windows Updates, `winget`, safe download hashing (`Get-FileHash`), 3-2-1 backups, laptop physical/electrical safety.
- **Hardware & OS Internals:** Ryzen 7 7445HS (6C/12T), 16 GB DDR5-5600, 512 GB NVMe SSD (NTFS partitions), dual GPU (Radeon 740M + RTX 4050 6141 MiB VRAM), processes/services snapshot, memory compression, drivers, NTFS ACLs.
- **Command Line:** `cmd.exe` vs. PowerShell, `pwd`/`cd`, `dir`/`ls`, `mkdir`, `tree`, `copy`/`cp`, `ren`, `move`/`mv`, `type`/`cat`, `where.exe`, `systeminfo`, `ipconfig`, quoting paths with spaces, privacy redaction before publishing.

---

## 5. Practical Work Completed

1. **Workspace & Git Inspection:** Verified `OPEN-HIRING_CISCO-IDEATHON` exists (empty) while `OPEN-HIRING_CISCO` was not found; cloned and initialized on branch `main`.
2. **Read-Only System Audit (Day 2 & 3):** Verified OS build (`26300`), Defender signatures (`1.469.7.0`), firewall profiles (all `Enabled`), recent HotFixes, installed dev tools (`Git 2.53.0`, `VS Code 1.149.0`, `Python 3.14.3`, `Node v24.14.1`, `GCC 15.2.0`, `winget v1.30.320`), CPU/RAM/SSD/GPU specs, processes (`403`), and services (`168` running / `154` stopped).
3. **CLI Sandbox Lab (Day 4):** Created `Day-04/practical_exercises/lab_sandbox/` and executed all 12 safe navigation, file-manipulation, executable-lookup, and system/network summary exercises.
4. **Documentation & Privacy Hygiene (Day 5):** Redacted usernames, IPs, MACs, volume serials, and device IDs; added `.gitignore` to block credentials/OS clutter.

---

## 6. Baseline Assessment Results

- **Assessment File:** [Day-01/baseline_assessment.md](../Day-01/baseline_assessment.md)
- **Objective Subtotal (Sections A + B):** **`20 / 20` (`100%`)** — **post-walkthrough check** (not an independent pre-learning baseline)
- **Sections C & D (Scenarios & Practical Checklists):** Model reference notes provided; **pending independent self-review** (including honest `1–5` self-confidence ratings for `P1`)
- **Full Assessment Total (`/50`):** **Pending Self-Review** — no total score out of `50` is fabricated

---

## 7. Strengths & Knowledge Gaps (Baseline Verified)

### Observed Strengths (Environment & Practical Execution)
- Modern, properly secured Windows 11 development machine with Defender, Firewall, and UAC active.
- Core engineering toolchain already installed and operational (no unnecessary installs).
- Clean, safe execution of all 12 Week 1 CLI navigation and file-operation exercises.
- Disciplined Git privacy hygiene (`.gitignore`, redacted outputs).

### Identified Gaps / Items to Follow Up
- **Day 1 Independent Baseline Review:** Sections A & B (`20/20`) were recorded after a guided walkthrough; Sections C & D contain model reference notes pending independent self-review (`P1` self-confidence ratings not yet filled).
- **Screenshot Proofs:** All `15 / 15` checklist items captured (`17` PNG files uploaded to `Evidences/`).
- **System Hygiene Note:** Remote-access app (`TeamViewer`) was observed running in the Day 3 process snapshot — recommend keeping it closed/disabled when not actively used.
- **Python Path Awareness:** Two `python.exe` entries appeared (`WindowsApps` alias and `AppData\Local\Python\bin\python.exe`); review before Week 2 Python scripting.
- **Account Authentication Check:** Ensure primary Windows login uses a strong password/PIN (Windows Hello).

---

## 8. Challenges Encountered & Resolutions

| Challenge | Resolution |
| :--- | :--- |
| Two repo names appeared in the prompt (`OPEN-HIRING_CISCO` vs. `OPEN-HIRING_CISCO-IDEATHON`) | Checked both via `git ls-remote`; `OPEN-HIRING_CISCO` did not exist while `OPEN-HIRING_CISCO-IDEATHON` existed (empty) and was used. |
| WMI `AdapterRAM` reports 32-bit capped VRAM (~4 GB) for RTX 4050 | Verified true dedicated VRAM (`6141 MiB`) using `nvidia-smi`. |
| In PowerShell, `where` aliases `Where-Object` instead of locating binaries | Documented and used `where.exe` in Day 4 exercises. |
| Privacy risk in raw `systeminfo`, `ipconfig`, `tree`, and `Get-LocalUser` output | Filtered/redacted IPs, MACs, usernames, and serial numbers before committing Markdown docs. |

---

## 9. Evidence Collected

Current status: **`15 / 15` checklist items captured (`17` PNG files committed in `Evidences/`).**

See [Evidences/README.md](../Evidences/README.md) for the complete evidence checklist and privacy check rules.

---

## 10. Next Learning Goals (Preparing for Week 2)

1. Add honest `1–5` confidence self-ratings for `Day-01` `P1` and re-attempt Sections A–D independently without notes before Week 2.
2. Verify primary account password/MFA settings (GitHub, email, Windows sign-in).
3. Keep `TeamViewer` closed/disabled when not actively needed.
4. Review Python `PATH` configuration (`WindowsApps` alias vs. `AppData\Local\Python\bin\python.exe`) before Week 2 scripting.
