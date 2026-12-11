# Security & Forensic Verification Policy

## 01 // Vulnerability & Antivirus False-Positive Reporting

- **Direct Security & Engineering Contact:** `forge@bloatstrip.com` · `bloatstrip@proton.me`
- **Response SLA:** Initial acknowledgment within **24 hours**; triage and remediation plan or AV vendor submission ticket within **72 hours**.
- **Scope:** Shipped Windows x64 (`PE32+`) release binaries (`BloatStrip-*-Setup.exe`, `bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`) and edge fulfillment infrastructure (`https://bloatstrip.com`). Please include the exact binary SHA-256 digest, Windows build version, and reproducible steps or AV engine name/signature string for false-positive reports.

---

## 02 // Security Boundary Model

BloatStrip enforces a strict separation between one-time browser provisioning and zero-egress local binary execution:

1. **Boundary 01 — One-Time Browser License Minting (Offline-Transferable):**
   - `activator.exe` reads the target workstation's 64-hex hardware fingerprint (Motherboard UUID + CPUID hash) strictly offline.
   - To mint an Ed25519-signed `license.sig`, the operator submits the 64-hex License ID and 64-hex hardware fingerprint via **any web browser** to the post-purchase activation portal (either by opening the URL in the local browser or copying the intranet portal URL to a separate internet-connected device for air-gapped transfer).
   - `activator.exe` itself contains **zero HTTP/TLS client crates** and initiates **zero outbound network connections**.
2. **Boundary 02 — Zero-Egress Runtime Binaries (Local Execution):**
   - All shipped executables (`bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`, and `BloatStrip-*-Setup.exe`) operate strictly offline across installation, Ed25519 signature verification (`ed25519-dalek`), and multi-GB JSON-to-Markdown compilation.
   - Zero sockets are opened, zero DNS lookups occur, and zero user export bytes or metadata leave local RAM/disk.
   - Pressing **TERMINATE ENGINE** in `bloatstrip.exe` synchronously halts active workers (`std::process::exit(0)`); sensitive license and regex buffers are wiped in-place via `zeroize` immediately after startup verification.

---

## 03 // PE32+ Import Disclosure & Independent Verification

All 12 shipped release binaries across the Gemini, Anthropic, and OpenAI engines omit Windows HTTP client libraries (`winhttp.dll` and `wininet.dll` are empirically absent from their PE32+ Import Address Tables).

> **Why `ws2_32.dll` appears in PE imports:** `ws2_32.dll` is linked by the baseline Rust `std` / MinGW CRT runtime on Windows x64 targets even when an executable imports zero networking crates and creates zero sockets. Runtime zero-egress is independently verifiable via the commands below.

### 1. PE32+ Import Audit (`dumpbin`)
```powershell
# Expected output: empty (zero winhttp.dll / wininet.dll imports)
dumpbin /imports "$env:LOCALAPPDATA\Programs\BloatStrip\Gemini Engine\bloatstrip.exe" | Select-String -Pattern "winhttp|wininet"
```
*(Substitute `Anthropic Engine` or `OpenAI Engine`, or inspect `activator.exe` / `bloatstrip-launcher.exe` / `BloatStrip-*-Setup.exe`.)*

### 2. Sysinternals Procmon Filter (`Ctrl+L` Before Running)
Configure four separate `Include` rules and enable **only** the **Show Network Activity** toolbar toggle (disable Registry, File System, and Process icons):
```text
Process Name   is           bloatstrip.exe   -> Include
Process Name   is           activator.exe    -> Include
Operation      begins with  TCP              -> Include
Operation      begins with  UDP              -> Include
# Expected output: 0 events captured during offline seal and export compilation.
```

### 3. Windows Built-In `pktmon` ETW Packet Capture (Admin PowerShell)
```powershell
pktmon start --capture --pkt-size 0
# Execute offline activator.exe / bloatstrip.exe workload, then stop and decode:
pktmon stop
pktmon etl2txt PktMon.etl --out PktMon.txt
# Expected output: 0 outbound TCP/UDP frames attributed to bloatstrip.exe or activator.exe.
```

### 4. PowerShell Live Socket Audit (Run During Execution)
```powershell
$procs = Get-Process bloatstrip, activator -ErrorAction SilentlyContinue
if ($procs) {
  Get-NetTCPConnection -ErrorAction SilentlyContinue | Where-Object { $procs.Id -contains $_.OwningProcess }
  Get-NetUDPEndpoint -ErrorAction SilentlyContinue | Where-Object { $procs.Id -contains $_.OwningProcess }
}
# Expected output: empty (0 listening ports, 0 outbound TCP/UDP sockets).
```

---

## 04 // Cryptographic Integrity & Antivirus Context

- **Canonical Verification Matrix:** [https://bloatstrip.com/verify](https://bloatstrip.com/verify)
- **Machine-Readable Checksum Manifest:** [https://bloatstrip.com/SHA256SUMS.txt](https://bloatstrip.com/SHA256SUMS.txt)
- **Air-Gap Verification Procedure:** [https://bloatstrip.com/audit](https://bloatstrip.com/audit)

Verify downloaded installers and installed binaries locally before execution:
```powershell
Get-FileHash -Algorithm SHA256 .\BloatStrip-*-Setup.exe
Get-ChildItem "$env:LOCALAPPDATA\Programs\BloatStrip\*\*.exe" -ErrorAction SilentlyContinue | Get-FileHash -Algorithm SHA256
```

**Threat-Intelligence Context (`VirusTotal 66 / 70`):** All Tier-1 enterprise vendors (Microsoft Defender / WDSI `4/4` whitelisted, Kaspersky OpenTIP, VirSCAN `49/49`, Bitdefender, Sophos, ESET) report **0 Tier-1 Detections**. Occasional detections from 1–4 low-tier generic heuristic engines are standard false positives triggered by unsigned, statically linked Rust/LZ4 self-extracting PE binaries.
