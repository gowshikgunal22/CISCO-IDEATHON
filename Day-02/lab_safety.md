# Day 2 – Lab Safety, Download Verification & Responsible Setup

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 2 |
| **Device** | Victus by HP Gaming Laptop 15-fb3xxx (Windows 11) |
| **Status** | Reviewed & Documented |

---

## 1. Safe Software Installation Rules

1. **Use official sources only:** Download directly from verified vendor domains (e.g., `git-scm.com`, `code.visualstudio.com`, `python.org`) or Windows Package Manager (`winget`).
2. **Avoid pirated or "cracked" installers:** They frequently bundle trojans, spyware, or ransomware.
3. **Never disable security tools:** Do not turn off Microsoft Defender, Real-Time Protection, SmartScreen, or Windows Firewall to install or run software.
4. **Read installer prompts carefully:** Decline bundled optional adware/toolbars and inspect requested permissions.
5. **Follow least privilege:** Run day-to-day commands and editors as a standard user; elevate to Administrator only when strictly necessary for a verified task.

## 2. Download Verification Checklist

Before opening any installer or archive downloaded from the web:

- **Check the URL:** Confirm `https://` and exact domain spelling (watch for lookalike domains).
- **Check the file extension:** Ensure expected type (`.exe`, `.msi`, `.zip`) and watch for double extensions like `notes.pdf.exe`.
- **Scan with Microsoft Defender:** Right-click the file → *Scan with Microsoft Defender*.
- **Verify cryptographic hash (SHA-256)** when the vendor publishes checksums:
  ```powershell
  Get-FileHash -Path ".\installer.exe" -Algorithm SHA256
  ```
  Compare the output hash character-for-character against the vendor's published SHA-256 value.
- **Check digital signature** (optional): Right-click → *Properties* → *Digital Signatures* to verify the publisher.

## 3. Data Backup Strategy (3-2-1 Rule)

- **3 copies** of important data (working copy + two backups).
- **2 different media/locations** (e.g., internal NVMe SSD + external drive or cloud storage).
- **1 off-site copy** (e.g., GitHub for code/notes, encrypted cloud drive for personal documents).

### Week 1 Practical Backup Plan
- **Primary local copy:** `D:\OPEN HIRING\OPEN-HIRING_CISCO-IDEATHON\`
- **Off-site versioned copy:** GitHub remote repository `https://github.com/jonekavish-dot/OPEN-HIRING_CISCO-IDEATHON.git`
- **Additional safety:** Avoid storing secrets or passwords in any Git repository; maintain separate recovery codes safely offline or in a password manager.

## 4. Physical Laptop & Electrical Safety

- **Power & Surge Protection:** Use the original HP power adapter rated for the Victus laptop and plug into a properly grounded outlet or surge protector.
- **Cable Safety:** Do not yank cables or route power cords across walkways where they can be tripped over.
- **Ventilation & Cooling:** Keep bottom/rear intake and exhaust vents unobstructed on a hard, flat surface — avoid blocking fans on soft beds/pillows.
- **Spill & Liquid Safety:** Keep water bottles, coffee, and other liquids away from the keyboard and vents.
- **Battery Care:** Avoid exposing the laptop to extreme heat, direct sunlight, or swollen/damaged batteries; disconnect power immediately if overheating, burning smell, or sparking occurs.
- **Static & Hardware Handling:** Power down completely and unplug before cleaning exteriors or connecting/disconnecting sensitive internal hardware (do not open the chassis while energized).
- **Ergonomics:** Take short eye/posture breaks every 45–60 minutes; position the screen at a comfortable height and angle.

## 5. Safe Digital Laboratory Practices

- **Lock when stepping away:** Press `Win + L` every time you leave the laptop unattended, even briefly.
- **Screen & privacy awareness:** Close or minimize sensitive tabs (email, banking, tokens) before screen sharing or taking screenshots.
- **Unknown USB devices:** Never plug found or untrusted USB drives into your laptop.
- **Public Wi-Fi caution:** Keep network profile set to *Public*; avoid sensitive logins without a trusted VPN.
- **Authorized experimentation only:** Practice CLI, networking, and security exercises strictly on your own device and dedicated practice folders (`Day-04/practical_exercises/`).
- **Respect software licensing & ethics:** Never bypass access controls, authentication, or security boundaries.

## 6. Quick Pre-Lab Checklist

- [ ] Laptop placed on a flat, ventilated surface with safe power connection
- [ ] Liquids kept away from workspace
- [ ] Windows Defender & Firewall enabled and up to date
- [ ] Practicing inside dedicated project folder (not system directories like `C:\Windows\System32`)
- [ ] Sensitive credentials/tokens excluded from notes and screenshots

---

## Screenshot Evidence Checkpoint

- `Evidences/Day-02-Lab-Safety-Notes.png` — Captured & verified screenshot of this reviewed lab safety document.
