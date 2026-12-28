# Week 1 Consolidated Baseline Report – Cisco Ideathon 2026

| Field | Details |
| :--- | :--- |
| **Organizer** | Cisco |
| **Challenge** | BIT Open Hiring Challenge – Ideathon 2026 (ID: `48`) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Scope** | Week 1 (Days 1–5) — Computing Fundamentals, Lab Safety, OS/Hardware & CLI |
| **Student GitHub** | [`jonekavish-dot`](https://github.com/jonekavish-dot) |
| **Repository** | [`OPEN-HIRING_CISCO-IDEATHON`](https://github.com/jonekavish-dot/OPEN-HIRING_CISCO-IDEATHON) (`main`) |
| **Report Date** | 2026-12-29 *(system snapshot observed `2026-12-28`)* |
| **Overall Readiness** | **Week 1 Ready for Submission** (`15 / 15` Evidence Items Captured; `17` PNGs · Day 1 C & D pending self-review) |

---

## 1. Executive Summary

This report consolidates Week 1 of the Cisco Ideathon 2026 challenge (Domain 3 – Emerging Technologies). The mandatory weekly task — **creating a project log and recording baseline results** — has been structured across Days 1–5 using real system verification from the existing HP Victus Windows 11 laptop and real execution of safe command-line exercises.

Per strict academic integrity rules:
- **Day 1 assessment transparency:** Sections A & B (`20/20`) were recorded **after a guided walkthrough** (not an independent pre-learning baseline). Sections C & D contain clearly labeled model reference notes and remain pending independent self-review (`P1` self-confidence ratings not yet filled). No total score out of `50` is fabricated.
- **No hardware specifications were guessed** (all specs verified read-only via PowerShell/`nvidia-smi` on `2026-12-28`).
- **No fake or placeholder screenshots were created** (all `17` real PNG files covering `15 / 15` checklist items are uploaded and indexed in [Evidences/README.md](Evidences/README.md)).

---

## 2. Day-Wise Completion Status

| Day | Focus Area | Docs Status | Practical / Verification | Evidence Status |
| :---: | :--- | :---: | :--- | :---: |
| **Day 1** | Computing & Digital Safety Baseline | Complete | Sections A+B `20/20` (post-walkthrough); C+D model reference | `2 / 2` Captured (`4` PNGs) |
| **Day 2** | Approved Tools & Lab Safety | Complete | Windows 11, Defender, Firewall, Updates & tools verified | `3 / 3` Captured |
| **Day 3** | Hardware, OS & File Basics | Complete | CPU, RAM, NVMe, GPUs, OS, processes, services & NTFS verified | `3 / 3` Captured |
| **Day 4** | Command Line & File Navigation | Complete | `12 / 12` safe CLI exercises executed inside sandbox | `3 / 3` Captured |
| **Day 5** | Project Log & Baseline Results | Complete | Project log, reports, README, Git audit & push | `4 / 4` Captured |

---

## 3. Baseline Assessment Score (Day 1)

| Section | Max Marks | Actual Score | Percentage | Status |
| :--- | :---: | :---: | :---: | :--- |
| Section A – Computing Fundamentals (Objective) | 10 | `10` | `100%` | Completed (Post-Walkthrough) |
| Section B – Digital Safety (Objective) | 10 | `10` | `100%` | Completed (Post-Walkthrough) |
| Section C – Scenario-Based Questions | 20 | Pending Self-Review | — | Model Reference Added |
| Section D – Practical Awareness Exercises | 10 | Pending Self-Review | — | Model Reference Added (`P1` self-rating pending) |
| **Objective Subtotal (A + B)** | **20** | **`20`** | **`100%`** | **Post-Walkthrough Check (Not Cold Baseline)** |
| **Full Assessment (A–D)** | **50** | **Pending Self-Review** | — | **No total `/50` score fabricated** |

---

## 4. Verified System & Environment Baseline (Days 2–3 · Observed `2026-12-28`)

- **Machine:** Victus by HP Gaming Laptop `15-fb3xxx` (Motherboard: `HP 8DD0`, BIOS: `AMI F.15, 27-04-2026`)
- **OS:** Microsoft Windows 11 Home Single Language, 64-bit, Version `10.0.26300` (Build `26300`)
- **CPU:** `AMD Ryzen 7 7445HS w/ Radeon 740M Graphics` (`6` cores / `12` logical processors, `3201 MHz`)
- **RAM:** `16 GB` DDR5-`5600` (`Micron Technology`, `~15.23 GiB` OS-usable)
- **Storage:** `SK hynix BC901` `512 GB` NVMe SSD (`Healthy`) — Partitions `C:`, `D:`, `E:` (`NTFS`, all `Healthy`)
- **GPUs:** `NVIDIA GeForce RTX 4050 Laptop GPU` (`6141 MiB` VRAM via `nvidia-smi`, Driver `610.91`) + `AMD Radeon 740M Graphics` (`512 MiB` dedicated, Driver `32.0.32031.5009`)
- **Display & Network:** `1920 × 1080` FHD panel · Realtek `8852BE-VT` Wi-Fi 6 + Realtek GbE Ethernet
- **Security Posture:** Microsoft Defender Antivirus `Enabled`, Real-Time Protection `Enabled`, Behavior Monitor `Enabled`, Signatures `1.469.7.0` (`2026-12-28`), Quick Scan age `1` day, Firewall enabled on Domain/Private/Public, UAC enabled (`EnableLUA = 1`), built-in `Administrator` & `Guest` disabled
- **Installed Tools:** PowerShell `5.1.26100.10248`, CMD, Git `2.53.0.windows.1`, VS Code `1.149.0`, Python `3.14.3`, Node.js `v24.14.1`, GCC `15.2.0`, `winget v1.30.320`, Chrome `159`, Edge `159` *(Java & WSL not installed — not needed for Week 1)*

---

## 5. Practical Exercises Verified (Day 4)

All 12 safe CLI exercises were executed inside `Day-04/practical_exercises/lab_sandbox/`:
- Navigation & listing: `pwd`, `cd`, `ls`/`dir`, `tree /F /A`
- File manipulation: created `notes\welcome.txt` (`154` bytes), copied to `docs\welcome_copy.txt`, renamed to `cli_notes.txt`, moved to `archive\cli_notes.txt`, verified with `type`
- Diagnostics & discovery: `where.exe` (`git`, `python`, `powershell`), filtered `systeminfo`, redacted `ipconfig` adapter list
- See [Day-04/practical_exercises/README.md](Day-04/practical_exercises/README.md) and [Day-04/baseline_report.md](Day-04/baseline_report.md).

---

## 6. Screenshot Evidence Checklist (`15 / 15` Items Captured · `17` PNGs Uploaded)

| Day | Required Filename | Upload Path | Status |
| :---: | :--- | :--- | :---: |
| 1 | `Day-01-Computing-Baseline-Part1.png` | `Evidences/Day-01-Computing-Baseline-Part1.png` | Captured & Verified |
| 1 | `Day-01-Computing-Baseline-Part2.png` | `Evidences/Day-01-Computing-Baseline-Part2.png` | Captured & Verified |
| 1 | `Day-01-Computing-Baseline-Part3.png` | `Evidences/Day-01-Computing-Baseline-Part3.png` | Captured & Verified |
| 1 | `Day-01-Digital-Safety-Assessment.png` | `Evidences/Day-01-Digital-Safety-Assessment.png` | Captured & Verified |
| 2 | `Day-02-System-Information.png` | `Evidences/Day-02-System-Information.png` | Captured & Verified |
| 2 | `Day-02-Windows-Security.png` | `Evidences/Day-02-Windows-Security.png` | Captured & Verified |
| 2 | `Day-02-Lab-Safety-Notes.png` | `Evidences/Day-02-Lab-Safety-Notes.png` | Captured & Verified |
| 3 | `Day-03-Hardware-Information.png` | `Evidences/Day-03-Hardware-Information.png` | Captured & Verified |
| 3 | `Day-03-Operating-System.png` | `Evidences/Day-03-Operating-System.png` | Captured & Verified |
| 3 | `Day-03-File-Management.png` | `Evidences/Day-03-File-Management.png` | Captured & Verified |
| 4 | `Day-04-Command-Line-Navigation.png` | `Evidences/Day-04-Command-Line-Navigation.png` | Captured & Verified |
| 4 | `Day-04-Directory-Structure.png` | `Evidences/Day-04-Directory-Structure.png` | Captured & Verified |
| 4 | `Day-04-File-Operations.png` | `Evidences/Day-04-File-Operations.png` | Captured & Verified |
| 5 | `Day-05-Project-Log.png` | `Evidences/Day-05-Project-Log.png` | Captured & Verified |
| 5 | `Day-05-Git-Commit-Push.png` | `Evidences/Day-05-Git-Commit-Push.png` | Captured & Verified |
| 5 | `Day-05-GitHub-Repository.png` | `Evidences/Day-05-GitHub-Repository.png` | Captured & Verified |
| 5 | `Day-05-Week-01-Baseline-Report.png` | `Evidences/Day-05-Week-01-Baseline-Report.png` | Captured & Verified |

---

## 7. Security & Privacy Audit

- `.gitignore` blocks OS clutter, temporary files, `.env`, keys, and credential files.
- No passwords, tokens, API keys, Windows product keys, MAC addresses, live IP addresses, or private emails are committed in repository documentation.
- All hardware/software/CLI records correspond to actual verified outputs from this machine.

---

## 8. Final Readiness Assessment

- **Repository Structure & Documentation:** **Ready**
- **Verified Environment & CLI Practicals:** **Ready**
- **Supporting Screenshot Proofs (`Evidences/`):** **Complete (`15 / 15` items captured · `17` PNGs uploaded)**
- **Pending Optional Self-Review:** Add personal `1–5` confidence self-ratings for `Day-01` `P1` and re-attempt Sections A–D independently without notes before Week 2.

Week 1 is **submission-ready** with factual records, real practical outputs, and verified screenshot evidence.
