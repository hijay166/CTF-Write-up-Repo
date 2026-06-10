# CTF-Write-up-Repo
CTF Write-up Repo 

# 📝 CTF Write-ups — Tobi Bolaji (@hijay166)

> A curated collection of Capture The Flag challenge write-ups from TryHackMe and HackTheBox. Each write-up documents the full methodology: enumeration → exploitation → privilege escalation → flags.

---

## 🗂️ Structure

```
ctf-writeups/
├── tryhackme/
│   ├── blue/
│   ├── mr-robot/
│   └── kenobi/
├── hackthebox/
│   ├── lame/
│   └── legacy/
├── methodology/
│   └── pentest-checklist.md
└── README.md
```

---

## ✅ Completed Challenges

### TryHackMe

| Room | Difficulty | Category | Key Techniques |
|------|-----------|----------|----------------|
| [Blue](./tryhackme/blue/writeup.md) | Easy | Windows / Exploit | EternalBlue, MS17-010, Metasploit |
| [Mr Robot](./tryhackme/mr-robot/writeup.md) | Medium | Web / Linux | WordPress enum, LFI, SUID escalation |
| [Kenobi](./tryhackme/kenobi/writeup.md) | Easy | Linux | SMB enum, ProFTPD exploit, path manipulation |

### HackTheBox

| Machine | Difficulty | OS | Key Techniques |
|---------|-----------|-----|----------------|
| [Lame](./hackthebox/lame/writeup.md) | Easy | Linux | Samba CVE-2007-2447, usermap_script |
| [Legacy](./hackthebox/legacy/writeup.md) | Easy | Windows | MS08-067, SMB exploit |

---

## 🧠 Methodology

Every challenge follows the standard pentest methodology:

1. **Reconnaissance** — Nmap, service enumeration
2. **Enumeration** — Deeper service-specific digging
3. **Exploitation** — CVE lookup, manual or Metasploit
4. **Post-Exploitation** — Privilege escalation, persistence
5. **Flags** — User + Root

See the full checklist: [pentest-checklist.md](./methodology/pentest-checklist.md)

---

## 🛠️ Tools Used

- Nmap · Gobuster · Enum4linux · Nikto
- Metasploit Framework · SearchSploit
- Burp Suite · Hydra
- LinPEAS · WinPEAS · GTFOBins

---

## 🎓 Certifications

- ✅ CompTIA Security+
- ✅ CompTIA Network+
- 🔄 MSc Cybersecurity, Threat intelligence and Forensics 
---

## 📌 Connect

- GitHub: [github.com/hijay166](https://github.com/hijay166)
- LinkedIn: [linkedin.com/in/tobi-bolaji-0861b218b](https://linkedin.com/in/tobi-bolaji-0861b218b/)
