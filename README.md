# 💥 invoke-bsod

<div align="center">

### 🪟 Windows Crash Testing & Research

**A PowerShell-based project for experimenting with Windows crash behavior**

[![PowerShell](https://img.shields.io/badge/PowerShell-5%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white)](https://www.gnu.org/licenses/gpl-3.0.html)

## ⚠️ USE WITH CAUTION

**This project can intentionally crash Windows and may cause data loss or disruption.**

Only use it on a computer you own or have explicit permission to test or to skip work.

</div>

---

## 🚀 How to run it

**`crash.ps1` is all you need.**

1. Click on `crash.ps1` in this repository.
2. Copy the whole thing.
3. Paste it into PowerShell.
4. Press Enter.

**Don't fuck up.** Save your work first, use a machine you own (or a VM), and
never paste it into someone else's machine.

That's the entire project — there is nothing else to install, configure or read.

---

## 📖 About

**invoke-bsod** is a PowerShell-based Windows crash-testing project created for
experimenting with Windows system behavior.

It raises a hard error through `ntdll.dll` so Windows hits a bugcheck — useful
for **controlled testing and research** on systems you own.

For the `.vbs` and `.sh` files, go to https://github.com/anshlabs716/deadly-scripts

---

## ⚠️ Important Warning

This project is **not a normal utility**.

Running crash-testing code can:

- 💥 Crash Windows
- 💾 Cause loss of unsaved work
- 🔄 Force an unexpected restart
- 🧪 Disrupt running applications
- ⚠️ Potentially cause other system problems

### ❌ DO NOT

- ❌ Run it on someone else's computer
- ❌ Run it on a school computer to skip work
- ❌ Use it to intentionally disrupt another person's work
- ❌ Run it while important files are open
- ❌ Treat it as a harmless prank

### ✅ DO

- ✅ Use a computer you own
- ✅ Use a virtual machine when possible
- ✅ Save your work first
- ✅ Understand the risks before testing

---

## 📁 Repository contents

```text
invoke-bsod/
├── crash.ps1      ← the only file you need
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
└── README.md
```

---

## ⚖️ License & disclaimer

GPL-3.0 — see [LICENSE](LICENSE). Liability and usage limits are spelled out in
[DISCLAIMER.md](DISCLAIMER.md).
