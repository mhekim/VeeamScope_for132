# VeeamScope – Veeam Backup & Replication 13.2 (BETA)

> **BETA SOFTWARE – EXPERIMENTAL CODE**
>
> This version of VeeamScope is intended for evaluation with **Veeam Backup & Replication (VBR) 13.2**.
> The code is provided as a beta build and has not been declared production-ready. Features, API mappings,
> reports and collected values may change. Validate all results independently before relying on them.

## Overview

VeeamScope is a PowerShell-based backup infrastructure assessment tool. It connects to a Veeam Backup &
Replication server through the Veeam REST API, collects available configuration and operational information,
and presents the results in a local web dashboard.

The tool is designed to help administrators review backup infrastructure health, configuration, protection
coverage and selected security/compliance information in a consolidated view.

This repository's earlier VeeamScope release (Rev66) targets VBR 13.1 and REST API `1.3-rev2`.
The **13.2 beta** is a separate evaluation track intended for VBR 13.2 and its corresponding REST API.
Do not assume that the 13.1 release and the 13.2 beta are interchangeable.

## Beta status and compatibility

| Item | Details |
|---|---|
| Product | Veeam Backup & Replication |
| Target version | **13.2** |
| Release status | **BETA / Experimental** |
| Interface | Veeam REST API over HTTPS |
| Expected API generation | REST API `1.3-rev3` for VBR 13.2; confirm against the installed build |
| Script language | PowerShell |
| Dashboard | Local web interface |
| Production use | **Not recommended** |

Compatibility with individual VBR 13.2 builds, API response schemas and optional infrastructure components
must be verified during beta testing. A successful connection does not by itself prove that every collected
field is accurate.

## Main capabilities

The VeeamScope dashboard is intended to consolidate information available through the REST API, including:

- Backup server and infrastructure inventory
- Backup jobs, job configuration and schedules
- Job sessions and operational status
- Backups, restore points and protected workloads
- Managed servers
- Backup repositories and scale-out backup repositories
- Backup proxies
- WAN accelerators, when configured and exposed by the API
- Replication information
- License information
- Selected security and compliance information

The exact pages and fields available may differ in this beta build. Some sections may be incomplete or display
**Not available** where the API does not expose the required information.

## Safety and design principles

The project is intended to follow these principles. Verify the implementation in the beta script before use:

| Principle | Description |
|---|---|
| Read-only collection | Data collection should use read-only API operations. |
| REST API only | The tool is designed to communicate with VBR through its REST API. |
| No infrastructure changes | It should not create, modify, start, stop or delete Veeam configuration or jobs. |
| Credentials | Credentials should be held only for the active session and not written to reports or logs. |
| Local dashboard | The dashboard is intended to listen on the local computer. |
| Sensitive data | Exported reports and logs should be reviewed before sharing. |

**Important:** Treat these as design goals, not a security certification. Review the script and test it in a
non-production environment before connecting it to a production backup server.

## Requirements

| Component | Requirement |
|---|---|
| Veeam server | Veeam Backup & Replication **13.2** |
| REST API | The API version supplied with the installed VBR 13.2 build; expected generation: `1.3-rev3` |
| Network | HTTPS access to the VBR REST API, normally TCP port `9419` |
| PowerShell | Windows PowerShell 5.1 or PowerShell 7, subject to beta script testing |
| Account | A Veeam account with permissions required for the data being collected |
| Browser | A modern browser for the local dashboard |
| Test environment | A lab or non-production VBR 13.2 environment is strongly recommended |

Some security-related information may require elevated Veeam permissions. Use the least-privileged account that
provides the required read access, and do not assume that every page is available to a read-only role.

## How to run

1. Download or clone the repository.
2. Review the PowerShell script before execution.
3. Run it from a computer that can reach the VBR server on TCP port `9419`.
4. Follow the prompts presented by the script to provide the VBR server connection details.
5. Open the local dashboard URL displayed by the script.

Example PowerShell invocation (use the actual beta script filename from the repository):

```powershell
.\VeeamScope_revXX_for_vbr13.2_BETA.ps1
```

If the local execution policy prevents the script from running, follow your organisation's PowerShell security
policy. Do not change the machine-wide execution policy solely to run an unreviewed beta script.

If the script supports a custom listener port, use the parameter documented in its help or source code. Do not
assume that parameters from the VBR 13.1 release are unchanged in the 13.2 beta.

## Beta testing guidance

When testing, record the following information with each issue:

- VBR version and full build number
- REST API version reported by the VBR server
- PowerShell version
- Windows version of the computer running VeeamScope
- Veeam role assigned to the account
- The dashboard page or export affected
- Expected result and actual result
- Relevant sanitized log output

Test both common and optional configurations where available, including standard repositories, scale-out
repositories, proxies, WAN accelerators, replication and Linux-based Veeam deployments.

Do not include passwords, authentication tokens, private keys, customer data or other secrets in bug reports.

## Known limitations and beta caveats

- API endpoints, response fields and enum values may differ between VBR 13.1 and 13.2.
- Some dashboard sections may be incomplete, unavailable or incorrectly mapped.
- Optional components may not appear when they are not configured or are not exposed by the API.
- Collected values and report formatting may change between beta revisions.
- Performance and behaviour in large environments may not yet be fully validated.
- Results should be cross-checked against the Veeam console and other authoritative sources.

The VBR 13.1 Rev66 release documented limitations for information not exposed by REST API `1.3-rev2`,
including tape infrastructure, CDP policies, and CPU/memory metrics for infrastructure servers. The 13.2 beta
must be assessed independently; do not assume those limitations have changed unless verified against the
13.2 API and implementation.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Cannot connect to VBR | Confirm the REST API service is running and TCP port `9419` is reachable. |
| Authentication fails | Check the username, password, account status and assigned Veeam role. |
| A dashboard section is empty | Confirm the feature is configured and that the account/API exposes the required data. |
| Values appear incorrect | Compare them with the Veeam console and capture sanitized API/log evidence. |
| Local dashboard does not open | Check the local listener port and whether another process is using it. |
| Export fails | Retry with a supported browser and include the sanitized error details in the beta report. |

## Version history

| Version | Target | Status | Notes |
|---|---|---|---|
| Rev66 | VBR 13.1 / REST API `1.3-rev2` | Previous release | Repository baseline for the 13.1 release. |
| 13.2 beta | VBR 13.2 / expected REST API `1.3-rev3` | **BETA** | Experimental compatibility track. Validate API mappings and results against the installed VBR build. |

## Disclaimer

VeeamScope 13.2 beta is provided for testing and evaluation purposes only. It is not an official Veeam product
and is not supported or endorsed by Veeam Software unless explicitly stated otherwise by the project owner.

The software is provided **as is**, without guarantees that the collected information is complete, accurate or
suitable for a particular purpose. The user is responsible for reviewing the code, validating results, protecting
credentials and deciding whether and where to run it.

**Do not use beta output as the sole basis for backup, recovery, security, compliance or production decisions.**
Always verify important findings independently.

## Project

Repository: https://github.com/mhekim/VeeamScope_for131

For beta feedback, open an issue in the repository and include the environment details and sanitized diagnostic
information listed in the Beta testing guidance section.
