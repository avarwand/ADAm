<div align="center">

Avarwand

# Active Directory Account monitor

[![WinGet Package](https://img.shields.io/winget/v/Avarwand.ADAm?style=for-the-badge&logo=windows&logoColor=white&label=WINGET&labelColor=1F1F1F&color=0078D4)](https://winstall.app/apps/Avarwand.ADAm)

</div>


A **modern GUI tool** for **searching, comparing and monitoring Users and Groups across all your Active Directory domains**, with speed, clarity and safety.

> _No command line | Read-only | Full overview_

---

## Features

### Users
- **Multi-domain user search**: find accounts by name, username or user principal name in one or many domains at once
- **Account overview**: account state (enabled / disabled), creation date, password last set, account expiration, office, city, postal code and street address
- **Multi-criteria result filter**: combine as many filter lines as you need, with a column selector, "Reverse" option and date filters (single day, before, after)
- **Exact Last Logon**: query every domain controller for the real last logon of one user, or of all listed users, in the background, without freezing the window
- **Color-coded log**: success, warnings and errors at a glance, with save and clear

### Groups
- **Group Members**: find groups and list all their members (users, groups and computers), with selectable attributes
- **User Lookup**: look up a user or computer account and see its group memberships
- **Group Compare**: compare the members of two groups (only in A, only in B, in both)
- **User Compare**: compare the group memberships of two users or computers

### Everything
- **One shared Domains panel** for both modules: all domains of your forest load gradually, with reachability check; unreachable domains are shown in red and cannot be selected
- **Right-click copy**: copy the value of any column of any row (for example "Copy Display Name", "Copy E-Mail Address", "Copy Last Logon Date")
- **CSV export** of every list, with your choice of semicolon or comma as delimiter
- **Responsive layout** that fits screens from 14" to 24"
- **Built-in help** for missing Active Directory tools: ADAm explains what is missing and can start the installation of RSAT for you, online or from a downloaded file or folder
- **Update check**: manual, or automatic at startup (off by default), nothing is downloaded or installed without you
- **Read-only by design**: ADAm only reads information, it never creates, changes or deletes anything in your directory
- **Clean dark-mode interface**, no technical knowledge required

---

## How to Use

1. The easiest way to install ADAm is through WinGet:

```powershell
winget install Avarwand.ADAm
```
Alternatively, download a release from the [Releases](https://github.com/avarwand/ADAm/releases) page.

2. Start **ADAm**. The domains of your forest load automatically in the **Domains** panel on the left
3. **Tick at least one domain**
4. Choose the **Users** or the **Groups** tab, and enter a search term (enter a point or a star sign to list everything)
5. Filter, compare, right-click to copy values, or **export** the result to CSV
6. **Done!**

---

## System Requirements

**Windows 10 / Windows 11** (or **Windows Server 2016** or newer), with the **RSAT: Active Directory Domain Services and Lightweight Directory Services Tools** (free from Microsoft), and **read access** to your Active Directory. The computer must be domain-joined or connected to your network (for example by VPN).

If the Active Directory tools are missing, ADAm tells you and offers to install them, over the Internet, or from a file or folder you downloaded.

---

## License

ADAm is **freeware**, released under a custom End User License Agreement (EULA) by **Avarwand**.

You may use and share ADAm free of charge, subject to the terms of the included [LICENSE.md](LICENSE.md).

ADAm is provided **"as is"**, without warranty of any kind.

---

## Code Statistics

Initial Release: September 2025  <br>
Latest Update: December 2026 (v2.1.38.1)

![Code lines Progression and Complexity Progression](docs/statistics_Codelines_Complexity.svg)

---

## Contributing

ADAm is primarily maintained by Avarwand.
Suggestions, bug reports, and improvement ideas are welcome. Pull requests are currently not accepted.

---

## About

**Developed by Avarwand Software**

📧 [avarwand@yahoo.com](mailto:avarwand@yahoo.com)  
🌐 [github.com/avarwand](https://github.com/avarwand/)

© 2026 Avarwand. All rights reserved.
