Welcome to the VCF9-Host-Validation wiki!

# VCF9 ESXi Readiness – Single‑page Wiki

This page offers deeper, *how‑to* detail for **VCF9-ESXi-Readiness-r6i3.ps1**: setup, UI tour, rule formats, and troubleshooting in one place.

---

## 1) Environment setup
### OS & shells
- **Windows only** (relies on WPF/WinForms UI)
- **PowerShell 7+** is required

### Modules
From the UI you can click **Install PowerCLI** / **Install ImportExcel**. If you prefer the console:

Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module VMware.PowerCLI -Scope CurrentUser -Force -AllowClobber -AcceptLicense
Install-Module ImportExcel -Scope CurrentUser -Force   # optional

### Optional reference files
Place any of these next to the script or in your chosen run folder:
- `bcg_cpu.json`, `bcg_io.json`, `bcg_ssd.json` → enables BCG checks
- `all.json` → offline vSAN HCL indicator for the Prereqs panel

---

## BCG JSON & Supported Hardware
These JSON files enable Broadcom Compatibility Guide (BCG) checks. Place them next to the script or in your run folder:
- `bcg_cpu.json` – CPU compatibility rules
- `bcg_io.json` – NIC/HBA compatibility rules
- `bcg_ssd.json` – vSAN SSD compatibility rules
- `bcg_optic.json` – Optics inventory (optional)

| Category | Supported Models |
|---|---|
| **CPU Models** | Intel Xeon 6 6747P, Intel Xeon Gold 6330, Intel Xeon Gold 6526Y, Intel Xeon Silver 4314 |
| **NIC / HBA Devices** | 88SE9230 PCIe SATA 6Gb/s Controller, Broadcom 5720 Dual Port 1GbE LOM, Broadcom 57504 Quad Port 10/25GbE SFP28 OCP 3.0, HBA355i, ISP2812 Fibre Channel Controller, Intel E810-XXV Dual Port 10/25GbE SFP28 Adapter PCIe Low Profile, Intel E810-XXV Dual Port 10/25GbE SFP28 OCP NIC 3.0, Lewisburg SATA AHCI Controller, PERC H755 |
| **vSAN SSDs** | 3.2TB Enterprise NVMe Mixed Use AG Drive U.2 Gen4, 3.84TB Data Center NVMe Read Intensive AG Drive E3s Gen5 |


<img width="1536" height="1024" alt="Designer" src="https://github.com/user-attachments/assets/da8ea72c-0052-45e3-92bf-893203842ad8" />

---

## 2) Launch & UI tour
Start the tool:

pwsh -File .\\VCF9-ESXi-Readiness-r6i3.ps1

### Prerequisites panel
Shows the status of: PowerShell, PowerCLI, ImportExcel, OpenSSH client, vSAN HCL JSON.
- **Install** buttons help you get PowerCLI/ImportExcel from PSGallery.
- **Enable Broadcom Compatibility Guide (BCG) checks** toggles use of `bcg_*.json`.
- **Use offline vSAN HCL (all.json)** only affects the status indicator; it’s not required to run checks.
- **Check for vSAN residue** adds the residue test to the run.

### ESXi Targets grid
- Manage rows or **Load/Save Targets** CSV.
- The **Target ESXi Version** drop‑down feeds the BCG evaluation (rules list their supported versions).
- Passwords are entered via a masked control and used only in‑memory.

### Results & Log
- **Per‑host Results** renders every check result as `Host / Check / Status / Detail`.
- **Log** mirrors events to a timestamped file in the run folder and supports **Open Log**.

### Actions
- Choose an output folder (**Browse**, defaults to your working directory).
- **Test Connection** validates PowerCLI auth.
- **Run Readiness** executes all checks in parallel across targets.
- **Cancel** stops all in‑flight jobs.
- **Open Last Excel** opens the most recent workbook if `ImportExcel` is installed.

---

## 3) What each check does
### 3.1 NTP servers & startup policy
- `Get-VMHostNtpServer` and the `ntpd` service policy (expects **on/automatic**). Missing NTP or wrong policy → **Fail**.

### 3.2 Server certificate
- TCP connect to **443**, perform TLS handshake, read **CN** and **SAN**. The host is **Pass** if:
  1) Entered host equals CN, **or**
  2) Entered host is present in SAN, **or**
  3) A SAN wildcard like `*.domain` covers the host’s domain.
- This is informational; PowerCLI connectivity is configured to ignore invalid certs, but the report highlights mismatches.

### 3.3 vSAN residue (optional)
- Runs `esxcli vsan storage list` and parses text for typical leftover claim/partition hints. If found → **Fail** with guidance to wipe or reclaim disks before VCF bring‑up.

### 3.4 Broadcom Compatibility Guide (optional)
#### Rule resolution order
- **CPU**: normalize ESXi‑reported CPU description → try `match` (substring), then **optional** `regex` on the raw string.
- **IO**: try `match` on device model → otherwise attempt PCI **VID/DID** match. If a rule also defines `driver.name` and a `min` version, the installed VIB version must be **>= min**.
- **SSD**: match `IsSsd=true` devices by model via `match`.

#### Version comparison
The script compares version numbers by numeric segments (`216.0.50` vs `216.0.49`), not by plain string order.

#### Sample rule snippets
**CPU**
{ "match": "Xeon Gold 6330", "esxi": ["9.0.1.0", "8.0 U3"] }

**IO**
{ "class": "NIC", "match": "Intel X710", "driver": {"name": "i40en", "min": "2.24.13"}, "esxi": ["8.0 U3"] }

**SSD**
{ "match": "Samsung PM1735", "esxi": ["9.0.0.1", "9.0.1.0"] }

---

## 4) Targets CSV details
Accepted headers: `TargetHost, Username, [Password], [Port]`. Missing `Port` defaults to **443**. You can always edit passwords in the UI without saving them back to disk.

---

## 5) Output files explained
- **PerHostRows.csv** – canonical export of all checks across all hosts
- **VCF9-ESXi-Readiness-<timestamp>.xlsx** – Excel workbook (when ImportExcel present)
  - `HostRows` – full dataset
  - `Neighbors` – only CDP/LLDP rows to quickly map cabling
- **Readiness-<timestamp>.log** – verbose log with timestamps

---

## 6) Best practices & notes
- Treat the BCG JSON files as **environment‑specific** helpers; always validate against the official HCL/BCG for production decisions.
- If you use FQDNs for targets, ensure forward & reverse DNS resolve correctly; this helps the certificate check.
- Run from a **privileged** workstation that can reach hosts on TCP/443.

---

## 7) Troubleshooting (quick reference)
| Symptom | Likely cause | Fix |
|---|---|---|
| *WPF assembly load failed* | Running on non‑Windows or PS < 7 | Use **Windows** + **PowerShell 7+** |
| *PowerCLI not found* | Module missing | Use **Install PowerCLI** or `Install-Module VMware.PowerCLI` |
| *Excel export failed* | ImportExcel missing | Install **ImportExcel** or use CSV |
| *Connect‑VIServer fails* | Network/creds/certs | Verify 443 access, credentials; cert mismatch is reported but doesn’t block connection |
| *BCG = Unknown* | No matching rule | Add/update the relevant `bcg_*.json` rule |

---

## 8) FAQ
**Q: Where do I put the `bcg_*.json` files?**  
A: Either alongside the script or in the selected run/output folder—both locations are discovered at runtime.

**Q: Can I run headless?**  
A: This release is UI‑driven and does not expose CLI switches. You can still automate by preparing a Targets CSV and launching the script.

**Q: Does the tool change host configuration?**  
A: No. It performs **read‑only** queries and service state inspections.

**Q: What about clusters/vCenter?**  
A: Targets are **stand‑alone ESXi** hosts. You can add multiple hosts; checks run in parallel.

---

## 9) Roadmap ideas
- Optional checks: DNS/NTP reachability, syslog target, lockdown/SSH policy, TPM & Secure Boot, VCG details
- Export to JSON
- Signed builds

---

## 10) License & contributions
Add a LICENSE file (e.g., MIT) and feel free to open PRs with enhancements. When contributing BCG rules, include:
- Device model or PCI VID/DID
- Driver name and minimum version (if applicable)
- Supported ESXi versions you validated

---

## 11) Version history
- **r6i3**: Prereqs panel restored, ESXi target picker in toolbar, CPU BCG normalization + optional regex, per‑vmnic neighbor capture with dedicated worksheet, removed temp signing files, visual fixes (checkbox foreground)

---

## Architecture
The script flow:
- Reads Targets CSV and optional JSON rule files
- Connects to ESXi hosts via PowerCLI
- Runs checks: NTP, Certificate, vSAN residue, BCG (CPU, IO, SSD)
- Aggregates results and writes CSV/Excel and log files



