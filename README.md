<p align="center">
  <img src="docs/images/banner.png" alt="Fleet Manager: self-hosted monitoring and remote management for school PCs and printers" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/node-js-18-339933-74321e.svg" alt="Node.js 18+" />
  <img src="docs/images/badges/express-4-000000-135cca.svg" alt="Express 4" />
  <img src="docs/images/badges/sqlite-better-sqlite3-003b57-9d085a.svg" alt="SQLite" />
  <img src="docs/images/badges/websocket-ws-4b5563-baa1a2.svg" alt="WebSocket" />
  <img src="docs/images/badges/powershell-5-1-agent-5391fe-5bd332.svg" alt="PowerShell agent" />
  <img src="docs/images/badges/snmp-v2c-0f766e-adf344.svg" alt="SNMP v2c" />
  <img src="docs/images/badges/source-private-6b7280-648d87.svg" alt="Source: private" />
</p>

Fleet Manager is a self-hosted remote monitoring and management (RMM) system for a school's Windows PCs and printers. A PowerShell agent on each PC reports hardware, health and security status to a Node.js server and picks up queued commands, while network printers are polled over SNMP. IT staff use a web dashboard to watch the whole fleet live, run commands on one PC or a whole room, schedule routine jobs and keep an IT asset register with QR labels. It runs as a single Node.js process with a SQLite file, with no SaaS subscription. It was built for a school's IT operations; the screenshots below use a fictional demo fleet.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/overview.png" alt="Overview: PCs and printers online, active alerts, pending commands, quick actions and recent alerts" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/device-detail.png" alt="Device detail: hostname, asset ID, IP, MAC, location, logged-in user, RAM and disk use, groups and remote commands" /></td>
    <td width="50%"><img src="docs/images/devices.png" alt="Devices: status, location, user, RAM and disk bars and time since the last agent report" /></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/images/assets.png" alt="Asset register overview: assets in use, data completeness, labels not yet printed, stocktake and warranty status" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Demo data: hostnames, addresses, users and rooms are fictional. The interface is in Thai with English labels.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Overview | Live counts of PCs and printers online, active alerts and pending commands, with quick actions, recent alerts and recent admin activity; updates are pushed over WebSocket |
| PC monitoring | RAM, disk and CPU use, uptime, logged-in user, OS version and pending reboot; per-device tabs for hardware, network adapters, top processes, Defender, firewall, BitLocker, Windows Update, user sessions and recent system errors; 30-day history |
| Printer monitoring | SNMP polling of ink or toner levels, page count and printer state; printers attached to a PC are discovered by its agent and registered automatically |
| Remote commands | Shutdown, reboot, lock, on-screen message, PowerShell script with returned output, Wake-on-LAN and screenshot of the user's screen, sent to one PC, a group, a floor or the whole fleet; saved command presets |
| Web terminal | Runs PowerShell on a chosen PC from the browser and shows the result |
| Printer maintenance | Clear queue, restart spooler, pause, resume and test page through the host PC; nozzle check and head cleaning for Epson ink-tank printers |
| Software | Optional installed-software inventory per PC; install, upgrade or uninstall apps from a curated winget catalog on many PCs at once |
| Schedules | Cron-style recurring commands, for example shutting down a lab at the end of each school day |
| Classroom mode | Locks the PCs of a room or group until a set end time and re-locks them if a user unlocks early |
| Alerts | Offline devices, low ink and high RAM or disk use, with optional push to a Google Chat space |
| Reports | Weekly fleet summary generated every Monday and on demand, optionally posted to Google Chat |
| Energy saver | After-hours shutdown for opted-in PCs on weekdays, with an estimated monthly energy saving |
| USB and printing | USB device and print job reports from each PC; block or unblock USB storage remotely |
| Floor plans | Upload a floor plan image and place devices on it |
| Asset register | IT assets of every kind (PCs, printers, AV, network, CCTV and more) with categories, status, purchase and warranty data; QR labels for label tape or A4 sticker sheets; scanning a label opens the asset to record a stocktake, loan, return, repair or retirement; CSV import with a dry-run check and CSV export |
| Agent rollout | The server generates a one-line installer and a setup file for each PC, collects a post-install check report and updates all agents automatically when a new agent version is published |
| Access control | Admin and read-only viewer roles, session tokens, login lockout, per-role IP allowlists, optional TOTP two-factor sign-in for admin, audit log and database backup |

## Highlights

- **Pull-based agent with instant wake-up.** Agents poll the server, so no inbound port is needed on the PCs for normal operation. Commands queued for a PC ride back in the reply to its next status report, and the server can send a small UDP wake packet so the agent polls immediately instead of waiting for its interval. After running a command the agent polls again at once, so chains of commands complete quickly.
- **Self-updating agent.** The server fingerprints its copy of the agent script and watches it for changes. An agent that reports an older version receives an update command, downloads the new script, checks it looks like a real agent file and exits, and a small wrapper restarts it with the new code.
- **Working around the SYSTEM account.** The agent runs as SYSTEM so it survives log-offs, but SYSTEM cannot draw on the user's desktop. Screenshots and message pop-ups run through a short-lived scheduled task in the logged-in user's session, with several fallback methods for messages.
- **One store for live data and the asset register.** The register and the monitoring side share one device table, matched by hostname, so data reported by agents and SNMP lands on the same record that staff label and audit. Devices marked as spare, on loan, in repair or retired are left out of ping checks and offline alerts.
- **Schema that migrates itself.** On start the server creates missing tables, adds any missing columns and then builds indexes and seed data, so an older database upgrades in place without a separate migration step.
- **Direct printer control.** For ink-tank printers attached by USB, the agent sends the printer's own maintenance byte sequences straight to the print spooler through a small embedded .NET helper.

## Tech stack

- **Server:** Node.js with Express, `ws` for WebSocket, `better-sqlite3` (SQLite in WAL mode), `node-cron`, `net-snmp`, `ping` and `qrcode`
- **Dashboard:** single-page app in plain HTML, CSS and JavaScript with light and dark themes, installable as a web app
- **Asset register:** separate lightweight page set with QR label printing and a mobile-friendly scan view
- **Agent:** Windows PowerShell 5.1 using CIM/WMI, Task Scheduler and winget, with a small embedded C# helper for raw printer commands
- **Integrations:** Google Chat incoming webhook for alerts and weekly reports

## Architecture

```mermaid
flowchart LR
    subgraph PCS["Windows PCs"]
        AG["PowerShell agent<br/>scheduled task as SYSTEM<br/>restarted by a wrapper"]
    end
    PRN["Network printers"]
    subgraph SRV["Fleet Manager server: one Node.js process"]
        API["REST API<br/>agent and admin routes"]
        JOBS["Scheduled jobs<br/>ping, SNMP, alerts,<br/>schedules, reports, cleanup"]
        REG["Asset register module"]
        WS["WebSocket push"]
        DB[("SQLite")]
    end
    UI["Dashboard"]
    MOB["Asset register and<br/>QR scan pages"]
    CHAT["Google Chat"]

    AG -- "status report with shared secret" --> API
    API -- "queued commands in the reply" --> AG
    AG -- "command results, screenshots,<br/>print jobs, USB devices" --> API
    JOBS -. "UDP wake packet" .-> AG
    JOBS -- "SNMP and ping" --> PRN
    API --> DB
    JOBS --> DB
    REG --> DB
    UI -- "session token" --> API
    MOB --> REG
    WS -- "live updates" --> UI
    JOBS -- "alerts and weekly report" --> CHAT
```

**Agent and server protocol.** Each agent sends a JSON status report over HTTP on a fixed interval (five minutes by default, adjustable from the server per device). The report carries the hostname, addresses, resource use, logged-in user and a detail block with hardware, network and security information. The server creates or updates the device record, stores a history snapshot at most every fifteen minutes, collects any pending commands for that PC (by hostname, group, floor or the whole fleet), marks them as sent and returns them in the same response together with the current poll interval and agent version. The agent runs each command and posts the result back, which the dashboard shows live through WebSocket. Commands expire if a PC does not pick them up in time.

```mermaid
sequenceDiagram
    participant A as Agent on PC
    participant S as Server
    participant D as Dashboard
    D->>S: Queue command for a room
    S-->>A: UDP wake packet (optional)
    A->>S: Status report + shared secret
    S->>A: Pending commands, poll interval, latest agent version
    A->>A: Run command
    A->>S: Result for each command
    S-->>D: Live update over WebSocket
```

**PowerShell and installer side.** The agent is a single PowerShell script that runs as a Windows scheduled task under the SYSTEM account, started at boot and at log-on. A wrapper script keeps it alive and restarts it after it exits, which is also how self-updates and server address changes take effect. The server can generate a complete installer for a PC, offered as a one-line command or a downloadable setup file that asks for administrator rights. The installer downloads the agent, writes its local settings, registers the scheduled task, waits for the first check-in and uploads a short diagnostic report that the dashboard shows per device. The server address embedded in the installer is resolved so PCs never receive a loopback address. On the server host, a small PowerShell wrapper restarts the Node.js process if it stops, and it can be started at log-on as a scheduled task.

**Main parts**

| Part | Role |
|---|---|
| Server core | REST API, authentication, command queue, alert rules, cron jobs, SNMP and ping polling, WebSocket broadcast, agent publishing and installer generation |
| Asset register module | Asset records, history events, QR label data, CSV import and export, scan landing pages |
| Dashboard | Single-page admin UI for monitoring, commands, schedules, software, classroom mode, reports and settings |
| PC agent | Status collection, command execution, wake listener, self-update, print job and USB reporting |
| Wrappers | Keep the agent and the server running and restart them after updates or crashes |

## Security

- **Sessions.** Admin and read-only viewer accounts sign in to receive a random per-session token, which both the dashboard and its live WebSocket connection present.
- **Sign-in protection.** Repeated failed sign-ins lock the source address out for fifteen minutes, and admin and viewer access can each be limited to an IP allowlist.
- **Admin controls.** Admin sign-in can require a TOTP code, and admin actions are written to an audit log.
- **Agent authentication.** Agents authenticate to the server with a shared secret on every request.

## Notes

- Demo copy for portfolio use: the school name, hostnames, IP and MAC addresses, users and rooms shown in the screenshots are fictional (addresses come from documentation ranges).
- The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
