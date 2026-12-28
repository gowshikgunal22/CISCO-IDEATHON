# Day 1 – Digital Safety & Cybersecurity Fundamentals Reference Notes

| Field | Details |
| :--- | :--- |
| **Challenge** | BIT Open Hiring Challenge – Cisco Ideathon 2026 (ID: 48) |
| **Domain** | Domain 3 – Emerging Technologies |
| **Week / Day** | Week 1 – Day 1 |
| **Purpose** | Study reference to review **after** attempting the baseline assessment |

---

## 1. Cybersecurity Fundamentals (CIA Triad)

- **Confidentiality:** Ensuring information is accessible only to authorized users (e.g., encryption, access controls, MFA).
- **Integrity:** Ensuring data remains accurate and unaltered by unauthorized parties (e.g., cryptographic hashes, digital signatures, Git commit verification).
- **Availability:** Ensuring systems and data remain reliably accessible when needed (e.g., backups, updates, DDoS protection).

## 2. Password Security & Authentication

- Use **long, unique passphrases** (12–16+ characters) for every service — never reuse passwords across accounts.
- Use a reputable **password manager** instead of plain text files or sticky notes.
- Enable **Multi-Factor Authentication (MFA/2FA)** combining at least two distinct factors:
  - Something you **know** (password/PIN)
  - Something you **have** (authenticator app, hardware security key)
  - Something you **are** (biometric verification)
- Never share OTPs, recovery codes, or personal access tokens with anyone.

## 3. Phishing & Social Engineering

**Social engineering** targets human psychology (urgency, fear, authority, curiosity) rather than software flaws.

Common phishing red flags:
- Mismatched or lookalike sender domains (e.g., `cisco-ideathon-verify.net` vs. official domain).
- Urgent threats ("account suspended in 30 minutes").
- Unexpected requests for passwords, OTPs, payments, or enabling macros.
- Suspicious shortened or altered links (hover to inspect before clicking).
- Unsolicited ZIP/executable attachments.

**Safe response:** Do not click links or open attachments. Verify independently through the official website or trusted contact channel, and report the message.

## 4. Malware & Safe Browsing

Common malware categories:
- **Virus / Worm:** Malicious code that attaches to files or self-propagates across networks.
- **Trojan:** Malware disguised as legitimate software (common in "cracked" downloads).
- **Ransomware:** Encrypts user data and demands payment for decryption.
- **Spyware / Keylogger:** Secretly monitors user activity or steals credentials.
- **Adware:** Injects unwanted/malicious advertisements.

Safe browsing & download habits:
- Check for **HTTPS** and verify exact domain spelling.
- Keep the OS, browsers, and security tools **updated**.
- Download software only from **official vendor sources** or trusted package managers.
- Verify file checksums (SHA-256) when provided.
- Never disable antivirus/firewall protection to install an unknown program.

## 5. Privacy & Responsible Technology Usage

- Follow the **principle of least privilege** — use standard permissions day-to-day and grant apps only necessary access.
- Keep **public Wi-Fi** classified as a *Public* network in Windows so file sharing is disabled; avoid sensitive logins without a trusted VPN.
- Practice **repository hygiene:** Never commit passwords, API keys, tokens, `.env` files, or private emails/screenshots to GitHub.
- Note that deleting a secret in a *later* commit leaves it visible in Git history — compromised secrets must be revoked/rotated immediately and removed from history before publishing.
- Always follow ethical, authorized use policies: only inspect or test systems you own or have explicit permission to assess.
