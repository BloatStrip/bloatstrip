<div align="center">
  <img src="assets/readme_header.png" alt="BloatStrip v2.0.0 — Local Noise-to-Signal Compiler" width="100%" />

  <br />

  [![Platform](https://img.shields.io/badge/Platform-Windows_x64_(PE32%2B)-1e293b?style=flat-square&labelColor=0a0a0a)](#)
  [![Architecture](https://img.shields.io/badge/Engine-Rust_%2B_Rayon_AVX2_%2B_DirectX_12-1e293b?style=flat-square&labelColor=0a0a0a)](https://bloatstrip.com/benchmarks)
  [![Runtime_Sockets](https://img.shields.io/badge/Shipped_Binaries-0_Sockets_(winhttp%2Fwininet_Absent)-065f46?style=flat-square&labelColor=0a0a0a)](https://bloatstrip.com/audit)
  [![Microsoft_WDSI](https://img.shields.io/badge/Microsoft_WDSI-4%2F4_Whitelisted-065f46?style=flat-square&labelColor=0a0a0a)](https://bloatstrip.com/verify)
  [![Kaspersky_OpenTIP](https://img.shields.io/badge/Kaspersky_OpenTIP-100%25_Safe-065f46?style=flat-square&labelColor=0a0a0a)](https://bloatstrip.com/verify)

  **[Official Portal](https://bloatstrip.com)** · **[Benchmarks](https://bloatstrip.com/benchmarks)** · **[Air-Gap Audit](https://bloatstrip.com/audit)** · **[DirectX 12 GUI](https://bloatstrip.com/gui)** · **[Verify Checksums](https://bloatstrip.com/verify)** · **[SHA256SUMS.txt](https://bloatstrip.com/SHA256SUMS.txt)** · **[Custom Builds](https://bloatstrip.com/custom)**
</div>

---

## 01 // EXECUTIVE OVERVIEW

Exporting multi-year prompt history from **Google Takeout (`MyActivity.json`)**, **Anthropic Claude (`conversations.json`)**, or **OpenAI ChatGPT (`conversations.json`)** produces monolithic 1 GB – 10 GB+ JSON payloads. For litigation teams, security researchers, clinical analysts, and R&D engineers, these dumps are massive unredacted liabilities containing proprietary source code, M&A strategy, attorney-client privilege, clinical PHI, and infrastructure credentials.

Uploading multi-gigabyte exports to third-party web converters is an immediate data sovereignty breach. Parsing them locally with standard interpreters fails at scale (`Node/V8` crashes at the 4 GB heap ceiling; `Python json.loads` balloons to `14.2 GB` RAM), while locked-down enterprise Windows endpoints block Python/WSL installations and Administrator UAC prompts.

**BloatStrip v2.0.0** is an air-gapped, native Windows x64 (`PE32+`) Noise-to-Signal Compiler built in bare-metal **Rust + Rayon AVX2 + DirectX 12 (`egui`)**:

- **4.63 GB/s in ~64 MB Flat RSS:** A bounded `1 MiB` `serde_json` `SeqAccess` streaming visitor processes `8.42 GB` in `1.82 seconds` (`8.42 / 1.82 = 4.63 GB/s`) without constructing an in-memory DOM AST.
- **91.4% Wrapper & DAG Bloat Stripped:** Strips escaped HTML DOM strings (`safeHtmlItem`), prunes dead regeneration branches from cyclic/branched conversation DAGs (`parent_message_uuid` / `mapping` trees), and outputs clean, chronological `U:` / `M:` Markdown shards.
- **Two Separate Security Boundaries (0 Sockets in Shipped Binaries):**
  1. **Browser Provisioning (One-Time License Minting):** Run `activator.exe` offline on the target workstation to read its 64-hex Motherboard UUID, submit your License ID + UUID via **any web browser** to `https://bloatstrip.com/activate` (via `2A. OPEN ACTIVATION PORTAL` shell URL handoff or `2B. COPY INTRANET PORTAL LINK` for air-gapped transfer) to mint an Ed25519-signed `license.sig`, and transfer `license.sig` to the workstation.
  2. **Shipped Binaries (Strict Zero-Egress Runtime):** `bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`, and all `BloatStrip-*-Setup.exe` installers compile with **zero HTTP/TLS client crates**, have **`winhttp.dll` and `wininet.dll` physically absent from their PE32+ Import Address Tables**, and open **zero sockets** across installation, offline Ed25519 signature verification, and export compilation.
- **User-Space Install & Instant Memory Zeroize:** Installs directly to `%LOCALAPPDATA%\Programs\BloatStrip\<Engine>\` (`Gemini Engine`, `Claude Engine`, `OpenAI Engine`) with **zero UAC elevation**, featuring a synchronous DirectX 12 panic switch that halts worker threads and overwrites memory buffers via `zeroize`.

---

## 02 // SURGICAL DISSECTION: RAW JSON BLOAT VS. PURE `U:` / `M:` SIGNAL

<div align="center">
  <img src="assets/benchmark_side_by_side.png" alt="Raw Takeout Bloat vs. Dissected Markdown Signal" width="100%" />
</div>

| Input Vector (`91.4%` Wrapper & Metadata Overhead) | Dissected Output (`100%` Chronological Context Signal) |
| :--- | :--- |
| Escaped HTML DOM wrappers (`<div class="markdown-main-panel">...`), orphaned regeneration branches, tool-call trace noise, and deeply nested UUID dictionaries (`mapping` / `parent_message_uuid`). | Deterministic, chronological **`U:` (User)** and **`M:` (Model)** Markdown shards ready for **Obsidian**, **Notion**, e-discovery review, or local **RAG / QLoRA fine-tuning pipelines**. |

---

## 03 // PRODUCT MATRIX: THREE DEDICATED SCHEMA ENGINES

Each LLM provider serializes history into a fundamentally different data structure. BloatStrip compiles three dedicated, branch-free state machines (available individually or unlocked together via the unified **`APEX-BUNDLE`**):

| SKU | Target Export Schema | Core Extraction & Pruning Mechanics |
| :--- | :--- | :--- |
| **Engine 01 // Gemini** | Google Takeout<br>`MyActivity.json` / `.jsonl` | Strips escaped `safeHtmlItem` HTML DOM trees, isolates prompt/response pairs, and reconstructs Canvas & branched activity threads. |
| **Engine 02 // Anthropic** | Claude Export<br>`conversations.json` / `.jsonl` | Traverses `chat_messages` arrays, resolves active-branch `parent_message_uuid` chains, and filters non-text content blocks. |
| **Engine 03 // OpenAI** | ChatGPT Export<br>`conversations.json` | Linearizes cyclic/branched `mapping` node dictionaries from root to active leaf while stripping hidden system/tool trace bloat. |

---

## 04 // ZERO-BROWSER DIRECTX 12 GUI & DROPZONE WORKFLOW

<div align="center">
  <img src="assets/gui.png" alt="BloatStrip v2.0.0 DirectX 12 GUI" width="100%" />
  <br /><br />
  <img src="assets/dropzone.gif" alt="BloatStrip Dropzone Streaming Execution" width="100%" />
</div>

- **0% Chromium / 0% Electron / 0% WebView2:** Rendered natively via pure Rust `egui` + `eframe` over `wgpu` (**DirectX 12**). Cold boots in `< 2 ms` at `< 25 MB` idle RAM.
- **Deterministic 3-Stage Pipeline:** Drop multi-GB `.json` or `.jsonl` exports into `DROPZONE/` $\rightarrow$ parallel AVX2 Rayon workers stream and prune in bounded `1 MiB` ring buffers $\rightarrow$ clean `.md` shards emit directly into `REDUCED/`.
- **Hardware Panic Switch (`INSTANT ZEROIZE`):** Synchronously terminates active Rayon worker threads and zeroes heap/stack buffers via volatile `zeroize` overwrites.

---

## 05 // EMPIRICAL BENCHMARK TELEMETRY

<div align="center">
  <img src="assets/telemetry_benchmark_table.png" alt="AVX2 Parallel Extraction vs. Legacy Interpreters" width="100%" />
</div>

Benchmark executed on an `8.42 GB` unindexed Google Takeout `.json` corpus (`Windows 11 x64`, Intel Core i9-13900K, 64 GB DDR5, Samsung 990 PRO NVMe Gen4):

| Parser / Runtime Architecture | Input Payload | Peak Memory (RSS) | Execution Time | Sustained Throughput (`size / time`) | Execution Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BloatStrip v2.0.0 (`Rust + Rayon AVX2`)** | **`8.42 GB`** | **`~64 MB` ($O(1)$)** | **`1.82 s`** | **`4.63 GB/s`** | **Deterministic `U:` / `M:` Markdown** |
| `C / jq 1.7` (Streaming Parser) | `8.42 GB` | `8.8 GB` (Heap Bloat) | `34.10 s` | `0.25 GB/s` | Leaves raw HTML & unpruned DAG branches |
| `Python 3.12` (`json.loads` / CPython) | `8.42 GB` | `14.2 GB` (RAM Thrash) | `87.40 s` | `0.10 GB/s` | Extreme object-heap amplification |
| `Node.js 22` (`V8 JSON.parse` Heap) | `8.42 GB` | `FATAL: Out of Memory` | `CRASH (>4GB limit)` | `0.00 GB/s` | Fatal V8 heap limit OOM termination |

Full methodology and memory telemetry: **[https://bloatstrip.com/benchmarks](https://bloatstrip.com/benchmarks)**

---

## 06 // TECHNICAL SPECIFICATIONS

- **Target OS & Binary Format:** Windows 10 / 11 x64 (`PE32+` native executables, user-space `%LOCALAPPDATA%\Programs\BloatStrip\<Engine>\` installation across `Gemini Engine`, `Claude Engine`, and `OpenAI Engine`; zero UAC/Admin elevation required).
- **Streaming Memory Model:** `1 MiB` bounded `serde_json` `SeqAccess` / `MapAccess` lexer; zero full-DOM allocation (`~64 MB` peak RSS regardless of input file size).
- **Parallelism & SIMD:** `Rayon` work-stealing threadpool + `AVX2` vectorized string/HTML scanning.
- **Graphics Backend:** Pure Rust `egui` / `eframe` over `wgpu` (**DirectX 12**); `< 2 ms` cold boot, `< 25 MB` idle RSS.
- **Network Egress & Binary Isolation:** Strictly **0 sockets opened** across all shipped executables (`bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`, and `BloatStrip-*-Setup.exe`)—zero HTTP/TLS client crates linked, `winhttp.dll` and `wininet.dll` physically absent from PE32+ Import Address Tables. One-time Ed25519 `license.sig` minting occurs exclusively in the user's web browser at `https://bloatstrip.com/activate`, and `activator.exe` verifies `license.sig` strictly offline via `ed25519-dalek`. See [SECURITY.md](SECURITY.md) for the full boundary specification.

---

## 07 // INDEPENDENT AIR-GAP, AV & SHA-256 VERIFICATION

<div align="center">
  <img src="assets/antivirus_consensus_table.png" alt="Multi-Engine Antivirus & SHA-256 Consensus Matrix" width="100%" />
</div>

Every shipped executable is audited across **Microsoft Defender WDSI (`4/4` Whitelisted)**, **Kaspersky OpenTIP (`100% Safe`)**, **VirSCAN (`49/49`)**, and **VirusTotal (`66/70` — 0 Tier-1 flags across Microsoft, Kaspersky, Bitdefender, Sophos, and ESET)**. Occasional detections on 1–4 low-tier generic heuristic engines reflect unsigned, statically linked Rust/LZ4 self-extracting PE binaries rather than malicious behavior.

Machine-readable manifest synced with `/verify`: **[https://bloatstrip.com/SHA256SUMS.txt](https://bloatstrip.com/SHA256SUMS.txt)**

### 1. Audit PE32+ Import Address Table (`Zero winhttp.dll / wininet.dll`)
```powershell
dumpbin /imports "$env:LOCALAPPDATA\Programs\BloatStrip\Gemini Engine\bloatstrip.exe" | Select-String -Pattern "winhttp|wininet"
```
> *Note: `ws2_32.dll` appears in the PE import table as a standard Rust `std`/MinGW CRT baseline import; zero WinHTTP/WinINet DLLs are linked and zero sockets are opened at runtime (verifiable via Sysinternals `Procmon` / Windows `pktmon`).*

Full PE header, Sysinternals `Procmon` (split `TCP`/`UDP` rules), Windows `pktmon`, and PowerShell socket audit procedures: **[https://bloatstrip.com/audit](https://bloatstrip.com/audit)** · **[SECURITY.md](SECURITY.md)**

### 2. Verify Canonical SHA-256 Checksums Locally
```powershell
# Verify downloaded installer(s) in current folder:
Get-FileHash -Algorithm SHA256 .\BloatStrip-*-Setup.exe

# Verify installed engine binaries under %LOCALAPPDATA%\Programs\BloatStrip\<Engine>\:
Get-ChildItem "$env:LOCALAPPDATA\Programs\BloatStrip\*\*.exe" -ErrorAction SilentlyContinue | Get-FileHash -Algorithm SHA256 | Format-List
```

### Engine 01 — Gemini (`MyActivity.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `13,672,448 B` | `f61712a2705fb18e470d2cdab934b8b25cf3a9463d4eb8e5b05ed7c159b18fe4` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/30b89ae2-9ef7-4cae-b96b-b11df229afeb) · [Kaspersky](https://opentip.kaspersky.com/F61712A2705FB18E470D2CDAB934B8B25CF3A9463D4EB8E5B05ED7C159B18FE4/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/f61712a2705fb18e470d2cdab934b8b25cf3a9463d4eb8e5b05ed7c159b18fe4) · [VirusTotal](https://www.virustotal.com/gui/file/f61712a2705fb18e470d2cdab934b8b25cf3a9463d4eb8e5b05ed7c159b18fe4) |
| **`BloatStrip-Gemini-Setup.exe`** (`R2`) | `26,186,752 B` | `dcaf6c544ad8c8890a8c635b9381541f38b9f0d82fc1214de95262feb2611f7b` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/1b1fbac8-3a89-43df-9ab3-7c3853e78656) · [Kaspersky](https://opentip.kaspersky.com/DCAF6C544AD8C8890A8C635B9381541F38B9F0D82FC1214DE95262FEB2611F7B/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/dcaf6c544ad8c8890a8c635b9381541f38b9f0d82fc1214de95262feb2611f7b) · [VirusTotal](https://www.virustotal.com/gui/file/dcaf6c544ad8c8890a8c635b9381541f38b9f0d82fc1214de95262feb2611f7b) |
| **`activator.exe`** | `11,793,920 B` | `b2c3ef2a42d3e3d172f31c0f61344ba743617ff770c4c0c37fa00a1cae8133d7` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/dd51ffb8-848f-431e-b54e-432141fd9399) · [Kaspersky](https://opentip.kaspersky.com/B2C3EF2A42D3E3D172F31C0F61344BA743617FF770C4C0C37FA00A1CAE8133D7/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/b2c3ef2a42d3e3d172f31c0f61344ba743617ff770c4c0c37fa00a1cae8133d7) · [VirusTotal](https://www.virustotal.com/gui/file/b2c3ef2a42d3e3d172f31c0f61344ba743617ff770c4c0c37fa00a1cae8133d7) |
| **`bloatstrip-launcher.exe`** | `1,000,960 B` | `4f4e9d221d54a4a9e3f2d214fc3b1f372502bae6060a6fa18db21a65893879f1` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/936a25c5-7351-41b0-a106-5c72a19de38c) · [Kaspersky](https://opentip.kaspersky.com/4F4E9D221D54A4A9E3F2D214FC3B1F372502BAE6060A6FA18DB21A65893879F1/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/4f4e9d221d54a4a9e3f2d214fc3b1f372502bae6060a6fa18db21a65893879f1) · [VirusTotal](https://www.virustotal.com/gui/file/4f4e9d221d54a4a9e3f2d214fc3b1f372502bae6060a6fa18db21a65893879f1) |

### Engine 02 — Anthropic Claude (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `11,985,408 B` | `ce34a248e33d8c9f45fd59e3ae5cdff11af70724e52e8e71f09ccdcf06586957` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/bafa57ce-c9fb-4ee1-9fe6-f5adff84645c) · [Kaspersky](https://opentip.kaspersky.com/CE34A248E33D8C9F45FD59E3AE5CDFF11AF70724E52E8E71F09CCDCF06586957/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/ce34a248e33d8c9f45fd59e3ae5cdff11af70724e52e8e71f09ccdcf06586957) · [VirusTotal](https://www.virustotal.com/gui/file/ce34a248e33d8c9f45fd59e3ae5cdff11af70724e52e8e71f09ccdcf06586957) |
| **`BloatStrip-Anthropic-Setup.exe`** (`R2`) | `25,322,496 B` | `9c1e3136bc943802c40cd9f2a13d706f94720d447451c8432ca993f557b05166` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/298870fe-9c90-419c-8906-920248265574) · [Kaspersky](https://opentip.kaspersky.com/9C1E3136BC943802C40CD9F2A13D706F94720D447451C8432CA993F557B05166/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/9c1e3136bc943802c40cd9f2a13d706f94720d447451c8432ca993f557b05166) · [VirusTotal](https://www.virustotal.com/gui/file/9c1e3136bc943802c40cd9f2a13d706f94720d447451c8432ca993f557b05166) |
| **`activator.exe`** | `11,793,920 B` | `8c9acc7b38e228201af72456592ac350d07c999d2f71dd9427f904b8de7915dd` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/e3adfe46-64a2-4549-92f1-d8ce24fd891a) · [Kaspersky](https://opentip.kaspersky.com/8C9ACC7B38E228201AF72456592AC350D07C999D2F71DD9427F904B8DE7915DD/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/8c9acc7b38e228201af72456592ac350d07c999d2f71dd9427f904b8de7915dd) · [VirusTotal](https://www.virustotal.com/gui/file/8c9acc7b38e228201af72456592ac350d07c999d2f71dd9427f904b8de7915dd) |
| **`bloatstrip-launcher.exe`** | `1,000,960 B` | `ad6a4028bc652fc87f8030f5858b27dcb1fc2f05e694bcbfffa83add63e1f680` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/9523711c-2d19-4976-bee6-7bd33ee361ca) · [Kaspersky](https://opentip.kaspersky.com/AD6A4028BC652FC87F8030F5858B27DCB1FC2F05E694BCBFFFA83ADD63E1F680/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/ad6a4028bc652fc87f8030f5858b27dcb1fc2f05e694bcbfffa83add63e1f680) · [VirusTotal](https://www.virustotal.com/gui/file/ad6a4028bc652fc87f8030f5858b27dcb1fc2f05e694bcbfffa83add63e1f680) |

### Engine 03 — OpenAI ChatGPT (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `11,998,208 B` | `a84234242945e63e2bb0eb2747ba5cb5abeb93a1bfa9cabb7385bb7120fa980e` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/59cefbf1-0439-4ddb-82b5-c3e5e94165ee) · [Kaspersky](https://opentip.kaspersky.com/A84234242945E63E2BB0EB2747BA5CB5ABEB93A1BFA9CABB7385BB7120FA980E/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/a84234242945e63e2bb0eb2747ba5cb5abeb93a1bfa9cabb7385bb7120fa980e) · [VirusTotal](https://www.virustotal.com/gui/file/a84234242945e63e2bb0eb2747ba5cb5abeb93a1bfa9cabb7385bb7120fa980e) |
| **`BloatStrip-OpenAI-Setup.exe`** (`R2`) | `25,334,784 B` | `8b8ce51e43bc2907548e26ebae189e323e97b4b752bcb4167a09fa994d65cc87` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/1b1fbac8-3a89-43df-9ab3-7c3853e78656) · [Kaspersky](https://opentip.kaspersky.com/8B8CE51E43BC2907548E26EBAE189E323E97B4B752BCB4167A09FA994D65CC87/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/8b8ce51e43bc2907548e26ebae189e323e97b4b752bcb4167a09fa994d65cc87) · [VirusTotal](https://www.virustotal.com/gui/file/8b8ce51e43bc2907548e26ebae189e323e97b4b752bcb4167a09fa994d65cc87) |
| **`activator.exe`** | `11,793,920 B` | `c1c6f38d3f5eed23b403ed823546f9b9fe285920f388f2f8f3ebaefb6e6c9af3` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/dd51ffb8-848f-431e-b54e-432141fd9399) · [Kaspersky](https://opentip.kaspersky.com/C1C6F38D3F5EED23B403ED823546F9B9FE285920F388F2F8F3EBAEFB6E6C9AF3/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/c1c6f38d3f5eed23b403ed823546f9b9fe285920f388f2f8f3ebaefb6e6c9af3) · [VirusTotal](https://www.virustotal.com/gui/file/c1c6f38d3f5eed23b403ed823546f9b9fe285920f388f2f8f3ebaefb6e6c9af3) |
| **`bloatstrip-launcher.exe`** | `1,000,960 B` | `f058922ffeeb3e27b8ee1dc23b2cd6a4d073548c7b399b28038ff0749f0e8a9d` | [WDSI](https://www.microsoft.com/en-us/wdsi/submission/936a25c5-7351-41b0-a106-5c72a19de38c) · [Kaspersky](https://opentip.kaspersky.com/F058922FFEEB3E27B8EE1DC23B2CD6A4D073548C7B399B28038FF0749F0E8A9D/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/f058922ffeeb3e27b8ee1dc23b2cd6a4d073548c7b399b28038ff0749f0e8a9d) · [VirusTotal](https://www.virustotal.com/gui/file/f058922ffeeb3e27b8ee1dc23b2cd6a4d073548c7b399b28038ff0749f0e8a9d) |

---

## 08 // ENTERPRISE & CUSTOM AIR-GAPPED BUILDS

Need custom ingestion schemas (Slack/Teams compliance exports, CRM logs), automated legal/medical PII & PHI regex redaction, YAML/wikilink Obsidian vault sharding, or fixed-token RAG chunking (`Qdrant`, `Chroma`, `LlamaIndex`) compiled into a dedicated zero-socket Win32 binary?

- **Custom Architecture Specs:** [https://bloatstrip.com/custom](https://bloatstrip.com/custom)
- **Security & Disclosure Policy:** [SECURITY.md](SECURITY.md)
- **Engineering & Fulfillment Contact:** `forge@bloatstrip.com`

---

<div align="center">
  <sub>© 2026 BloatStrip. Engineered in bare-metal Rust for Zero-Trust Data Sovereignty.</sub>
</div>
