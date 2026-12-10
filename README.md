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
  1. **One-Time Browser License Minting (Offline-Transferable):** Run `activator.exe` strictly offline on the target workstation to read its 64-hex hardware fingerprint (Motherboard UUID + CPUID hash), submit your License ID + fingerprint via **any web browser** to the post-purchase activation portal (via `2A. OPEN ACTIVATION PORTAL` shell URL handoff or `2B. COPY INTRANET PORTAL LINK` for air-gapped transfer) to mint an Ed25519-signed `license.sig`, and transfer `license.sig` to the workstation.
  2. **Shipped Binaries (Strict Zero-Egress Runtime):** `bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`, and all `BloatStrip-*-Setup.exe` installers compile with **zero HTTP/TLS client crates**, have **`winhttp.dll` and `wininet.dll` physically absent from their PE32+ Import Address Tables**, and open **zero sockets** across installation, offline Ed25519 signature verification, and export compilation.
- **User-Space Install & Synchronous Process Halt:** Installs directly to `%LOCALAPPDATA%\Programs\BloatStrip\<Engine>\` (`Gemini Engine`, `Claude Engine`, `OpenAI Engine`) with **zero UAC elevation**, featuring a synchronous DirectX 12 `TERMINATE ENGINE` switch (`std::process::exit(0)`) halting active workers; sensitive license and regex buffers are wiped in-place via `zeroize` immediately after startup verification.

---

## 02 // SURGICAL DISSECTION: RAW JSON BLOAT VS. PURE `U:` / `M:` SIGNAL

<div align="center">
  <img src="assets/benchmark_side_by_side.png" alt="Raw Takeout Bloat vs. Dissected Markdown Signal" width="100%" />
</div>

---

## 03 // PRODUCT MATRIX: THREE DEDICATED SCHEMA ENGINES

Each LLM provider serializes history into a fundamentally different data structure. BloatStrip compiles three dedicated, branch-free state machines (available individually or unlocked together via the unified **`APEX-BUNDLE`**):

| SKU | Target Export Schema | Core Extraction & Pruning Mechanics |
| :--- | :--- | :--- |
| **Engine 01 // Gemini** | Google Takeout<br>`MyActivity.json` / `.jsonl` | Strips escaped `safeHtmlItem` HTML DOM trees, isolates prompt/response pairs, and reconstructs chronological threads grouped by URL hash. |
| **Engine 02 // Anthropic** | Claude Export<br>`conversations.json` / `.jsonl` | Traverses `chat_messages` arrays, resolves active-branch `parent_message_uuid` chains, and filters non-text content blocks. |
| **Engine 03 // OpenAI** | ChatGPT Export<br>`conversations.json` | Linearizes cyclic/branched `mapping` node dictionaries from root to active leaf while stripping hidden system/tool trace bloat. |

---

## 04 // ZERO-BROWSER DIRECTX 12 GUI & DROPZONE WORKFLOW

<div align="center">
  <img src="assets/gui.png" alt="BloatStrip v2.0.0 DirectX 12 GUI" width="100%" />
  <br /><br />
  <img src="assets/dropzone.gif" alt="BloatStrip Dropzone Streaming Execution" width="100%" />
</div>

- **0% Chromium / 0% Electron / 0% WebView2:** Rendered natively via pure Rust `egui` + `eframe` over `wgpu` (**DirectX 12**)—native Win32 startup with zero Chromium, Node, or V8 runtime overhead.
- **Deterministic 3-Stage Pipeline:** Drop multi-GB `.json` or `.jsonl` exports into `DROPZONE/` $\rightarrow$ parallel Rayon workers stream and prune in bounded `1 MiB` streaming buffers $\rightarrow$ clean `.md` shards emit directly into `REDUCED/`.
- **Synchronous Termination Switch (`TERMINATE ENGINE`):** Immediately halts active Rayon worker threads via synchronous process exit (`std::process::exit(0)`); sensitive license and regex buffers are wiped in-place via `zeroize` immediately after startup verification.

---

## 05 // EMPIRICAL BENCHMARK TELEMETRY

<div align="center">
  <img src="assets/telemetry_benchmark_table.png" alt="AVX2 Parallel Extraction vs. Legacy Interpreters" width="100%" />
</div>

Benchmark executed on an `8.42 GB` unindexed Google Takeout `.json` corpus (`Windows 11 x64`, Intel Core i9-13900K, 64 GB DDR5, Samsung 990 PRO NVMe Gen4):

| Parser / Runtime Architecture | Input Payload | Peak Memory (RSS) | Execution Time | Sustained Throughput (`size / time`) | Execution Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BloatStrip v2.0.0 (`Rust + Rayon AVX2`)** | **`8.42 GB`** | **`~64 MB` ($O(1)$)** | **`1.82 s`** | **`4.63 GB/s`** | **Deterministic `U:` / `M:` Markdown** |
| `C / jq 1.7` (Default DOM Parser) | `8.42 GB` | `8.8 GB` (Heap Bloat) | `34.10 s` | `0.25 GB/s` | Leaves raw HTML & unpruned DAG branches |
| `Python 3.12` (`json.loads` / CPython) | `8.42 GB` | `14.2 GB` (RAM Thrash) | `87.40 s` | `0.10 GB/s` | Extreme object-heap amplification |
| `Node.js 22` (`V8 JSON.parse` Heap) | `8.42 GB` | `FATAL: Out of Memory` | `CRASH (>4GB limit)` | `0.00 GB/s` | Fatal V8 heap limit OOM termination |

Full methodology and memory telemetry: **[https://bloatstrip.com/benchmarks](https://bloatstrip.com/benchmarks)**

---

## 06 // TECHNICAL SPECIFICATIONS

- **Target OS & Binary Format:** Windows 10 / 11 x64 (`PE32+` native executables, user-space `%LOCALAPPDATA%\Programs\BloatStrip\<Engine>\` installation across `Gemini Engine`, `Claude Engine`, and `OpenAI Engine`; zero UAC/Admin elevation required).
- **Streaming Memory Model:** `1 MiB` bounded `serde_json` `SeqAccess` / `MapAccess` lexer; zero full-DOM allocation (`~64 MB` peak RSS regardless of input file size).
- **Parallelism & SIMD:** `Rayon` work-stealing threadpool + `AVX2` vectorized string/HTML scanning.
- **Graphics Backend:** Pure Rust `egui` / `eframe` over `wgpu` (**DirectX 12**); native Win32 immediate-mode rendering with zero DOM tree retention or Electron/V8 runtime overhead.
- **Network Egress & Binary Isolation:** Strictly **0 sockets opened** across all shipped executables (`bloatstrip.exe`, `activator.exe`, `bloatstrip-launcher.exe`, and `BloatStrip-*-Setup.exe`)—zero HTTP/TLS client crates linked, `winhttp.dll` and `wininet.dll` physically absent from PE32+ Import Address Tables. One-time Ed25519 `license.sig` minting occurs exclusively in the user's web browser via the post-purchase activation portal, and `activator.exe` verifies `license.sig` strictly offline via `ed25519-dalek`. See [SECURITY.md](SECURITY.md) for the full boundary specification.

---

## 07 // INDEPENDENT AIR-GAP, AV & SHA-256 VERIFICATION

<div align="center">
  <img src="assets/antivirus_consensus_table.png" alt="Multi-Engine Antivirus & SHA-256 Consensus Matrix" width="100%" />
</div>

Every shipped executable carries **0 Tier-1 Detections** across **Microsoft Defender WDSI (`4/4` Cleared)**, **Kaspersky OpenTIP (`12/12` indexed · `0` flags)**, **VirSCAN (`0/48`)**, Bitdefender, Sophos, and ESET (**VirusTotal `0/70` on core engines & Anthropic setup**). Occasional 1–3 detections from low-tier generic heuristic engines on unsigned Rust/LZ4 wrappers reflect the absence of an EV Authenticode certificate rather than malicious behavior.

Machine-readable manifest synced with `/verify`: **[https://bloatstrip.com/SHA256SUMS.txt](https://bloatstrip.com/SHA256SUMS.txt)**

### 1. Audit PE32+ Import Address Table (`Zero winhttp.dll / wininet.dll`)
```powershell
dumpbin /imports "$env:LOCALAPPDATA\Programs\BloatStrip\Gemini Engine\bloatstrip.exe" | Select-String -Pattern "winhttp|wininet"
```
> *Note: `ws2_32.dll` appears in the PE32+ import table as a standard Rust `std`/MinGW CRT baseline import; `winhttp.dll` and `wininet.dll` are absent and zero sockets are opened at runtime (verifiable via Sysinternals `Procmon` / `pktmon`).*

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
| **`bloatstrip.exe`** | `13,666,816 B` | `8a50cc059e3e1732db52448d09feddd85eb6651c4b805d4a2b4e6eaccb666ba8` | WDSI `30b89ae2` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/8A50CC059E3E1732DB52448D09FEDDD85EB6651C4B805D4A2B4E6EACCB666BA8/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/401475286320f86f61aeef0af3c79612) · [VirusTotal `0/70`](https://www.virustotal.com/gui/file/8a50cc059e3e1732db52448d09feddd85eb6651c4b805d4a2b4e6eaccb666ba8) |
| **`BloatStrip-Gemini-Setup.exe`** (`R2`) | `26,129,408 B` | `cdf4771edb03c0cbf1ef73de12954c4195e721f4bd4d77f7da54b9c33fe6d301` | WDSI `1b1fbac8` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/CDF4771EDB03C0CBF1EF73DE12954C4195E721F4BD4D77F7DA54B9C33FE6D301/results?tab=upload) · [VirSCAN `0/48`](https://www.virscan.org/report/90c5e2f1aab432c08fd14f6152478737) · [VirusTotal `1/62`](https://www.virustotal.com/gui/file/cdf4771edb03c0cbf1ef73de12954c4195e721f4bd4d77f7da54b9c33fe6d301) |
| **`activator.exe`** | `11,785,728 B` | `c66f6ac4a853bd316c7cef59abe91129fbde91522e041eaaf3fc838f7bcc105b` | WDSI `dd51ffb8` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/C66F6AC4A853BD316C7CEF59ABE91129FBDE91522E041EAAF3FC838F7BCC105B/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/207f2ff0ce1e5140e1c973e135158016) · [VirusTotal `0/70`](https://www.virustotal.com/gui/file/c66f6ac4a853bd316c7cef59abe91129fbde91522e041eaaf3fc838f7bcc105b) |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `9bb6876a96d4dba19ae9bf962c0908b8b9579fd60f479c7901e725f5186cf877` | WDSI `936a25c5` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/9BB6876A96D4DBA19AE9BF962C0908B8B9579FD60F479C7901E725F5186CF877/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/48227e46319636cf2f2c7f5c2f5c90eb) · [VirusTotal `3/63`](https://www.virustotal.com/gui/file/9bb6876a96d4dba19ae9bf962c0908b8b9579fd60f479c7901e725f5186cf877) |

### Engine 02 — Anthropic Claude (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `11,976,704 B` | `8a92387c2c5166a9113b8acd2def0291a62b94481737d8e2b6f5a24bbe4a6039` | WDSI `bafa57ce` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/8A92387C2C5166A9113B8ACD2DEF0291A62B94481737D8E2B6F5A24BBE4A6039/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/592be886f5790f757b682c9adf3b7e98) · [VirusTotal `0/67`](https://www.virustotal.com/gui/file/8a92387c2c5166a9113b8acd2def0291a62b94481737d8e2b6f5a24bbe4a6039) |
| **`BloatStrip-Anthropic-Setup.exe`** (`R2`) | `25,263,104 B` | `9f55049f1a6954550026e630310e5a45196085a95f365d62e99e534ced56795c` | WDSI `298870fe` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/9F55049F1A6954550026E630310E5A45196085A95F365D62E99E534CED56795C/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/44330d0a5b5a25df99c558bc35f57085) · [VirusTotal `0/70`](https://www.virustotal.com/gui/file/9f55049f1a6954550026e630310e5a45196085a95f365d62e99e534ced56795c) |
| **`activator.exe`** | `11,785,728 B` | `f1472231dcc1414eec1ee1f35ebc7863bb54ce067a109ffdf859de11e317dc39` | WDSI `e3adfe46` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/F1472231DCC1414EEC1EE1F35EBC7863BB54CE067A109FFDF859DE11E317DC39/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/606c987a1f684e2439543d311d97c02c) · [VirusTotal `0/70`](https://www.virustotal.com/gui/file/f1472231dcc1414eec1ee1f35ebc7863bb54ce067a109ffdf859de11e317dc39) |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `c1a6e5d0b8ad9f13ceedf1796ccab40d4d4c4868c140b4f1a452ff35937c5666` | WDSI `9523711c` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/C1A6E5D0B8AD9F13CEEDF1796CCAB40D4D4C4868C140B4F1A452FF35937C5666/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/0babaed13dd00cc19d60f6160c000ba4) · [VirusTotal `3/62`](https://www.virustotal.com/gui/file/c1a6e5d0b8ad9f13ceedf1796ccab40d4d4c4868c140b4f1a452ff35937c5666) |

### Engine 03 — OpenAI ChatGPT (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `11,990,016 B` | `675dbf02ca41fc0366e794c88364c8a45295fc94b68ba439e838902c1d37d448` | WDSI `59cefbf1` · [Kaspersky OpenTIP](https://opentip.kaspersky.com/675DBF02CA41FC0366E794C88364C8A45295FC94B68BA439E838902C1D37D448/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/c787aea78706351519f3ddc9d60a6267) · [VirusTotal `0/66`](https://www.virustotal.com/gui/file/675dbf02ca41fc0366e794c88364c8a45295fc94b68ba439e838902c1d37d448) |
| **`BloatStrip-OpenAI-Setup.exe`** (`R2`) | `25,275,904 B` | `62ec731d2609422e16c6cbed52ce8dc24dfbad279b62dcb8bb36f0bbfb2d8a81` | [WDSI Class Cleared](https://bloatstrip.com/verify#wdsi) · [Kaspersky OpenTIP](https://opentip.kaspersky.com/62EC731D2609422E16C6CBED52CE8DC24DFBAD279B62DCB8BB36F0BBFB2D8A81/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/91c33c4d3d4f3757265eddaa9d2a8b43) · VT Queued |
| **`activator.exe`** | `11,785,728 B` | `9b25fb3e0b7112749f5d9cef54212fc3267195ef330d1b8eeda9ac87fbca3b28` | [WDSI Class Cleared](https://bloatstrip.com/verify#wdsi) · [Kaspersky OpenTIP](https://opentip.kaspersky.com/9B25FB3E0B7112749F5D9CEF54212FC3267195EF330D1B8EEDA9AC87FBCA3B28/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/5e48a4034601d325df59307c1002c9f9) · VT Queued |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `23c75b6c98eba5cfed6b9ac5daba96a32f6c4f8e2e54437e0fd2d2462a273789` | [WDSI Class Cleared](https://bloatstrip.com/verify#wdsi) · [Kaspersky OpenTIP](https://opentip.kaspersky.com/23C75B6C98EBA5CFED6B9AC5DABA96A32F6C4F8E2E54437E0FD2D2462A273789/results?tab=upload) · [VirSCAN](https://www.virscan.org/report/e9b2ffeae18fd994a14af83c0e7539dd) · VT Queued |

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
