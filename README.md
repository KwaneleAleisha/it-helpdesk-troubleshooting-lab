# IT Help Desk & Troubleshooting Lab

A practical IT support portfolio project documenting six Windows 11 troubleshooting scenarios. This project demonstrates hands-on experience in diagnosing computer performance issues, investigating network connectivity, supporting applications and user accounts, troubleshooting printing problems, and managing Windows updates.

The lab follows a help desk workflow: identify the reported issue, investigate the system, perform diagnostic tests, document findings, and record the outcome.

## Project Overview

| Project Detail | Description |
|---|---|
| Project | IT Help Desk & Troubleshooting Lab |
| Category | IT Support / Technical Support |
| Environment | Windows 11 Pro |
| Role | IT Support Technician |
| Case Studies | 6 |
| Documentation | Troubleshooting tickets and technical reports |
| Evidence | Screenshots of diagnostic procedures and results |

## Troubleshooting Case Studies

### HD-001: Slow Computer Performance

**Category:** Hardware & Performance Troubleshooting  
**Status:** Resolved

Investigated a Windows 11 computer experiencing slow performance.

**Tasks performed:**
- Inspected system specifications.
- Monitored CPU, memory and disk utilisation using Task Manager.
- Identified high-impact startup applications.
- Disabled unnecessary Chrome startup activity.
- Checked and installed available Windows updates.
- Monitored system performance after restarting.

**Outcome:** Improved system responsiveness, with reported CPU utilisation decreasing to 24% and disk activity decreasing to 8% after restarting.

**Skills demonstrated:** Windows performance monitoring, Task Manager, startup application management and system maintenance.

### HD-002: Network Connectivity Troubleshooting

**Category:** Networking  
**Status:** Pending Further Investigation

Investigated a reported internet connectivity problem using Windows networking tools.

**Commands and tools used:**

```bash
ipconfig /all
ping 192.168.100.1
ping 8.8.8.8
nslookup google.com
```

**Tasks performed:**
- Inspected IPv4 network configuration.
- Verified DHCP configuration.
- Tested communication with the default gateway.
- Tested external IP connectivity.
- Investigated DNS resolution.
- Verified website accessibility using Google Chrome.

**Outcome:** All diagnostic tests were successful. The original connectivity issue could not be reproduced, so its exact cause remains undetermined.

**Skills demonstrated:** IPv4 addressing, DHCP, DNS, gateway troubleshooting, ICMP testing and Command Prompt.

### HD-003: Microsoft Word Troubleshooting

**Category:** Software Support  
**Status:** Unable to Reproduce – Monitoring Required

Investigated a reported Microsoft Word application problem.

**Tasks performed:**
- Verified Microsoft Word installation.
- Tested application launch.
- Created a test document.
- Saved and reopened the document.
- Checked Microsoft Office update settings.
- Inspected Windows Reliability Monitor.

**Outcome:** Microsoft Word operated normally during testing. The original issue could not be reproduced.

**Skills demonstrated:** Application troubleshooting, Microsoft Office support, document management and Windows Reliability Monitor.

### HD-004: Windows User Account Support

**Category:** User Account & Access Support  
**Status:** Unable to Reproduce – Monitoring Required

Investigated a reported Windows sign-in problem.

**Tasks performed:**
- Inspected Microsoft account configuration.
- Checked Windows sign-in options.
- Verified keyboard language settings.
- Tested the Windows lock screen.
- Attempted sign-in using the normal authentication method.

**Outcome:** The user successfully accessed the Windows desktop. No account changes or password resets were required.

**Skills demonstrated:** Windows account support, authentication troubleshooting, keyboard configuration and user assistance.

### HD-005: Printer Connectivity Troubleshooting

**Category:** Peripheral & Printer Support  
**Status:** Unresolved – Further Investigation Required

Investigated a reported issue involving an unavailable office network printer.

**Tasks performed:**
- Inspected installed printers.
- Attempted to discover the network printer.
- Checked the Windows Print Spooler service.
- Inspected the print queue.
- Created a test document.
- Tested printing using Microsoft Print to PDF.

**Outcome:** Virtual printing worked successfully. However, the physical network printer was unavailable for testing, so the original issue remains unresolved.

**Skills demonstrated:** Windows printer management, Print Spooler, print queues and peripheral troubleshooting.

### HD-006: Windows System Update & Maintenance

**Category:** System Administration  
**Status:** Update Installed – Restart Initiated

Investigated an available Windows system update.

**Tasks performed:**
- Inspected Windows Update settings.
- Identified an available December 2026 update.
- Downloaded and installed the update.
- Initiated the required system restart.

**Outcome:** The update installation process was completed and Windows requested a restart to finalise the update.

**Skills demonstrated:** Windows Update management, system maintenance and update troubleshooting.

## Technical Skills Demonstrated

| Area | Skills |
|---|---|
| Operating Systems | Windows 11 Pro |
| System Administration | Windows Settings, Services, Windows Update |
| Networking | IPv4, DHCP, DNS, Gateway Configuration |
| Diagnostics | Task Manager, CMD, Ping, NSLookup |
| Software Support | Microsoft Word, Microsoft Office |
| User Support | Microsoft Accounts, Sign-in Options |
| Printer Support | Print Spooler, Print Queue, Microsoft Print to PDF |
| Documentation | Incident Records, Troubleshooting Reports |
| Technical Support | Investigation, Testing, Findings and Escalation |

## Tools & Technologies

- Windows 11 Pro
- Windows Task Manager
- Windows Command Prompt
- Windows Settings
- Windows Services (`services.msc`)
- Windows Reliability Monitor (`perfmon /rel`)
- Microsoft Word
- Google Chrome
- Microsoft Print to PDF

## Project Structure

```text
it-helpdesk-troubleshooting-lab/
│
├── README.md
│
├── tickets/
│   ├── HD-001-slow-computer-performance.docx
│   ├── HD-002-network-connectivity.docx
│   ├── HD-003-microsoft-word.docx
│   ├── HD-004-windows-user-account.docx
│   ├── HD-005-printer-connectivity.docx
│   └── HD-006-windows-system-update.docx
│
├── reports/
│   ├── HD-001-report.docx
│   ├── HD-002-report.docx
│   ├── HD-003-report.docx
│   ├── HD-004-report.docx
│   ├── HD-005-report.docx
│   └── HD-006-report.docx
│
└── evidence/
    ├── HD-001/
    ├── HD-002/
    ├── HD-003/
    ├── HD-004/
    ├── HD-005/
    └── HD-006/
```

## Key Learning Outcomes

Through this practical lab, the following capabilities were developed:

1. Applying a structured approach to IT incident investigation.
2. Diagnosing Windows operating system and application problems.
3. Using command-line tools to investigate network connectivity.
4. Understanding basic network configuration and DNS resolution.
5. Supporting Windows user accounts and authentication.
6. Investigating printer availability and Windows printing services.
7. Managing Windows updates and routine system maintenance.
8. Documenting technical findings and recommending further action when necessary.

## Important Notes

This repository contains practical troubleshooting exercises and their supporting documentation.

The recorded outcomes reflect the actual tests performed. Cases that could not be reproduced or fully resolved are explicitly identified rather than presented as successful fixes.

## Author

**Kwanele**

IT Support | Technical Troubleshooting | Networking | Windows Administration

This project forms part of my growing technical portfolio and demonstrates my practical approach to IT support, problem-solving and technical documentation.
