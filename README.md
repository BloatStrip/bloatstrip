<div align="center">
  <img src="assets/readme_header.png" alt="BloatStrip v2.0.0 — Local Noise-to-Signal Compiler" width="100%" />

  <br />

  [![Platform](https://img.shields.io/badge/Platform-Windows_x64_(PE32%2B)-0a0a0a?style=flat-square)](#)
  [![Architecture](https://img.shields.io/badge/Engine-Rust_%2B_Rayon_AVX2_%2B_DirectX_12-00ff66?style=flat-square)](https://bloatstrip.com/benchmarks)
  [![Engine_Sockets](https://img.shields.io/badge/Engine_Sockets-0_(Zero_winhttp%2Fwininet)-00ff66?style=flat-square)](https://bloatstrip.com/airgap)
  [![Microsoft_WDSI](https://img.shields.io/badge/Microsoft_WDSI-4%2F4_Whitelisted-00ff66?style=flat-square)](https://bloatstrip.com/verify)
  [![Kaspersky_OpenTIP](https://img.shields.io/badge/Kaspersky_OpenTIP-100%25_Safe-00ff66?style=flat-square)](https://bloatstrip.com/verify)

  **[Official Portal](https://bloatstrip.com)** · **[Benchmarks](https://bloatstrip.com/benchmarks)** · **[Air-Gap Audit](https://bloatstrip.com/airgap)** · **[DirectX 12 GUI](https://bloatstrip.com/gui)** · **[Verify Checksums](https://bloatstrip.com/verify)** · **[Custom Builds](https://bloatstrip.com/custom)**
</div>

---

## 01 // EXECUTIVE OVERVIEW

Exporting multi-year prompt history from **Google Takeout (`MyActivity.json`)**, **Anthropic Claude (`conversations.json`)**, or **OpenAI ChatGPT (`conversations.json`)** produces monolithic 1 GB – 10 GB+ JSON payloads. For litigation teams, security researchers, clinical analysts, and R&D engineers, these dumps are massive unredacted liabilities containing proprietary source code, M&A strategy, attorney-client privilege, clinical PHI, and infrastructure credentials.

Uploading multi-gigabyte exports to third-party web converters is an immediate data sovereignty breach. Parsing them locally with standard interpreters fails at scale (`Node/V8` crashes at the 4 GB heap ceiling; `Python json.loads` balloons to `14.2 GB` RAM), while locked-down enterprise Windows endpoints block Python/WSL installations and Administrator UAC prompts.

**BloatStrip v2.0.0** is an air-gapped, native Windows x64 (`PE32+`) Noise-to-Signal Compiler built in bare-metal **Rust + Rayon AVX2 + DirectX 12 (`egui`)**:

- **4.8 GB/s in ~64 MB Flat RSS:** A bounded `1 MiB` `serde_json` `SeqAccess` streaming visitor processes `8.42 GB` in `1.82 seconds` without constructing an in-memory DOM AST.
- **91.4% Wrapper & DAG Bloat Stripped:** Strips escaped HTML DOM strings (`safeHtmlItem`), prunes dead regeneration branches from cyclic/branched conversation DAGs (`parent_message_uuid` / `mapping` trees), and outputs clean, chronological `U:` / `M:` Markdown shards.
- **Strict Binary Isolation (0 Engine Sockets):** Licensing is decoupled into `activator.exe` (which performs a single one-time handshake against `/activate` to bind a 64-hex Motherboard UUID into a detached Ed25519 `license.sig`, or accepts an offline USB-transferred `license.sig` on air-gapped rigs). The core data-ingestion engine (`bloatstrip.exe`) and launcher (`bloatstrip-launcher.exe`) are compiled with **`winhttp.dll` and `wininet.dll` physically absent from their PE32+ Import Address Table**—zero socket capability when touching your data.
- **User-Space Install & Instant Memory Zeroize:** Installs directly to `%LOCALAPPDATA%\Programs\BloatStrip` with **zero UAC elevation**, featuring a synchronous DirectX 12 panic switch that halts worker threads and overwrites memory buffers via `zeroize`.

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

Benchmark executed on an `8.42 GB` production LLM export corpus (`Windows 11 x64`, NVMe Gen4):

| Parser / Runtime Architecture | Input Payload | Peak Memory (RSS) | Execution Time | Sustained Throughput | Execution Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BloatStrip v2.0.0 (`Rust + Rayon AVX2`)** | **`8.42 GB`** | **`~64.0 MB` ($O(1)$)** | **`1.82 s`** | **`4.80 GB/s`** | **Deterministic `U:` / `M:` Markdown** |
| `jq 1.7.1` (C Streaming Parser) | `8.42 GB` | `8,810.0 MB` | `38.40 s` | `0.22 GB/s` | Leaves raw HTML & unpruned DAG branches |
| `Python 3.12` (`json.loads` / CPython) | `8.42 GB` | `14,200.0 MB` | `87.10 s` | `0.09 GB/s` | Extreme object-heap amplification |
| `Node.js / V8` (`JSON.parse` / Electron) | `8.42 GB` | `> 4,096.0 MB` | `CRASH` | `0.00 GB/s` | Fatal V8 heap limit OOM termination |

Full methodology and memory telemetry: **[https://bloatstrip.com/benchmarks](https://bloatstrip.com/benchmarks)**

---

## 06 // TECHNICAL SPECIFICATIONS

- **Target OS & Binary Format:** Windows 10 / 11 x64 (`PE32+` native executables, user-space `%LOCALAPPDATA%\Programs\BloatStrip` installation, zero UAC/Admin elevation required).
- **Streaming Memory Model:** `1 MiB` bounded `serde_json` `SeqAccess` / `MapAccess` lexer; zero full-DOM allocation (`~64 MB` peak RSS regardless of input file size).
- **Parallelism & SIMD:** `Rayon` work-stealing threadpool + `AVX2` vectorized string/HTML scanning.
- **Graphics Backend:** Pure Rust `egui` / `eframe` over `wgpu` (**DirectX 12**); `< 2 ms` cold boot, `< 25 MB` idle RSS.
- **Network Egress & Binary Isolation:** Strictly **0 sockets** inside the data-ingestion engine (`bloatstrip.exe`) and launcher (`bloatstrip-launcher.exe`)—zero network crates linked, `winhttp.dll` and `wininet.dll` physically absent from the PE32+ Import Address Table, zero DNS requests. Hardware license binding is isolated inside `activator.exe`, which extracts a 64-hex Motherboard UUID and performs a single one-time `/activate` handshake to seal a detached Ed25519 `license.sig` (or accepts an offline USB-transferred `license.sig` on air-gapped systems).

---

## 07 // INDEPENDENT AIR-GAP, AV & SHA-256 VERIFICATION

<div align="center">
  <img src="assets/antivirus_consensus_table.png" alt="Multi-Engine Antivirus & SHA-256 Consensus Matrix" width="100%" />
</div>

Every shipped executable is independently audited and whitelisted across **Microsoft Defender WDSI (`4/4`)**, **Kaspersky OpenTIP (`100% Safe`)**, **VirSCAN (`49/49`)**, and **VirusTotal** (100% clean across all Tier-1 enterprise engines: Microsoft, Kaspersky, Bitdefender, Sophos, ESET).

### 1. Audit PE32+ Import Address Table (`Zero winhttp.dll / wininet.dll`)
```powershell
dumpbin /imports "$env:LOCALAPPDATA\Programs\BloatStrip\bloatstrip.exe" | Select-String -Pattern "winhttp|wininet|ws2_32"
```
Full PE header and Sysinternals `Procmon` network-filter audit: **[https://bloatstrip.com/airgap](https://bloatstrip.com/airgap)**

### 2. Verify Canonical SHA-256 Checksums Locally
```powershell
Get-FileHash "$env:LOCALAPPDATA\Programs\BloatStrip\*.exe" -Algorithm SHA256 | Format-List
```

### Engine 01 — Gemini (`MyActivity.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `13,666,816 B` | `8a50cc05cf9c069648d7260d4c23ca3025eb0e5f233645951639a79d1646ff44` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/8a50cc05cf9c069648d7260d4c23ca3025eb0e5f233645951639a79d1646ff44/results) · [VirSCAN](https://r.virscan.org/language/en/report/0eb750681e80b238057a1a8a3813ab79) · [VirusTotal](https://www.virustotal.com/gui/file/8a50cc05cf9c069648d7260d4c23ca3025eb0e5f233645951639a79d1646ff44) |
| **`bloatstrip-gemini-setup.exe`** | `26,129,408 B` | `cdf4771e67617713fa85eb02a0d1ef54705e17d011e879518113199e7715bf62` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/cdf4771e67617713fa85eb02a0d1ef54705e17d011e879518113199e7715bf62/results) · [VirSCAN](https://r.virscan.org/language/en/report/372a3ff3bd745537781bd2f9efbd88c6) · [VirusTotal](https://www.virustotal.com/gui/file/cdf4771e67617713fa85eb02a0d1ef54705e17d011e879518113199e7715bf62) |
| **`activator.exe`** | `11,785,728 B` | `8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c/results) · [VirSCAN](https://r.virscan.org/language/en/report/0e87bc7ebbc3eb3148be5616d6fd5c6f) · [VirusTotal](https://www.virustotal.com/gui/file/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c) |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18/results) · [VirSCAN](https://r.virscan.org/language/en/report/07e712358ca65b415048a20b563eb06e) · [VirusTotal](https://www.virustotal.com/gui/file/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18) |

### Engine 02 — Anthropic Claude (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `11,976,704 B` | `781f95bc656ca680230c9d03f6760c324a0870fb1f013cb19773f38e97eb8283` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/781f95bc656ca680230c9d03f6760c324a0870fb1f013cb19773f38e97eb8283/results) · [VirSCAN](https://r.virscan.org/language/en/report/5111dc04c754d754806383fa9fb3a575) · [VirusTotal](https://www.virustotal.com/gui/file/781f95bc656ca680230c9d03f6760c324a0870fb1f013cb19773f38e97eb8283) |
| **`bloatstrip-claude-setup.exe`** | `25,263,104 B` | `a88be12bb9df504361d947fa4f77cf8e308338411f23215f98889ff83ef46c8f` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/a88be12bb9df504361d947fa4f77cf8e308338411f23215f98889ff83ef46c8f/results) · [VirSCAN](https://r.virscan.org/language/en/report/5a0554cc7bd17b12237c6ebbb763bc06) · [VirusTotal](https://www.virustotal.com/gui/file/a88be12bb9df504361d947fa4f77cf8e308338411f23215f98889ff83ef46c8f) |
| **`activator.exe`** | `11,785,728 B` | `8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c/results) · [VirSCAN](https://r.virscan.org/language/en/report/0e87bc7ebbc3eb3148be5616d6fd5c6f) · [VirusTotal](https://www.virustotal.com/gui/file/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c) |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18/results) · [VirSCAN](https://r.virscan.org/language/en/report/07e712358ca65b415048a20b563eb06e) · [VirusTotal](https://www.virustotal.com/gui/file/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18) |

### Engine 03 — OpenAI ChatGPT (`conversations.json`)
| Binary | Size (Bytes) | SHA-256 Digest | Threat-Intel Verification |
| :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | `12,063,232 B` | `692f9940328336073164e97f0be40d23ef995e3a461cb8e1bf02400720046cf6` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/692f9940328336073164e97f0be40d23ef995e3a461cb8e1bf02400720046cf6/results) · [VirSCAN](https://r.virscan.org/language/en/report/708044e657bf0190c3b0fc87c65f5b3a) · [VirusTotal](https://www.virustotal.com/gui/file/692f9940328336073164e97f0be40d23ef995e3a461cb8e1bf02400720046cf6) |
| **`bloatstrip-openai-setup.exe`** | `25,275,904 B` | `9ef8696c600b0f71274a3441b66c009394fb4089e3c6b21527687f4f4df71872` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/9ef8696c600b0f71274a3441b66c009394fb4089e3c6b21527687f4f4df71872/results) · [VirSCAN](https://r.virscan.org/language/en/report/f332c81b03c1b5f74fb234a54695f2a9) · [VirusTotal](https://www.virustotal.com/gui/file/9ef8696c600b0f71274a3441b66c009394fb4089e3c6b21527687f4f4df71872) |
| **`activator.exe`** | `11,785,728 B` | `8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c/results) · [VirSCAN](https://r.virscan.org/language/en/report/0e87bc7ebbc3eb3148be5616d6fd5c6f) · [VirusTotal](https://www.virustotal.com/gui/file/8a92387cf47bf1fc87439d62f5a6fb7bb50b41bc3339a2b34fd1df742696662c) |
| **`bloatstrip-launcher.exe`** | `992,256 B` | `60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18` | [WDSI](https://bloatstrip.com/verify) · [Kaspersky](https://opentip.kaspersky.com/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18/results) · [VirSCAN](https://r.virscan.org/language/en/report/07e712358ca65b415048a20b563eb06e) · [VirusTotal](https://www.virustotal.com/gui/file/60bc696827a57600cc12ec31a3d0a0c41cf8b775b34f5a38d0fa6e6ff846bc18) |

---

## 08 // ENTERPRISE & CUSTOM AIR-GAPPED BUILDS

Need custom ingestion schemas (Slack/Teams compliance exports, CRM logs), automated legal/medical PII & PHI regex redaction, YAML/wikilink Obsidian vault sharding, or fixed-token RAG chunking (`Qdrant`, `Chroma`, `LlamaIndex`) compiled into a dedicated zero-socket Win32 binary?

- **Custom Architecture Specs:** [https://bloatstrip.com/custom](https://bloatstrip.com/custom)
- **Engineering & Fulfillment Contact:** `forge@bloatstrip.com`

---

<div align="center">
  <sub>© 2026 BloatStrip. Engineered in bare-metal Rust for Zero-Trust Data Sovereignty.</sub>
</div>