# VeeamScope for Veeam Backup & Replication 13.2

## Overview

VeeamScope is a PowerShell-based backup infrastructure assessment tool. It connects to a Veeam Backup &
Replication (VBR) server through the Veeam REST API, collects configuration and operational information, and
presents the results in a local web dashboard. The dashboard can export a standalone HTML snapshot, a PDF
health-check report and a PowerPoint report.

The tool helps administrators review backup infrastructure health, configuration, protection coverage and
security and compliance information in one place.

| Item | Details |
|---|---|
| Product | Veeam Backup & Replication **13.2** (Windows server or Linux appliance) |
| Interface | Veeam REST API over HTTPS, API version `1.3-rev3` |
| Script language | PowerShell |
| Dashboard | Local web interface (default `http://localhost:8088`) |
| Exports | HTML snapshot, PDF report, PowerPoint report, log file |

## Main capabilities

### Infrastructure
- Backup server, managed servers, backup proxies (VMware, Hyper-V, general-purpose, CDP) and WAN accelerators
- Backup repositories, scale-out backup repositories (SOBR), application backup (plug-in) repositories
- Repository access permissions, immutability and encryption settings
- Bottleneck indicators for proxies and repositories

### Jobs and protection
- Backup jobs, backup copy jobs, agent jobs and policies, file share and object storage jobs
- Application plug-in backup policies and jobs: Microsoft SQL Server, Oracle RMAN, SAP HANA, SAP on Oracle, IBM Db2, SAP MaxDB
- Job configuration (schedule, retention, guest processing, encryption) and session history, with sortable tables
- Backups, restore points, restore point health and protected workload counts
- Jobs and repositories grouped by resource tag

### Replication and Continuous Data Protection (CDP)
- Replicas and replica restore points
- Source and target proxies for VMware replication jobs, Hyper-V replication jobs and CDP policies
- A dedicated CDP page: CDP policies, CDP proxies (host, state, cache path and configured cache size), CDP replicas,
  short-term restore intervals, CDP replica restore points, cluster I/O filter status and CDP agent installs

### Security and compliance
- Malware detection settings with a plain-language description of each setting; protections that are turned off are shown in red
- Malware exclusions, trusted extensions, trusted paths and custom suspicious file masks
- Indicators of compromise (IoC) watch list with a "N of M watched" summary, search and a "show disabled only" filter
- Authorization (four-eyes) and approval events, shown as counts without user names
- Multi-factor authentication, encryption indicators, hardening settings and the Security & Compliance Analyzer result
- Health score and findings with recommendations

### Reports
- PDF and PowerPoint exports cover the same sections as the dashboard, including the malware detection settings,
  the CDP summary and the replication and CDP proxy table
- Log export with secrets removed

## Design principles

| Principle | Description |
|---|---|
| Read-only collection | Data is collected with REST API GET requests only. |
| REST API only | The tool does not use SSH or other tools to reach the backup server. |
| No infrastructure changes | The tool does not create, change, start, stop or delete jobs or configuration. |
| Credentials | Credentials are held only for the active session and are not written to reports or logs. |
| Local dashboard | The dashboard listens on the local computer. |
| Sensitive data | Review exported reports and logs before sharing them. |

## Requirements

| Component | Requirement |
|---|---|
| Veeam server | Veeam Backup & Replication 13.2 |
| REST API | `1.3-rev3` (sent in the `x-api-version` header) |
| Network | HTTPS access to the REST API, normally TCP port `9419` |
| PowerShell | Windows PowerShell 5.1 or PowerShell 7 |
| Account | A Veeam account with read access to the data you want to collect |
| Browser | A current browser for the dashboard and exports |

Some security information needs elevated Veeam permissions. Use the least-privileged account that gives the read
access you need.

## How to run

1. Download or clone the repository and review the script.
2. Run it from a computer that can reach the VBR server on TCP port `9419`:

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
   .\VeeamScope_rev79.ps1
   ```

   The first line allows scripts to run in the current PowerShell window only. It changes nothing permanent and is forgotten when you close the window. It is needed because Windows blocks downloaded `.ps1` files by default.

3. Open the local dashboard URL shown by the script (`http://localhost:8088` by default).
4. Enter the VBR address, port, user name and password, then select **Connect & Pull Data**.

If you prefer not to bypass the policy for the window, review the script and sign it or unblock it with `Unblock-File` according to your organisation's PowerShell policy.
machine-wide policy only to run an unreviewed script.

## What the REST API does not provide

Some information is not exposed by the REST API, so the dashboard shows "Not available" or a note instead:

- Whether four-eyes authorization is turned on (only the authorization events are available)
- Live CDP cache usage (only the configured cache size is returned)
- Tape infrastructure
- CPU and memory metrics for infrastructure servers

Settings for replication, CDP and application plug-in policies are shown from the fields VBR returns for each job.
Where VBR does not return a field, the dashboard says "Not returned".

## Troubleshooting

| Symptom | Checks |
|---|---|
| Cannot connect to VBR | Confirm the REST API service is running and TCP port `9419` is reachable. |
| Authentication fails | Check the user name, password, account status and assigned Veeam role. |
| A section is empty | Confirm the feature is configured and that the account and API expose the data. |
| A page shows an HTTP error note | Open the note; for example, a vCenter or ESXi host that is powered off causes a 500 error for its inventory. |
| Values look wrong | Compare them with the Veeam console and keep the log export for the issue report. |
| Dashboard does not open | Check the local listener port and whether another process is using it. |

When you report an issue, include the VBR build, the REST API version, the PowerShell version, the affected page or
export, the expected and actual result, and the log export. Do not include passwords, tokens or customer data.

## Version history

| Version | Target | Notes |
|---|---|---|
| Rev79 | VBR 13.2 / REST API `1.3-rev3` | CDP I/O filter call is retried once and a server-side error (HTTP 500) is explained in plain words, also in the PDF and PowerPoint, which now include the I/O filter table; replica switchover settings are no longer requested for CDP replicas (removes the 29 HTTP 404 entries). |
| Rev78 | VBR 13.2 / REST API `1.3-rev3` | Cleaner CDP page: tidy destination block, I/O filter table per cluster with installed version and update state, readable replica dates; CDP section in the PDF and PowerPoint split into policy and destination tables so nothing is cut off. |
| Rev77 | VBR 13.2 / REST API `1.3-rev3` | API applications (OAuth clients) with roles and secret expiry; central management certificate validity; findings for expired certificates and secrets; the deprecated authorization-events API is shown only when it still returns data. |
| Rev76 | VBR 13.2 / REST API `1.3-rev3` | Storage plug-in list (name, type, description); job-type safety net extended to the common backup, agent, cloud, Entra ID and storage job types, with rejected types recorded in the log. |
| Rev75 | VBR 13.2 / REST API `1.3-rev3` | CDP shown only on the CDP page with a clean destination, source and target proxy columns and proxy component state; full VBR user list with role and MFA; e-mail notification panel; automatic retries counted once per run with a Retry column; new findings (job e-mails off, stale analyzer run, agents needing upgrade); execution-policy instructions. |
| Rev74 | VBR 13.2 / REST API `1.3-rev3` | Source and target proxies for replication and CDP; resource-tag table; application plug-in jobs; CDP page with policies, proxies, replicas, restore points and intervals; malware detection view; table sorting fix. |

## Disclaimer

VeeamScope is not an official Veeam product and is not supported or endorsed by Veeam Software. It is provided
as is, without guarantees that the collected information is complete or accurate. Review the code, validate
important findings against the Veeam console and protect your credentials.

## Project

Repository: https://github.com/mhekim/VeeamScope_for131

## Feedback
Free and open source. If you make a change or improvement, I'd love to hear about it: please open an issue or pull request.
