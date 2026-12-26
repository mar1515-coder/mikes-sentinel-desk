# Mike's Sentinel Desk 3.2

**An interactive cybersecurity toolkit for practicing security analysis, incident response, and GRC workflows.** Built with HTML, CSS, and JavaScript.

## Features

- **SHA-256 hashing:** Generate text or local-file fingerprints (20 MB file limit).
- **Log triage:** Flag common authentication failures, access denials, and errors.
- **IOC formatter:** Defang and refang indicators for reports.
- **Network and web utilities:** IPv4 subnet calculator and HTTP security-header checks.
- **JSON formatter and password generator:** Validate event data and create random passwords.
- **Incident tracker and risk register:** Record investigations, control gaps, and remediation notes.
- **Structured incident tracker:** Capture incident ID, classification, timeline, scope, evidence, controls, root-cause status, owners, reviewers, and risk scores.
- **GRC report builder:** Export executive, technical, combined, or risk/control reports as text or PDF through the browser print dialog.

## Try it

1. Open `index.html` in a browser, preferably over HTTPS or localhost for SHA-256 support.
2. Follow the SOC workflow stages in the primary navigation or open a utility from Security Tools.
3. Use fictional or sanitized data. Try **Log Triage → Load demo** or **Incident Tracker → Add sample**.
4. Generate a report from your saved sample records.

**Quick hash check:** Hash the text `abc`. Expected SHA-256:

`ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`

## Scope and limitations

This is a **client-side educational prototype**, not a production SIEM or antivirus. It does not execute or upload files, scan networks, or detect malware. Log analysis uses basic keyword matching, and header checks only confirm presence. Incident and risk records are stored unencrypted in the browser's local storage; do not enter sensitive information. A hash does not establish that a file is safe.

## Development

Created iteratively with assistance from **Microsoft Copilot** for application code, design, and documentation. The project is intended for hands-on learning and further testing. Planned improvements include automated tests and analysis of sanitized Wazuh exports.
