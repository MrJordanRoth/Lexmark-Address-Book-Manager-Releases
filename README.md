[![Latest Release](https://img.shields.io/github/v/release/MrJordanRoth/Lexmark-Address-Book-Manager-Releases?label=Latest%20Release)](https://github.com/MrJordanRoth/Lexmark-Address-Book-Manager-Releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/MrJordanRoth/Lexmark-Address-Book-Manager-Releases/total?label=Total%20Downloads)](https://github.com/MrJordanRoth/Lexmark-Address-Book-Manager-Releases/releases)

# Lexmark Address Book Manager — Releases

Official binary releases for **Lexmark Address Book & Group Manager** (Windows 10 / Windows 11).

A lightweight Windows GUI tool for managing Individual Contacts and Contact Groups directly on Lexmark printers (CX / MX / XC series) via the WebGlue EWS API.

![Lexmark Address Book Manager Main Window](assets/screenshot-main.png)

## Download

1. Go to the **[Releases](../../releases/latest)** page.
2. Download **`Lex-AddressBook-Manager.exe`** under **Assets**.
3. Run the executable directly—no installation or PowerShell configuration required.

The application checks this repository automatically on startup and will prompt you whenever a newer release is available.

> **Tip:** Hyphens are used in `Lex-AddressBook-Manager.exe` instead of spaces for reliable GitHub download links, command-line compatibility, and smooth auto-updating. For a friendlier name, right-click the file → **Send to → Desktop (create shortcut)** and rename the *shortcut* to **Lexmark Address Book Manager** (keep the original `.exe` filename unchanged).

## Features (v1.2.0)

- **Online & Offline Mode:** Create, import, edit, clean up, and export both **Individual Contacts** and **Contact Groups** locally without connecting to a printer first—great for staging new fleets or editing CSV backups offline.
- **Contacts & Groups Management:** Add, edit, delete, search, import/bulk upload via CSV, and export/back up Individual Contacts and Contact Groups. In Offline Mode, Contact Groups are automatically built from the CSV `membership` column and can be edited freely before pushing to a device.
- **Show Advanced Toggle:** Keeps both grids clean with friendly headers by default; check **Show Advanced** to reveal internal WebGlue fields (`GUID`, `Type`, `Username`, `Account Type`, Group `ID`).
- **Group-Aware Cleanup Tool:** Works both online and offline to detect duplicate contacts (by email or name) and stray CSV header/placeholder rows. Prefers keeping entries already assigned to groups and automatically re-links group memberships before deleting duplicates.
- **Send to Printer (Batch Transfer):** Push contacts and groups from either a connected printer or your offline workspace to a single printer or a `.txt` list of printer IPs.
  - **Dry-Run Mode:** Test connectivity and authentication without uploading any changes.
  - **CSV Batch Log Export:** Save timestamped per-printer results (`Success` / `Failed` + error details) after each run.
- **Saved Printer Profiles:** Save friendly names, IPs/hostnames, usernames, and HTTPS preferences locally for quick access.

### Offline Group Creation & Batch Transfer

![Create Offline Contact Group Dialog](assets/screenshot-groups.png)

![Send Offline Address Book to Printer Dialog](assets/screenshot-batch.png)

## Requirements & Compatibility

- **OS:** Windows 10 or Windows 11 (64-bit) with .NET Framework 4.x (built into Windows).
- **Network:** Access to the printer's EWS (port `443` for HTTPS or `80` for HTTP).
- **Permissions:** Printer admin credentials (if authentication is enabled on the device).
- **Supported Devices:** Lexmark CX / MX / XC series and other WebGlue-based EWS printers.

## Security & Notes

- **No Passwords Stored:** Saved profiles are stored locally at `%AppData%\LexmarkAddressBookManager\profiles.json` and contain only the profile name, IP/hostname, admin username, and HTTPS preference. Passwords are never written to disk.
- **Self-Signed Certificates:** The app automatically trusts self-signed HTTPS printer certificates for compatibility with standard internal printer setups.
- **Windows SmartScreen:** Because the executable is unsigned, Windows may display a SmartScreen prompt on first launch—click **More info → Run anyway** to proceed.
- **Batch `.txt` IP List Format:** List one IP address or hostname per line. Blank lines and lines starting with `#` are ignored.
- **Verify Download Integrity (SHA-256):** Each release includes the file's SHA-256 checksum in the release notes. To verify your download hasn't been modified, open PowerShell in the folder containing the file and run:
  ```powershell
  Get-FileHash .\Lex-AddressBook-Manager.exe -Algorithm SHA256
  ```

## Disclaimer & Limitation of Liability

This software is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement.

- **Use at Your Own Risk:** This tool modifies, adds, and deletes data directly on networked printers via their EWS API. Always **back up your existing address book** (via CSV export or the printer's web interface) before making bulk changes or running cleanup operations.
- **No Liability:** In no event shall the author(s) be liable for any claim, damages, data loss, printer misconfiguration, downtime, or other liability arising from the use or misuse of this software.
- **Not Affiliated with Lexmark or Xerox:** This is an independent, unofficial utility and is not affiliated with, endorsed by, or supported by Lexmark International, Inc. or Xerox Holdings Corporation. All product names and trademarks are the property of their respective owners.
