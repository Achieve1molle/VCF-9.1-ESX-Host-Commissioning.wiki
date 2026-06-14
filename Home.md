Welcome to the VCF9-Host-Validation wiki!

## VCF 9.1 ESX Host Validation and JSON Generator Wiki

### Current Release

**Documented script:** VCF91-ESX-Validation-JSON-Generator-v1.1.ps1  
**Documentation baseline:** v1.0 production behavior

This wiki documents the current behavior for using the WPF-based automation utility to validate, remediate, report on, and generate JSON for VCF 9.1 ESX host commissioning readiness.

### Author
Michael Molle

### Quick Start

- Launch `VCF91-ESX-Validation-JSON-Generator-v1.0.ps1` on a Windows automation host.
- Confirm prerequisite status.
- Enter DNS servers, NTP servers, and Search domains.
- Add ESX host rows or load a CSV.
- Leave **Apply remediation** checked for first-run host preparation.
- Click **Run Readiness**.
- Review the Results tab, log, and Excel report.
- Allow hosts to reboot.
- Re-run validation if post-reboot confirmation is required.
- Use the JSON Generator tab to connect to SDDC Manager and generate the host commission JSON.

### Current Design Summary

- The script connects directly to each ESX host with PowerCLI.
- The script uses SSH for ESX shell-level remediation and validation.
- SSH is started for the workflow and disabled at the end.
- A timestamped run folder is created for logs, reports, CSV files, and JSON output.
- DNS, NTP, certificate, IPv6, vSAN, ESX version, and time drift checks are recorded in an Excel report.
- Hostname/DNS/domain set and verify results are separated for clearer troubleshooting.
- IPv6 is enforced disabled when remediation is enabled, and the report notes that reboot is required.
- SDDC Manager is used only to retrieve Network Pool inventory and generate the host commission JSON.
- The UI uses a dark theme with Validation, Results, JSON Generator, and Log sections.

### UI Layout

#### Prerequisites

Shows:

- PowerShell version.
- VMware PowerCLI module status.
- ImportExcel module status.
- Posh-SSH module status.
- Recheck button.
- Install buttons for required modules.

#### Desired ESX Configuration

Fields:

- DNS servers.
- Search domains.
- NTP servers.

Options:

- Apply remediation.
- Clean vSAN residue.

#### Validation Tab

Columns:

- Host FQDN.
- User Name.
- Password.

Buttons:

- Run Readiness.
- Add Host.
- Remove Selected.
- Load CSV.
- Save CSV.
- Download Example CSV.

#### Results Tab

Displays host-level summary records from the current run.

#### JSON Generator Tab

Fields and controls:

- SDDC Manager FQDN.
- User.
- Password.
- Network Pool Name.
- Storage Type.
- Connect.
- Generate JSON.

#### Log

Displays timestamped runtime messages and writes the same events to the run log file.

### Validation CSV Requirements

Expected columns:

```csv
TargetHost,Username,Password
pod01esx12.corp.example.com,root,VMware1!
pod01esx13.corp.example.com,root,VMware1!
```

#### Column Definitions

<table>
<tr><th>Column</th><th>Behavior</th></tr>
<tr><td>TargetHost</td><td>ESX host FQDN. The value is normalized to lowercase for validation and certificate checks.</td></tr>
<tr><td>Username</td><td>ESX user name. Defaults to root if blank.</td></tr>
<tr><td>Password</td><td>ESX password used for PowerCLI and SSH connections.</td></tr>
</table>

### Mermaid Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin / Operator
    participant Host as Automation Host (PowerShell WPF)
    participant ESX as ESX Host
    participant DNS as DNS Servers
    participant NTP as NTP Servers
    participant SDDC as SDDC Manager API
    participant Out as Run Output Folder

    Admin->>Host: Launch v40 script
    Host->>Out: Create VCF91-Validation-Json-Run timestamped folder
    Host->>Out: Create ValidationJson log file
    Host->>Host: Check prerequisites and local tool certificate
    Host-->>Admin: Display dark-theme WPF UI

    Admin->>Host: Enter DNS, NTP, and search domain desired state
    Admin->>Host: Add hosts or load validation CSV
    Admin->>Host: Click Run Readiness

    loop For each host row
        Host->>ESX: Test HTTPS/443
        Host->>ESX: Connect-VIServer
        Host->>ESX: Start SSH service
        Host->>ESX: Set hostname, lowercase FQDN, domain, DNS, search suffix
        ESX-->>Host: Set result
        Host->>DNS: Resolve host FQDN forward and reverse
        DNS-->>Host: A and PTR results
        ESX->>DNS: Query configured DNS server for host FQDN
        DNS-->>ESX: DNS query result
        Host->>ESX: Verify hostname, FQDN, domain, DNS list or DNS functional success
        ESX-->>Host: Verification evidence
        Host->>ESX: Set NTP servers if needed
        Host->>ESX: Enable/start or restart NTP service
        ESX->>NTP: Sync with configured peers
        Host->>ESX: Check ntpq selected peer or reach value
        Host->>ESX: Compare ESX UTC time to automation host UTC time
        Host->>ESX: Check vSAN disk eligibility/residue
        alt Clean vSAN residue selected and confirmed
            Host->>ESX: Reset non-boot disks and remove vSAN membership
        end
        Host->>ESX: Read HTTPS certificate names
        alt Certificate does not include lowercase host FQDN
            Host->>ESX: Run /sbin/generate-certificates
        end
        Host->>ESX: Check ESX version
        Host->>ESX: Enforce IPv6 disabled when remediation is enabled
        Host->>ESX: Disable SSH
        Host->>ESX: Send reboot request
        ESX--xHost: Management connection may drop during reboot acknowledgement
        Host->>Out: Append host summary and detail results
    end

    Host->>Out: Export VCF91-ESX-Validation report workbook
    Host-->>Admin: Show results in UI

    opt Bulk commission JSON generation
        Admin->>Host: Enter SDDC Manager credentials
        Host->>SDDC: POST /v1/tokens
        SDDC-->>Host: Token
        Host->>SDDC: GET /v1/network-pools
        SDDC-->>Host: Network Pool inventory
        Host-->>Admin: Populate Network Pool dropdown
        Admin->>Host: Select Network Pool and Storage Type
        Admin->>Host: Click Generate JSON
        Host->>Out: Write bulk-commission-hosts JSON file
    end
```

### Readiness Logic

#### Hostname / DNS / Domain Set

For each ESX host, the set step applies:

- short hostname.
- lowercase FQDN.
- DNS domain.
- DNS servers.
- DNS search suffix.

The script uses PowerCLI first and ESX shell fallback/confirmation.

#### Hostname / DNS / Domain Verify

The verify step checks:

- reported short hostname.
- reported FQDN when available.
- reported domain.
- DNS server list when parseable.
- DNS functional query from the ESX host.

If the DNS server list is blank but the ESX host successfully resolves its FQDN through the configured DNS server, verification can pass with a detail note.

#### DNS Forward / Reverse

The automation host validates the ESX FQDN forward and PTR records. The PTR must match the lowercase FQDN.

#### DNS Reachability

The ESX host queries configured DNS servers. The check passes if at least one configured DNS server resolves the host FQDN.

#### NTP Config

The script compares desired and current NTP servers, applies desired NTP servers when needed, and ensures the NTP service is running.

#### NTP Sync

The script checks `ntpq -pn`. The sync check passes when a selected peer is present or when a peer shows valid reach. The script retries up to 10 times and restarts NTP after attempt 5 when needed.

#### Time Drift

The script captures:

- ScriptTimeUTC.
- HostTimeUTC.
- HostReportedUTC.
- DriftSeconds.
- AbsoluteDriftSeconds.

This is useful for validating NTP behavior when peer selection is slow or ambiguous.

#### vSAN

The script runs vSAN disk checks and treats **Eligible for use by VSAN** as a pass.

If **Clean vSAN residue** is selected, the script prompts for confirmation and then resets non-boot disks.

#### Certificate

The certificate check requires the lowercase ESX FQDN in the certificate DNS name/SAN list.

If the certificate does not match and remediation is enabled, the script runs:

```bash
/sbin/generate-certificates
```

The mandatory reboot reloads management services.

#### IPv6

v40 always enforces IPv6 disabled when **Apply remediation** is checked.

The script gathers evidence using:

```bash
esxcli network ip get
esxcli network ip settings global list
esxcli network ip interface ipv6 address list
esxcli system settings advanced list -o /Net/IPv6Enabled
```

The script applies:

```bash
esxcli network ip set --ipv6-enabled=false
esxcli system settings advanced set -o /Net/IPv6Enabled -i 0
```

The result is reported as `Remediated` because ESXi requires a reboot before DCUI and the management stack show final disabled state.

### JSON Generator Logic

The JSON Generator tab connects to SDDC Manager using:

```text
POST /v1/tokens
GET  /v1/network-pools
```

The selected Network Pool Name is written to the JSON.

For **vSAN OSA**, the UI value maps to:

```json
"storageType": "VSAN"
```

### Output Directory Model

Each run creates a timestamped directory under the current launch path.

Example:

```text
C:\Script\VCF91-Validation-Json-Run-20260614-164624
```

Typical files:

```text
ValidationJson-20260614-164624.log
VCF91-ESX-Validation-20260614-165220.xlsx
validation-targets.csv
example-validation-targets.csv
bulk-commission-hosts-20260614-165252.json
```

### Excel Report Fields

#### Hosts Worksheet

<table>
<tr><th>Field</th><th>Description</th></tr>
<tr><td>Host</td><td>Host FQDN.</td></tr>
<tr><td>FQDN</td><td>Lowercase FQDN used by the workflow.</td></tr>
<tr><td>HostnameDNSDomainSet</td><td>Result of set/remediation action.</td></tr>
<tr><td>HostnameDNSDomainVerify</td><td>Result of verification action.</td></tr>
<tr><td>DNSForwardReverse</td><td>Forward and reverse DNS result.</td></tr>
<tr><td>DNSReachability</td><td>ESX-to-DNS query result.</td></tr>
<tr><td>NTPConfig</td><td>NTP server/service result.</td></tr>
<tr><td>NTPSync</td><td>NTP sync/reach result.</td></tr>
<tr><td>TimeDrift</td><td>Time drift check result.</td></tr>
<tr><td>TimeDriftSeconds</td><td>Signed ESX minus automation host UTC drift.</td></tr>
<tr><td>vSAN</td><td>vSAN readiness or cleanup result.</td></tr>
<tr><td>Certificate</td><td>Certificate validation/remediation result.</td></tr>
<tr><td>ESXVersion</td><td>ESX version result.</td></tr>
<tr><td>IPv6</td><td>IPv6 enforcement result.</td></tr>
<tr><td>Overall</td><td>Overall host readiness status.</td></tr>
</table>

#### Details Worksheet

The Details worksheet contains one row per host per readiness check, including raw evidence and command output where useful.

### Result Values

<table>
<tr><th>Value</th><th>Meaning</th></tr>
<tr><td>Pass</td><td>Desired state is already present or validation succeeded.</td></tr>
<tr><td>Remediated</td><td>Desired state was applied or requested successfully.</td></tr>
<tr><td>N/A</td><td>Action was not required or remediation was disabled.</td></tr>
<tr><td>Fail</td><td>Action or validation failed. Review the Details worksheet and log.</td></tr>
</table>

### Rerun Behavior

The tool is safe to rerun after hosts reboot. Rerun behavior is useful for:

- confirming IPv6 disabled state after reboot.
- confirming regenerated certificate is loaded by host management services.
- confirming NTP peer state after time has stabilized.
- confirming DNS and hostname settings after management restart.

### Troubleshooting

#### IPv6 reports Remediated

This means the script requested/enforced IPv6 disabled. Reboot is required before the DCUI final state changes.

#### Reboot logs a warning

A direct ESX reboot can drop management before PowerCLI receives a clean response. This is expected and does not necessarily mean the reboot failed.

#### DNS list is blank but DNS verify passes

The script could not parse DNS server list output from ESX, but DNS functional query succeeded. This is accepted and noted in the detail row.

#### Certificate Generation is Remediated

The host certificate did not initially contain the lowercase FQDN. The script ran `/sbin/generate-certificates`. Reboot reloads management services.

#### NTP Sync fails

Check firewall/connectivity from ESX to NTP servers, DNS resolution of NTP names, and the NTP Sync detail row. The detail row includes `ntpq -pn` output.

#### PowerCLI DNS set warning appears

The script falls back to ESX shell remediation and verification when PowerCLI network calls fail or time out.

#### vSAN cleanup must be handled carefully

The cleanup option is destructive for non-boot disks. Only use it when the disk reset is intended.

### Release Notes — v40 Documentation Baseline

- Restored production dark UI styling.
- Added separate hostname/DNS/domain set and verify fields.
- Added DNS functional fallback for blank ESX DNS list parsing.
- Added SSH retry wrapper for ESX shell commands.
- Added time drift reporting.
- Refined NTP sync pass logic to include selected peer or reachable peer.
- Enforced lowercase FQDN certificate validation.
- Added certificate regeneration workflow.
- Enforced IPv6 disabled when remediation is enabled.
- Marked IPv6 disable as Remediated / reboot required.
- Preserved final SSH disable and reboot behavior.
- Preserved SDDC Manager-only Network Pool inventory and JSON generation.

### Security Notes

- Host passwords are used for the session and should be protected.
- Saved validation CSV files can contain passwords; store them securely.
- Generated bulk commission JSON contains host passwords and must be protected.
- Logs and reports may contain infrastructure names, IP addresses, certificate subject/SAN information, and DNS/NTP details.

### Disclaimer

Validate this workflow in a controlled environment before using it in production. Confirm host selection, destructive cleanup options, and reboot timing before running readiness remediation.

