# NetSight — Advanced Network Inventory Scanner

NetSight is an authorized Windows domain/private-network inventory application. It scans approved endpoints by IP, CIDR, IP range, or PC name and collects real hardware/software inventory using PowerShell, CIM/WMI, WinRM, registry reads, and Windows system APIs.

## Included

- React + TypeScript + Vite dashboard
- FastAPI backend
- SQLite scan history
- PC name / private IP / CIDR / IP-range targeting
- Windows hardware, OS, RAM, CPU, GPU, disk, network, and software inventory
- Verified / Partial / Failed status; missing fields are never fabricated
- Multi-sheet Excel export: Devices, Software, Disks, Network, Verification
- Private/public target validation and scan-size limits
- Automated backend tests and frontend production build

## Important accuracy note

No network inventory tool can guarantee 100% completeness on every device. Offline PCs, blocked WinRM, insufficient permissions, WMI corruption, firewall policy, and hardware drivers can hide fields. NetSight records only directly collected values and marks incomplete results as Partial or Failed rather than guessing.

## Run on Windows

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\setup-windows.ps1
.\scripts\run-dev.ps1
```

Open `http://127.0.0.1:5173`.

For real collection set:

```powershell
$env:SCANNER_PROVIDER="powershell"
```

Use only on systems you own or are explicitly authorized to administer.

## Validation completed

- Backend: 6 automated tests passed
- Mock integration scan: 5 devices stored successfully
- XLSX workbook generation passed
- Frontend production build passed
- Chromium UI interaction test passed with zero page/console errors

## Source package

The complete source archive is available from the ChatGPT delivery associated with this repository setup. Extract it, then push with Git after authenticating GitHub CLI:

```powershell
gh auth login
git init
git add .
git commit -m "Build authorized Windows network inventory scanner"
git branch -M main
git remote add origin https://github.com/nikhilsomvanshi60/advanced-network-scanner-.git
git push -u origin main --force
```

## License

MIT. Authorized administrative use only.
