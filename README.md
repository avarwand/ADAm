# ADUm (Active Directory User Monitor)
A professional **graphical Active Directory user monitoring tool** for Windows, designed to easily search and manage users across multiple domains with high performance and reliability.
The application provides full **GUI control**, **multi-domain support**, **exact logon retrieval**, and **export capabilities**, all wrapped in a beautiful, compact dark mode interface.

---
## Main Features
- 🔍 **Multi-Domain Search**: Discover and filter users across multiple Active Directory domains.
- ⏱️ **Exact Last Logon**: Retrieve precise last logon times from all domain controllers.
- 👤 **User Account Info**: View enabled status, password last set, account expiration, creation date, and location details (office, city, postal code, street).
- 📊 **Export to CSV**: Save search results in semicolon-delimited CSV format.
- 📝 **Comprehensive Logging**: Track all operations with save and clear options.
- 🎨 **Dark Mode Interface**: Modern, intuitive GUI with progress tracking and status updates.
- ⚙️ **Smart Domain Handling**: Automatically detects reachable domains and disables unreachable ones.
- 🔒 **Permission Aware**: Requires appropriate AD permissions for querying domains.

---
## System Requirements
- **Operating System**: Windows 10 or later (recommended)
- **Dependencies**: Active Directory environment with query permissions
- **Other**: .NET Framework 4.5 or later
All required components are handled automatically by the application.

---
## Usage
1. **Run the Application**
   - Execute `ADUm.exe`.
   - The main GUI window will open automatically.
2. **Load Domains**
   - Click "Load Domains" to discover available Active Directory domains.
3. **Select Domains**
   - Choose desired domains (unreachable ones are marked and disabled).
   - Use "Select All" for reachable domains or "Select None".
4. **Enter Search Term**
   - Input user search term (supports wildcards; use "." for all users).
5. **Start Search**
   - Click "Search Selected" to begin.
   - Monitor progress via the status bar and log.
6. **View Results**
   - Results appear in the grid view.
   - Double-click username to copy to clipboard.
   - Click "Get Exact" for precise last logon.
7. **Export and Manage**
   - Use "Export CSV" to save results.
   - Save or clear logs as needed.
8. **Stop Search**
   - Click "Stop" to halt ongoing searches.

---
## Logging and Configuration
- All actions and messages are displayed in the **Log Window**.
- Log entries can be **saved or cleared** directly from the GUI.
- Search progress and errors are logged in real-time.

---
## Common Issues
- ❌ **Domain Loading Errors**: Check AD connectivity and permissions.
- ⚠️ **Unreachable Domains**: Marked with ✗; ensure network access to domain controllers.
- 🔑 **Permission Denied**: Verify user has read permissions in target domains.
- ⏱️ **Slow Searches**: Large domains may take time; use specific search terms.

---
## Technical Details
- **Framework**: Windows Forms (GUI)
- **Engine**: Active Directory integration
- **Automation Tools**: Built-in job management for concurrent operations
- **License Type**: Freeware (Avarwand License)

---
## Contributing
This software is distributed as **freeware** by **Avarwand**.
Suggestions, bug reports, and feature requests are welcome via email or GitHub issues.

---
## License
This software is released as freeware under the following terms:
**END USER LICENSE AGREEMENT (EULA)**
This software, **ADUm**, is provided by **Avarwand**, free of charge for personal and commercial use.
By installing or using this software, you agree to:
- Use the software in compliance with the EULA
- Not reverse engineer, decompile, or modify the software
- Not redistribute or claim ownership of the software
- Accept the software "as is" without warranties
*For full EULA terms, see the LICENSE file in this repository.*

---

**Developed by Payam Avarwand**
**Initial Release: September 2025**
**Last Updated: November 12, 2025**

---
## Contact
**Payam Avarwand**
Email: payam_avar@yahoo.com
© 2025 Avarwand. All rights reserved.