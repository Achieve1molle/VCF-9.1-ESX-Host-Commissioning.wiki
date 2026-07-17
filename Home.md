# VCF 9.1 ESX Host Validation and JSON Generator Wiki

Welcome to the project wiki for the WPF-based VCF 9.1 ESXi readiness, remediation, reporting, and bulk commission JSON utility.

## Current release

- **Release:** v1.6
- **Script:** `VCF91-ESX-Validation-JSON-Generator-v1.6-VCF.PowerCLI.ps1`
- **PowerCLI:** `VCF.PowerCLI`
- **Author:** Michael Molle

## Quick start

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\VCF91-ESX-Validation-JSON-Generator-v1.6-VCF.PowerCLI.ps1
```

1. Confirm prerequisites show **Found**.
2. Enter DNS, search domain, and NTP desired state.
3. Add hosts or load a validation CSV.
4. Select 3–5 parallel nodes; default is 4.
5. Keep **Apply remediation** selected for initial preparation.
6. Keep **Clean vSAN residue** cleared for brand-new/raw nodes.
7. Run readiness and monitor the live WPF log.
8. Review the Results tab and Excel workbook.
9. Allow each processed host to reboot.
10. Rerun after reboot when final-state confirmation is required.

## Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Operator
    participant UI as PowerShell 7 WPF UI
    participant Worker as Parallel pwsh Worker
    participant ESX as ESXi Host
    participant DNS as DNS
    participant NTP as NTP
    participant SDDC as SDDC Manager
    participant Out as Run Folder

    Admin->>UI: Launch v1.6
    UI->>UI: Create/trust code-signing certificate
    UI->>UI: Relaunch PowerShell 7 STA if required
    UI->>Out: Create run directory and log
    Admin->>UI: Load configuration and host rows
    Admin->>UI: Run 3-5 nodes in parallel
    loop Each host
        UI->>Worker: Start hidden isolated worker
        Worker->>ESX: Connect over HTTPS/443
        Worker->>ESX: Enable SSH
        Worker->>ESX: Configure and verify identity/DNS
        Worker->>DNS: Validate forward/reverse and queries
        Worker->>ESX: Configure and validate NTP
        Worker->>NTP: Verify synchronization
        Worker->>ESX: Measure UTC drift
        Worker->>ESX: Validate raw vSAN eligibility
        alt Cleanup selected and confirmed
            Worker->>ESX: Guarded OSA/ESA reclamation
        end
        Worker->>ESX: Validate/regenerate certificate
        Worker->>ESX: Validate version and enforce IPv6 disabled
        Worker->>ESX: Disable SSH
        Worker->>ESX: Send reboot request
        Worker->>Out: Append result and log evidence
        Out-->>UI: Stream live worker log entries
    end
    UI->>Out: Write Excel report
    opt Commission JSON
        UI->>SDDC: Authenticate and get Network Pools
        UI->>Out: Write bulk commission JSON
    end
```

## Prerequisites

The script requires Windows, PowerShell 7, WPF, `VCF.PowerCLI`, `Posh-SSH`, and preferably `ImportExcel`. Any install button installs all missing modules in-process under PowerShell 7. Windows PowerShell 5 is not launched, and `VMware.PowerCLI` is not installed.

## Self-signing and STA relaunch

Before relaunch, the script creates or reuses a Current User RSA/SHA-256 code-signing certificate, adds the certificate to Current User Trusted Publishers and Root, signs the script, and starts `pwsh` in STA mode when required.

## UI reference

### Prerequisites

- PowerShell version
- VCF PowerCLI
- ImportExcel
- Posh-SSH
- Recheck and install controls

### Desired ESX configuration

- DNS servers
- Search domains
- NTP servers
- Apply remediation
- Clean vSAN residue

### Validation tab

- Host FQDN
- User Name
- Masked Password
- Parallel nodes: 3, 4, or 5
- Run Readiness
- Add/Remove Host
- Load/Save CSV
- Download Example CSV

### Results, JSON Generator, and Log

The Results tab displays host summaries. The JSON Generator authenticates to SDDC Manager, loads Network Pools, and writes bulk commission JSON. The live log displays worker activity during execution and writes the same events to disk.

## CSV format

```csv
TargetHost,Username,Password,DnsServers,SearchDomains,NtpServers
pod01esx12.corp.example.com,root,ExamplePassword,192.0.2.10;192.0.2.11,corp.example.com,time1.example.com;time2.example.com
```

Save and Load include DNS, domain, and NTP configuration. Saving displays an explicit warning because ESXi passwords are written in plaintext.

## Readiness logic

### Identity and DNS

The script sets the short hostname, lowercase FQDN, domain, DNS servers, and search suffix. It separately verifies reported identity and accepts functional DNS query success if the ESXi DNS list cannot be parsed.

The automation host verifies A and PTR records. Each ESXi host also queries the configured DNS server for its FQDN.

### NTP

Desired and current server lists are normalized and compared. The service is enabled and started, synchronization is retried up to 10 times, and the service is restarted after attempt 5 when no selected or reachable peer is found.

### Time drift

The report captures automation UTC, ESXi UTC, signed drift, and absolute drift.

### Certificate

The certificate must contain the lowercase host FQDN. When required and remediation is enabled, the script runs:

```bash
/sbin/generate-certificates
```

The final reboot reloads management services.

### IPv6

With remediation selected, the script requests IPv6 disable. The result is `Remediated` because reboot is required for the final management and DCUI state.

## vSAN behavior

### Validation only

When cleanup is cleared, the script:

- Runs `vdq -q -H`, falling back to `vdq -q`.
- Counts disks explicitly reported as eligible for vSAN or an eligible Storage Pool.
- Queries ESXCLI V2 for existing vSAN storage ownership.
- Ignores the expected partitioned ESXi boot/system device.
- Ignores blank ESXCLI result objects.

Ownership exists only when an entry has a non-empty device, vSAN UUID, disk-group UUID/name, display name, or a true mounted/used-by-host/CMMDS state.

### Guarded OSA/ESA cleanup

Cleanup runs only when selected and confirmed. It protects mounted VMFS, active coredump, boot, diagnostic, reserved, locker, and OSData devices; skips non-local disks; attempts ESXCLI V2 ownership removal; clears the partition table through `HostStorageSystem.UpdateDiskPartitions()`; rescans storage; and verifies with `vdq`.

The tool does not automate boot-option or out-of-band escalation for locked/read-only media.

## Parallel workers and live logging

Hosts run in isolated hidden PowerShell 7 processes. The UI tails the shared log approximately every 250 milliseconds, scrolls to the latest event, and remains responsive. Visible stages include worker start, connection, DNS, NTP, vSAN, certificate, IPv6, SSH shutdown, reboot request, and worker completion.

## Reboot behavior

Each successfully processed host has SSH disabled and receives:

```powershell
Restart-VMHost -VMHost $vmh -Force -Confirm:$false
```

A connection warning is expected when management drops. The tool does not wait for the host to return or perform automatic post-reboot validation.

## Outputs

```text
VCF91-Validation-Json-Run-YYYYMMDD-HHMMSS\
  ValidationJson-YYYYMMDD-HHMMSS.log
  VCF91-ESX-Validation-YYYYMMDD-HHMMSS.xlsx
  validation-targets.csv
  example-validation-targets.csv
  bulk-commission-hosts-YYYYMMDD-HHMMSS.json
```

The workbook contains a **Hosts** summary sheet and a **Details** evidence sheet.

## Result values

| Value | Meaning |
|---|---|
| `Pass` | Validation succeeded or desired state already exists. |
| `Remediated` | A desired change was successfully applied/requested. |
| `N/A` | The action was not required or remediation was disabled. |
| `Fail` | Validation or remediation failed; inspect Details and the log. |

## JSON Generator

```text
POST /v1/tokens
GET  /v1/network-pools
```

The generated JSON contains one host object per validation row and includes plaintext host passwords.

## Troubleshooting

### Brand-new hosts show vSAN Fail

Use v1.6 or later. v1.5 could mistake a blank ESXCLI object for ownership because formatted output contained property labels such as `VSANUUID` even when every value was empty. v1.6 inspects actual values and passes eligible raw data disks while ignoring the expected boot disk.

### UI shows only start and finish

Use v1.4 or later. The current release streams parallel worker log entries into the WPF pane during execution.

### IPv6 is Remediated

Reboot is required. Rerun after reboot if a final confirmation report is needed.

### DNS list is blank but verification passes

The ESXi query succeeded even though the inventory output was not parseable. The Details sheet records the functional fallback.

### Reboot warning

The host can drop management connectivity before PowerCLI receives acknowledgement. Confirm through the host management interface if necessary.

### vSAN cleanup fails

Review protected/skipped devices and `vdq` evidence. A locked/read-only disk can require a controlled reboot with vSAN modules disabled or an out-of-band sanitize procedure; those escalations are intentionally not automatic.

## Release history

### v1.6

- Fixed blank ESXCLI vSAN objects being mistaken for ownership.
- Counted eligible raw disks and ignored expected boot/system ineligibility.

### v1.4–v1.5

- Added live UI log streaming.
- Corrected initial raw-disk eligibility interpretation.

### v1.3

- Added guarded OSA/ESA reclamation.
- Added self-signing before PowerShell 7 STA relaunch.
- Added plaintext CSV password warning.

### v1.2

- Added masked password entry, DNS/domain/NTP CSV persistence, 3–5-node parallel processing, and in-process PowerShell 7 prerequisite installation using `VCF.PowerCLI`.

## Security

- Passwords are masked in the UI but held in process memory.
- Validation CSV and commission JSON contain plaintext passwords.
- Apply restrictive NTFS permissions to the run directory.
- Logs/reports can include infrastructure names, addresses, certificate data, and disk identifiers.

## Disclaimer

Test in a controlled environment. Confirm every target host, disk identity, remediation option, and reboot window. Destructive vSAN cleanup must only be used when the selected data disks are safe to erase.
