---
name: Bug report
about: Report an issue with Lexmark Address Book Manager
title: ''
labels: ''
assignees: ''

---

name: Bug Report
description: Report an issue with Lexmark Address Book Manager
title: "[Bug]: "
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for reporting an issue! Please include your app version (shown in the bottom-right corner of the window) and printer model so we can reproduce it.

  - type: input
    id: app-version
    attributes:
      label: App Version
      description: Found in the bottom-right corner of the application window.
      placeholder: "e.g., v1.0.2"
    validations:
      required: true

  - type: input
    id: printer-model
    attributes:
      label: Lexmark Printer Model & Firmware
      description: Which Lexmark device(s) were you connected to?
      placeholder: "e.g., Lexmark CX532adwe / MX431"
    validations:
      required: true

  - type: dropdown
    id: protocol
    attributes:
      label: Connection Protocol
      options:
        - HTTPS (Default)
        - HTTP
    validations:
      required: true

  - type: textarea
    id: description
    attributes:
      label: What happened?
      description: Describe the bug and what you expected to happen instead.
    validations:
      required: true

  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      placeholder: |
        1. Connect to printer IP...
        2. Click on '...'
        3. See error in the activity log
    validations:
      required: true

  - type: textarea
    id: logs
    attributes:
      label: Activity Log Output (Optional)
      description: Paste any error lines from the bottom log box (be sure to remove any sensitive IP addresses or usernames).
      render: text
