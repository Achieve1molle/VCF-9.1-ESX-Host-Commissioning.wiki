# VCF 9.1 ESX Host Validation and JSON Generator Wiki

# VCF 9.1 ESXi Readiness and JSON Generator Wiki

## Overview

`VCF91-ESX-Validation-JSON-Generator-v1.7-Enhanced-IPv6-Diagnostics.ps1` prepares standalone ESXi hosts for VCF 9.1 commissioning. The PowerShell 7 WPF utility combines readiness validation, optional remediation, evidence collection, Excel reporting, bulk commission JSON generation, and ZIP diagnostic bundling.

Version 1.7 strengthens IPv6 handling by requiring persistent-state verification instead of assuming an issued command succeeded. The workflow now records method-level results and per-host JSON evidence that can be included in customer log bundles.

## Solution architecture

```mermaid
flowchart LR
    classDef user fill:#EEF3FF,stroke:#163F8C,stroke-width:2px,color:#102B5B
    classDef app fill:#E7F7F8,stroke:#087C89,stroke-width:2px,color:#064C52
    classDef worker fill:#F3ECFA,stroke:#71358F,stroke-width:2px,color:#4A1F60
    classDef esxi fill:#FFF7DD,stroke:#9B7200,stroke-width:2px,color:#5C4300
    classDef output fill:#FFF0E2,stroke:#D96500,stroke-width:2px,color:#8A3A00
    classDef safe fill:#E9F7EA,stroke:#237A2D,stroke-width:2px,color:#15511C

    A[Administrator]:::user -->|Launches PowerShell 7 STA utility| B[WPF Controller]:::app
    C[Manual host rows or target CSV]:::user -->|Hosts and desired configuration| B
    B -->|Creates 3 to 5 isolated processes| D[Parallel Host Workers]:::worker
    D <-->|PowerCLI HTTPS 443| E[ESXi Hosts]:::esxi
    D <-->|Posh-SSH TCP 22| E
    D -->|Summary and detailed evidence| F[Shared Run Log]:::output
    D -->|IPv6 and exception evidence| G[Debug Artifacts]:::output
    B --> H[Excel Readiness Report]:::output
    B --> I[VCF Commission JSON]:::output
    F --> J[Diagnostic ZIP Bundle]:::output
    G --> J
    H --> J
    I --> J
    E -->|SSH disabled and reboot requested| K[Post-Reboot Validation]:::safe
```

## Detailed wire workflow

```mermaid
sequenceDiagram
    autonumber
    actor Administrator
    participant Controller as WPF Controller
    participant Worker as Per-Host Worker
    participant PowerCLI as ESXi PowerCLI API
    participant SSH as ESXi Shell
    participant Evidence as Log and JSON Evidence
    participant Output as Report and ZIP Bundle

    Administrator->>Controller: Load or enter ESXi targets
    Administrator->>Controller: Enter DNS, search domain, and NTP values
    Administrator->>Controller: Select parallel count and remediation options
    Controller->>Controller: Validate required fields and modules

    loop Each target within the 3 to 5 worker throttle
        Controller->>Worker: Start isolated PowerShell 7 process
        Worker->>PowerCLI: Connect to host on HTTPS 443
        Worker->>PowerCLI: Discover VMHost and management interface
        Worker->>PowerCLI: Start SSH when required

        Worker->>SSH: Set hostname, FQDN, domain, and DNS
        Worker->>SSH: Verify host identity and DNS state
        Worker->>SSH: Test DNS queries from ESXi
        Worker->>PowerCLI: Configure NTP servers and service
        Worker->>SSH: Verify NTP peer selection and time drift
        Worker->>PowerCLI: Inspect vSAN ownership and disk state

        alt Certificate does not match lowercase FQDN
            Worker->>SSH: Run generate-certificates
            Worker->>Evidence: Record reboot-required certificate remediation
        else Certificate already matches
            Worker->>Evidence: Record certificate pass
        end

        Worker->>SSH: Capture IPv6 persistent state before change
        alt Apply remediation enabled
            Worker->>PowerCLI: Set Net.IPv6Enabled to 0
            Worker->>SSH: Run both ESXCLI IPv6 disable paths
            SSH-->>Worker: Return individual command output and return codes
            Worker->>SSH: Re-query persistent IPv6 state
            alt Persistent disabled state verified
                Worker->>Evidence: Write Remediated result and IPv6 JSON artifact
            else Persistent disabled state not verified
                Worker->>Evidence: Write Fail result and diagnostic JSON artifact
            end
        else Apply remediation disabled
            Worker->>Evidence: Report current IPv6 validation state
        end

        opt Clean vSAN residue selected
            Worker->>PowerCLI: Protect mounted and system devices
            Worker->>PowerCLI: Remove safe residual ownership
            Worker->>PowerCLI: Clear safe disk partition tables
            Worker->>PowerCLI: Rescan and verify storage
        end

        Worker->>PowerCLI: Disable SSH service and policy
        Worker->>PowerCLI: Request host reboot
        Worker-->>Controller: Return summary and detail rows
    end

    Controller->>Output: Export Hosts and Details worksheets
    opt Commission JSON requested
        Controller->>Output: Export bulk commission host JSON
    end
    Controller->>Output: Compress run directory into diagnostic ZIP
    Output-->>Administrator: Readiness report and evidence bundle
    Administrator->>Controller: Re-run after reboot for final-state verification
```

## Major components

### WPF controller

The controller provides:

- Prerequisite status.
- Desired ESXi configuration fields.
- Host target grid.
- Parallel worker selection.
- Remediation and vSAN cleanup controls.
- Live shared-log display.
- Results grid.
- SDDC Manager Network Pool and commission JSON generation.

### Parallel worker model

Each target host executes in a separate hidden PowerShell 7 process. The controller enforces a throttle of 3, 4, or 5 active workers. Worker input and output are exchanged through CLIXML files in the timestamped run directory.

This design isolates host processing and allows long-running DNS, NTP, SSH, and storage operations to proceed concurrently.

### Shared logging and artifacts

Workers write timestamped entries to a shared log. The WPF controller tails the log and appends new entries to the UI.

Version 1.7 adds structured JSON artifacts for:

- IPv6 before and after state.
- PowerCLI IPv6 remediation result.
- ESXCLI command return codes.
- Raw command output.
- Persistent-state verification.
- Exceptions and PowerShell context.

## Prerequisites

### Software

- Windows interactive session capable of running WPF.
- PowerShell 7 or later.
- `VCF.PowerCLI`.
- `ImportExcel`.
- `Posh-SSH`.

### Connectivity

- TCP 443 from the automation host to each ESXi host.
- TCP 22 while SSH validation and remediation are active.
- DNS access from each ESXi host to the desired DNS servers.
- NTP access from each ESXi host to the desired NTP servers.
- TCP 443 to SDDC Manager when Network Pool inventory is loaded.

### Permissions

The supplied ESXi account must be able to:

- Connect through the vSphere API.
- Start and stop SSH.
- Modify host networking and advanced settings.
- Configure NTP.
- Regenerate certificates.
- Query and, when explicitly selected, modify storage state.
- Reboot the host.

## Installation and launch

1. Place the script in a controlled working directory.
2. Open PowerShell 7.
3. Run:

```powershell
Set-Location C:\Script

pwsh -NoProfile -ExecutionPolicy Bypass -File `
    .\VCF91-ESX-Validation-JSON-Generator-v1.7-Enhanced-IPv6-Diagnostics.ps1
```

4. Use the prerequisite controls if required modules are missing.
5. Enter desired DNS, search-domain, and NTP values.
6. Add hosts manually or load a target CSV.
7. Select the parallel worker count.
8. Leave `Apply remediation` selected for initial preparation.
9. Leave `Clean vSAN residue` cleared unless destructive cleanup is explicitly required.
10. Select **Run Readiness**.

## Target CSV schema

```csv
TargetHost,Username,Password,DnsServers,SearchDomains,NtpServers
pod01esx12.corp.example.com,root,ExamplePassword,192.0.2.10;192.0.2.11,corp.example.com,time1.example.com;time2.example.com
```

Only valid host rows are processed. Blank host values are ignored. Blank usernames default to `root`.

## Validation detail

### Hostname, FQDN, DNS, and domain

The script sets the short hostname, lowercase FQDN, primary domain, DNS servers, and search suffix. PowerCLI is attempted first, with ESXi shell commands used for fallback and confirmation.

The verification stage records:

- Current and desired short hostname.
- Current and desired FQDN.
- Current and desired DNS servers.
- Current and desired domain.
- DNS list comparison result.
- Functional DNS query result.

### DNS forward and reverse validation

The automation host resolves the ESXi FQDN to one or more A records and attempts PTR resolution for each returned address. At least one PTR must match the lowercase FQDN.

The ESXi host independently queries the desired DNS servers. At least one successful query is required.

### NTP configuration and synchronization

The script:

- Compares desired and configured NTP servers.
- Replaces the configured list when required.
- Enables NTP.
- Sets the service policy to start automatically.
- Retries synchronization checks up to 10 times.
- Restarts NTP when synchronization has not occurred by attempt 5.
- Records host UTC time and time drift.

### Certificate validation

Certificate names are compared to the required lowercase FQDN. When remediation is enabled and no match is found, the host runs:

```text
/sbin/generate-certificates
```

The host reboot reloads the regenerated certificate.

### IPv6 state machine

```mermaid
stateDiagram-v2
    [*] --> CollectBeforeState
    CollectBeforeState --> ValidationOnly: Remediation disabled
    CollectBeforeState --> PowerCLISet: Remediation enabled
    PowerCLISet --> ESXCLINetworkSet
    ESXCLINetworkSet --> ESXCLIAdvancedSet
    ESXCLIAdvancedSet --> CollectAfterState
    CollectAfterState --> Remediated: Persistent value equals 0 or false
    CollectAfterState --> Failed: Persistent disabled state not verified
    ValidationOnly --> Passed: IPv6 persistent state disabled
    ValidationOnly --> Failed: IPv6 persistent state enabled
    Remediated --> RebootRequired
    RebootRequired --> PostRebootRerun
    Passed --> [*]
    Failed --> DiagnosticReview
    DiagnosticReview --> [*]
    PostRebootRerun --> [*]
```

#### Why v1.7 changed

Earlier behavior issued both ESXCLI commands with shell success suppression and then returned `Remediated`. A command could therefore fail while the workflow continued. Version 1.7 captures individual return codes and requires persistent-state verification before declaring remediation successful.

#### IPv6 artifact interpretation

Review these fields in the host artifact:

- `Before.IntValue`
- `Before.GlobalValue`
- `PowerCLI.Success`
- `PowerCLI.Message`
- `ESXCLI.NetworkIpSetRC`
- `ESXCLI.AdvancedSetRC`
- `ESXCLI.Output`
- `After.IntValue`
- `After.GlobalValue`
- `After.VerifiedDisabled`
- `RebootRequired`

A successful persistent change normally shows `After.IntValue` as `0` or `After.GlobalValue` as `false`.

### vSAN readiness

With cleanup disabled, the script runs `vdq` and queries the ESXCLI vSAN storage inventory. Validation fails when meaningful ownership is present or no eligible raw data disk is detected.

Expected ESXi boot and system-disk ineligibility is not considered a failure.

### Guarded cleanup

Guarded cleanup protects mounted VMFS extents, active core-dump devices, ESXi system devices, and non-local disks. Remaining candidate disks can have residual vSAN ownership removed and partition tables cleared.

> **Warning:** This is a destructive workflow. Validate every target host and disk outside the script before enabling cleanup.

## Results and reports

### Hosts worksheet

Provides a per-host summary for:

- Hostname, DNS, and domain set operation.
- Hostname, DNS, and domain verification.
- Forward and reverse DNS.
- DNS reachability.
- NTP configuration.
- NTP synchronization.
- Time drift.
- vSAN readiness.
- Certificate.
- ESXi version.
- IPv6.
- Overall result.

### Details worksheet

Contains one row per host and validation check, including the status and supporting detail.

### Status model

- `Pass`: Current state satisfies the requirement.
- `Remediated`: Persistent configuration was changed and verified.
- `N/A`: The operation was not required or remediation was disabled.
- `Fail`: Validation or remediation did not meet the required state.

## Output directory

```text
VCF91-Validation-Json-Run-YYYYMMDD-HHMMSS\
├── ValidationJson-YYYYMMDD-HHMMSS.log
├── VCF91-ESX-Validation-YYYYMMDD-HHMMSS.xlsx
├── validation-targets.csv
├── example-validation-targets.csv
├── bulk-commission-hosts-YYYYMMDD-HHMMSS.json
└── Debug-Artifacts\
    ├── ####-timestamp-IPV6-host-remediation.json
    └── ####-timestamp-EXCEPTION-context.json
```

The run folder is compressed into a sibling ZIP file after readiness processing.

## Commission JSON workflow

```mermaid
flowchart LR
    classDef form fill:#EEF3FF,stroke:#163F8C,stroke-width:2px,color:#102B5B
    classDef api fill:#E8F7F8,stroke:#087C89,stroke-width:2px,color:#064C52
    classDef validate fill:#F4ECFA,stroke:#71358F,stroke-width:2px,color:#4A1F60
    classDef output fill:#FFF0E2,stroke:#D96500,stroke-width:2px,color:#8A3A00

    A[Enter SDDC Manager<br/>FQDN and credentials]:::form --> B[Request access token]:::api
    B --> C[Retrieve Network Pools]:::api
    C --> D[Select Network Pool<br/>and storage type]:::validate
    D --> E[Combine selected settings<br/>with target host rows]:::validate
    E --> F[Generate bulk commission JSON]:::output
    F --> G[Protect file because<br/>passwords are plaintext]:::output
```

## Diagnostic collection workflow

```mermaid
flowchart TB
    classDef source fill:#EAF2FF,stroke:#1456B8,stroke-width:2px,color:#0B2C63
    classDef evidence fill:#F4ECFA,stroke:#71358F,stroke-width:2px,color:#4A1F60
    classDef bundle fill:#FFF0E2,stroke:#D96500,stroke-width:2px,color:#8A3A00
    classDef review fill:#EAF7EA,stroke:#237A2D,stroke-width:2px,color:#15511C

    A[Parallel host workers]:::source --> B[Timestamped shared log]:::evidence
    A --> C[Per-host IPv6 JSON]:::evidence
    A --> D[Exception JSON]:::evidence
    E[Controller]:::source --> F[Excel readiness report]:::evidence
    E --> G[Commission JSON]:::evidence
    B --> H[Run directory]:::bundle
    C --> H
    D --> H
    F --> H
    G --> H
    H --> I[Diagnostic ZIP bundle]:::bundle
    I --> J[Customer or engineering review]:::review
```

## Troubleshooting

### Only some hosts disable IPv6

1. Open each affected host's IPv6 JSON artifact.
2. Compare the PowerCLI result across successful and failed hosts.
3. Compare both ESXCLI return codes.
4. Compare the `After` persistent-state fields.
5. Confirm the host received and completed the reboot request.
6. Re-run readiness after reboot.
7. Provide the ZIP bundle when escalation is required.

### IPv6 reports `Fail`

A `Fail` result is deliberate when the persistent disabled state cannot be verified. Review command output and return codes rather than manually assuming the command was accepted.

### Certificate reports `Remediated`

Certificate generation completed, but the new certificate requires the reboot to become active. Re-run readiness after reboot.

### NTP synchronization fails

- Confirm routing and firewall access to the NTP servers.
- Review peer-selection output in the Details worksheet.
- Confirm that the host time is close enough for synchronization.
- Review the shared log for retries and the service restart at attempt 5.

### vSAN reports no eligible disk

- Confirm expected data disks are visible and local.
- Confirm the disks are not partitioned or claimed.
- Review `vdq` output in the Details worksheet.
- Do not select cleanup until disk identity and data disposition are independently confirmed.

### Worker returned no result

Review:

- Main log.
- Exception artifacts.
- Worker CLIXML handling.
- Available disk space in the output location.
- Endpoint protection events that might block hidden worker processes or temporary files.

## Security considerations

- Passwords are held in memory while the application is open.
- Saved target CSV files contain ESXi passwords in plaintext.
- Commission JSON contains host passwords in plaintext.
- Logs and artifacts can contain hostnames, IP addresses, certificate data, storage identifiers, and detailed command output.
- Restrict the run directory and ZIP bundle through NTFS permissions.
- Remove or securely archive sensitive artifacts after troubleshooting.

## Operational validation checklist

### Before execution

- [ ] PowerShell 7 is installed.
- [ ] The session is running on Windows with WPF support.
- [ ] `VCF.PowerCLI`, `ImportExcel`, and `Posh-SSH` are available.
- [ ] TCP 443 and TCP 22 connectivity has been validated.
- [ ] DNS and NTP values are correct.
- [ ] Host credentials have the required permissions.
- [ ] Target hosts are approved for remediation and reboot.
- [ ] `Clean vSAN residue` is cleared unless destructive cleanup is authorized.

### After execution

- [ ] Every expected host appears in the report.
- [ ] Failed checks were reviewed in the Details worksheet.
- [ ] IPv6 artifacts were reviewed for any affected hosts.
- [ ] SSH was disabled.
- [ ] Reboot completion was confirmed.
- [ ] Readiness was re-run after reboot.
- [ ] Diagnostic ZIP was retained for failed runs.
- [ ] Plaintext CSV and JSON files were protected or removed.

## Release history

### v1.7 Enhanced IPv6 Diagnostics

- Requires verified persistent IPv6 disable state.
- Adds PowerCLI and dual ESXCLI remediation paths.
- Captures return codes and command output.
- Adds per-host IPv6 evidence and structured exceptions.
- Creates a consolidated diagnostic ZIP bundle.

### v1.6

- Corrected false vSAN ownership detection caused by blank ESXCLI objects.
- Recognized eligible raw disks while ignoring expected system-disk ineligibility.
- Preserved parallel processing, reporting, guarded cleanup, SSH shutdown, and reboot behavior.

## Safety statement

The utility performs active host remediation when enabled. Certificate regeneration, network changes, service changes, reboot, and storage cleanup can affect host availability. Residual-disk cleanup can permanently erase data. Validate the workflow in a controlled environment and follow organizational change-control and security requirements before production execution.
