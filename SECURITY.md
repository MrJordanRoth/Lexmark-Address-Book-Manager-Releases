# Security Policy

## Supported Versions

Security updates and bug fixes are provided for the latest release only. Users are encouraged to stay up to date using the application's built-in update checker.

| Version | Supported          |
| ------- | ------------------ |
| 1.1.x   | :white_check_mark: |
| < 1.1.0 | :x:                |

## Reporting a Vulnerability

If you discover a security vulnerability in **Lexmark Address Book Manager**, please **do not** open a public GitHub issue.

Instead, report it privately using GitHub's **Private Vulnerability Reporting**:

1. Go to the **Security** tab of this repository.
2. Click **Report a vulnerability**.
3. Include a description of the issue, the version you are running, and steps to reproduce (if applicable).

### What to Expect

- **Initial response:** You can expect an acknowledgment within a few business days.
- **Updates:** If the report is accepted, we will work on a fix and coordinate a patch release (with updated SHA-256 checksums) before publicly disclosing the issue.
- **Declined reports:** If an issue is determined not to be a security vulnerability (for example, expected behavior such as trusting self-signed printer HTTPS certificates or unsigned executable SmartScreen prompts), we will explain why in the private advisory thread.

## Verifying Releases

Starting with `v1.1.1`, every release includes a **SHA-256** checksum in the release notes and as an attached `.sha256` file. You can verify your download in PowerShell before running it:

```powershell
Get-FileHash .\Lex-AddressBook-Manager.exe -Algorithm SHA256
