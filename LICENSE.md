# End User License Agreement (EULA)

## ADAm | Avarwand Active Directory Account monitor


This End User License Agreement (the "Agreement") is a legal agreement between you, either an individual or a legal entity ("You"), and **Avarwand** (independent software developer, the "Author") for the software product **"Avarwand Active Directory Account monitor"** ("ADAm" or the "Software"), including its executable files and any accompanying documentation.

The Software is a **freeware** tool designed to search, compare, and monitor user, computer, and group accounts in Microsoft Active Directory. It is distributed in compiled executable form only, as a Windows installer (MSI). The source code is not published.

**By installing, copying, or otherwise using the Software, You agree to be bound by the terms of this Agreement. If You do not agree to these terms, do not install or use the Software.**

---

### 1. License Grant

The Author grants You a non-exclusive, worldwide, royalty-free license to install and use the Software, free of charge, on any number of devices, for both personal and commercial purposes, subject to the terms of this Agreement.

The Software is licensed, not sold.

---

### 2. Free Redistribution and Promotion

The Author welcomes the free sharing of the Software. Any person, organization, or platform may redistribute, host, mirror, advertise, and promote the Software **free of charge**, provided that all of the following conditions are met:

1. **Unmodified and complete.** The Software is distributed in its original, complete, and unmodified form, including this Agreement and all copyright and proprietary notices.
2. **No monetization.** No fee, payment, donation, or other compensation may be charged or required for the Software, or for access to, downloading, or redistribution of it, whether directly or indirectly (for example, through a paid membership, package, or subscription that includes the Software). The Software may not be sold, rented, leased, sublicensed for compensation, offered as a paid download, used as a purchase incentive or reward, or bundled with or tied to any paid product, service, or subscription.
3. **Free and unrestricted access.** Where the Software is made available to the public, access to it may not be conditioned on any barrier or obligation, including mandatory registration or account creation, completion of surveys or third-party offers, provision of payment details, "content lockers" or similar unlock mechanisms, or artificial waiting periods, speed limits, or download limits designed to promote a paid service. The Software must remain directly and freely accessible to all end users.
4. **Honest attribution.** The Software must be clearly attributed to Avarwand. You must not claim ownership or authorship of the Software or present it as your own work.
5. **No deceptive or harmful distribution.** The Software must not be distributed together with malware, adware, or unwanted bundled software, nor through deceptive "download wrappers," pay-per-install installers, or similar schemes.

Ordinary advertising on a hosting or promoting platform (for example, an ad-supported download website or a monetized video review) is permitted, provided that the Software itself remains free of charge and that the advertising does not gate or condition access to it (see condition 3 above).

Where reasonably possible, please link to the official source: [github.com/avarwand](https://github.com/avarwand/)

---

### 3. Restrictions

Except as expressly permitted in this Agreement, You will not, and will not permit others to:

1. Reverse engineer, decompile, or disassemble the Software, or attempt to derive its source code, **except and only to the extent that such activity is expressly permitted by applicable law notwithstanding this limitation** (for example, under Articles 5 and 6 of Directive 2009/24/EC or §§ 69d and 69e of the German Copyright Act) **or by the license terms of an included third-party component**;
2. Modify, adapt, translate, or create derivative works of the Software;
3. Remove, alter, or obscure any copyright, trademark, or other proprietary notices;
4. Sell, rent, lease, sublicense, or otherwise commercially exploit the Software;
5. Use the Software for any unlawful, malicious, or harmful purpose, including accessing directory information without authorization, or processing personal data in violation of applicable data protection law or the rights of third parties.

---

### 4. Ownership

All rights, title, and interest in and to the Software, including all intellectual property rights, are and shall remain the exclusive property of the Author. All rights not expressly granted to You in this Agreement are reserved by the Author.
The ADAm icon and branding elements are original creations of Avarwand.

You retain all rights to the data You process with the Software, including the directory information displayed and the files You export. The Author claims no ownership of, and receives no access to, Your data.

---

### 5. Name and Trademarks

"Avarwand", "Avarwand Active Directory Account monitor", "ADAm", and any associated logos identify the Author and the Software. This Agreement does not grant You any right to use these names or logos as Your own trademarks, brand names, product names, or product identities.

You may use these names solely to truthfully identify, describe, and promote unmodified copies of the Software, provided that such use does not suggest sponsorship, endorsement, or affiliation by the Author and is not likely to cause confusion.

---

### 6. Third-Party Components

The Software may include or rely on third-party components that are subject to their own license terms. Those terms apply to the respective components and, in the event of a conflict, take precedence over this Agreement for those components. Any applicable third-party notices are provided in an accompanying `THIRD-PARTY-NOTICES` file.

**Microsoft RSAT and Active Directory.** The Software requires the **Remote Server Administration Tools (RSAT)** of Microsoft, specifically the Active Directory tools, to communicate with Active Directory. RSAT is **not part of the Software**: it is a separate, independent product of Microsoft Corporation and is licensed under Microsoft's own terms. "Microsoft", "Windows", and "Active Directory" are trademarks of Microsoft Corporation; the Author is not affiliated with, endorsed by, or sponsored by Microsoft. The Software uses RSAT as an external component. For Your convenience, the Software can, at Your request, start the installation of RSAT through the means provided by Windows (for example, Windows Update) or from files that You supply; alternatively, You may install RSAT yourself from any official source. All rights in RSAT remain with Microsoft.

---

### 7. Privacy

The Software runs locally on Your device. It does not collect, store, or transmit any personal data, usage statistics, or telemetry to the Author. The directory information displayed by the Software is read from Your own organization's Active Directory and is shown only on Your device; exported files (such as CSV files) are saved only to the location You choose.

The network activity of the Software is limited to the following:

1. **Communication with Your directory.** The Software connects to the domain controllers of Your own organization, using the standard directory protocols, to retrieve the information You request.
2. **Optional update check.** When You click "Check for Updates", or, if You have switched it on (it is off by default), automatically at startup, the Software contacts the public release page of the Software on GitHub to determine whether a newer version exists. Only the request itself and the name and version number of the Software are sent; nothing is downloaded or installed automatically. As with any Internet connection, Your IP address is visible to the contacted server.
3. **Optional installation of RSAT.** If You choose to install RSAT with the help of the Software, the download is performed by Windows from its usual source, at Your request.

Locally, the Software stores its settings (for example, the update preferences and the chosen CSV delimiter) in a data folder on Your device (under Your user profile), which You can view, change, and delete at any time.

---

### 8. Authorized Use and Data Protection

The Software is a tool for the administration and monitoring of directories. You are solely responsible for using it only on directories, domains, and accounts that You are authorized to access, and for complying with all applicable laws and organizational policies, including data protection law (such as the General Data Protection Regulation, GDPR), when You view, copy, export, store, or share personal data obtained through the Software.

The Software is designed to read directory information only; it does not create, modify, or delete directory objects. Its results reflect the state of the directory and of the domain controllers at the moment of the query and may differ between domain controllers (for example, regarding the last logon).

---

### 9. Disclaimer of Warranty

To the maximum extent permitted by applicable law, the Software is provided **"AS IS"**, without warranty of any kind, either express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement. The Author does not warrant that the Software will be error-free or uninterrupted, or that the displayed information is complete or current.

You use the Software at Your own risk. Please verify important information before You base decisions on it.

---

### 10. Limitation of Liability

To the maximum extent permitted by applicable law, in no event shall the Author be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, without limitation, loss of data, system damage, loss of profits, or business interruption) arising out of the use of or inability to use the Software, even if advised of the possibility of such damages.

Nothing in this Agreement excludes or limits the Author's liability for willful misconduct or gross negligence, for injury to life, body, or health, or for any other liability that cannot be excluded or limited under applicable law. The mandatory statutory rights of consumers remain unaffected.

---

### 11. Termination

This Agreement is effective until terminated. Your rights under this Agreement will terminate automatically, without notice from the Author, if You fail to comply with any of its terms. Upon termination, You must immediately cease all use of the Software and destroy all copies in Your possession or control.

Sections 4, 5, 9, 10, 12, and 13 shall survive any termination of this Agreement.

---

### 12. Severability

If any provision of this Agreement is held to be invalid or unenforceable, that provision shall be enforced to the maximum extent permissible, and the remaining provisions of this Agreement shall remain in full force and effect.

---

### 13. Governing Law

This Agreement shall be governed by and construed in accordance with the laws of the Federal Republic of Germany, excluding its conflict-of-law rules and the United Nations Convention on Contracts for the International Sale of Goods (CISG).

If You are a consumer, this choice of law does not deprive You of the protection afforded to You by the mandatory provisions of the law of the country in which You habitually reside.

---

### 14. Entire Agreement

This Agreement constitutes the entire agreement between You and the Author with respect to the Software and supersedes all prior or contemporaneous communications and proposals regarding its subject matter.

---


**© 2026 Avarwand. All rights reserved.**

Contact: [avarwand@yahoo.com](mailto:avarwand@yahoo.com)

Official page: [github.com/avarwand](https://github.com/avarwand/)
