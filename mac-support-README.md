# macOS Support Ticket Queue — Jira Portfolio Project

## Overview
This project simulates an IT Helpdesk ticket queue focused specifically on **macOS troubleshooting and support**, built in Jira. It demonstrates practical Mac support skills: diagnosing boot issues, managing FileVault encryption, resolving update failures, and troubleshooting Apple ecosystem features like AirDrop and Time Machine.

## Tools Used
- **Jira Cloud** — ticket tracking and workflow management
- **GitHub** — project documentation and portfolio hosting

## Workflow
Tickets are tracked through: `To Do → In Progress → Resolved`

Each ticket is tagged with a **priority level** reflecting real-world urgency — for example, a device that won't boot is prioritized above a low-impact feature issue like AirDrop.

## Sample Tickets

| Ticket | Priority | Category | Status |
|--------|----------|----------|--------|
| MacBook won't boot past Apple logo | High | Hardware/OS | To Do |
| FileVault recovery key needed | High | Security | To Do |
| macOS update failing to install | Medium | OS | To Do |
| Time Machine backup not completing | Medium | Backup | To Do |
| AirDrop not working between devices | Low | Networking | Resolved |
| App blocked by Gatekeeper (unidentified developer) | Low | Security | Resolved |

*(Screenshots of the board and resolved tickets are in the `/screenshots` folder.)*

## Example Resolution
**Ticket:** AirDrop not working between devices
**Resolution:** Checked AirDrop visibility settings — found it set to receiving off. Re-enabled AirDrop visibility (Everyone for 10 Minutes) via Control Center on both devices. Confirmed file transfer completed successfully. Status changed to Resolved.

## Skills Demonstrated
- macOS troubleshooting (boot issues, Recovery Mode concepts, update failures)
- FileVault and Mac security fundamentals
- Time Machine backup troubleshooting
- Apple ecosystem features (AirDrop, Gatekeeper)
- Ticket prioritization and clear resolution documentation

## What I'd Do Next
- Add step-by-step Terminal/Recovery Mode procedures for common fixes
- Track average resolution time per ticket category
- Expand to cover MDM (Mobile Device Management) basics for enterprise Mac support

---
*This is a self-directed practice project built to demonstrate macOS-specific IT support skills for job applications.*
