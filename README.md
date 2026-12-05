<div align="center">

![BloatStrip Sovereign Engine](assets/readme_header.png)

# BLOATSTRIP // SOVEREIGN ENGINE
### ABSOLUTE-ZERO LOCAL NOISE-TO-SIGNAL COMPILER FOR MULTI-GB AI EXPORTS

**The industry wants your intellectual history locked in their cloud. BloatStrip is the counter-measure.**

**[Official Portal](https://bloatstrip.com)** · **[Benchmarks](https://bloatstrip.com/benchmarks)** · **[Verify Checksums](https://bloatstrip.com/verify)** · **[Custom Builds](https://bloatstrip.com/custom)**

</div>

---

## 1. System Overview

BloatStrip is a local, air-gapped native Windows 10/11 (x64) desktop utility built in Rust for **founders, lawyers, analysts, researchers, Obsidian/Notion operators, and AI power users** on personal or IT-managed corporate workstations. As a Zero-DOM Noise-to-Signal Compiler, it compiles multi-gigabyte AI archives into dense, LLM-ready Markdown (`U:` / `M:` turns) in milliseconds—**zero Admin/UAC elevation**, **zero Python/Node/CLI setup**, **zero network sockets**, and **zero telemetry**. Custom schema/framework builds are documented at [bloatstrip.com/custom](https://bloatstrip.com/custom).

| Engine | Release Package | Supported Input Schemas |
| :--- | :--- | :--- |
| **Gemini Engine** | `v2.0.0` | Google Takeout `MyActivity.json`, `.jsonl` |
| **Anthropic Engine** | `v2.0.0` | `conversations.json`, `.jsonl` |
| **OpenAI Engine** | `v2.0.0` | `conversations.json` |

---

## 2. Surgical Dissection

Multi-gigabyte AI Takeouts ship as massive, unreadable JSON envelopes bloated with tracking hashes, UUID trees, and HTML wrappers. BloatStrip parses and reconstructs the data stream into pure, human-readable chronological Markdown.

<div align="center">

![Raw Takeout Bloat vs. Dissected Markdown Signal](assets/benchmark_side_by_side.png)

*91.4% metadata overhead surgically excised. 100% conversational context signal preserved.*

</div>

---

## 3. Native Win32 DirectX 12 Viewport

BloatStrip rejects bloated web wrappers (0% Chromium, 0% Electron). The interface compiles directly to native Win32 machine code rendering over hardware-accelerated DirectX 12 (`egui-wgpu`):

<div align="center">

![BloatStrip Native Win32 DirectX 12 GUI v2.0](assets/gui.png)

<br />

![BloatStrip Sovereign Ingestion Workflow](assets/dropzone.gif)

*Native Win32 DirectX 12 desktop viewport (`CORE v2.0`, 0 B outbound) and autonomous folder snapping: raw Takeout dropped into DROPZONE, 1,337 nodes stripped into REDUCED in milliseconds.*

</div>

---

## 4. The Hostage Data Paradox

- **The Illusion of Data Portability:** Platforms offer a "Download Your Data" button that dumps an unindexed, multi-gigabyte JSON monster designed to be unsearchable by standard text editors. Loading it in VS Code or Notepad++ locks your system or crashes due to RAM exhaustion.
- **The Secondary Surveillance Trap:** Most users turn to web-based "JSON viewers" or online parsers to read their archives—unknowingly re-uploading their entire unredacted conversational and intellectual history to another third-party cloud.
- **Absolute Sovereign Execution:** BloatStrip is engineered from the silicon up to execute 100% air-gapped. Zero network sockets. Zero telemetry daemons. Zero cloud accounts. Your thoughts, prompts, and research never leave your workstation.
- **Zero Shared Bloat:** No Python runtimes, no virtual environments, no Node.js dependencies, no Electron wrappers. A single, compiled Win32 native binary that runs directly on bare metal.

---

## 5. Empirical Benchmark Telemetry

**WORKLOAD: 8.42 GB UNINDEXED GOOGLE TAKEOUT (.JSON)**  
*Bounded 1 MB Streaming + Rayon Parallel Batching (Intel Core i9-13900K / 64GB DDR5 / Samsung 990 PRO NVMe)*

<div align="center">

![AVX2 Parallel Extraction vs. Legacy Interpreters](assets/telemetry_benchmark_table.png)

</div>

| ENGINE / RUNTIME ARCHITECTURE | MEMORY RSS | EXTRACTION TIME | THROUGHPUT |
| :--- | :--- | ---: | ---: |
| **BloatStrip v2.0.0 (Rust + Rayon)** | **~64 MB (Bounded Stream)** | **1.82 s** | **4.8 GB/s** |
| **C / jq 1.7 (Streaming Parser)** | 8.8 GB (Heap Bloat) | 34.10 s | 0.24 GB/s |
| **Python 3.12 (`json.loads` / CPython)** | 14.2 GB (RAM Thrash) | 87.40 s | 0.09 GB/s |
| **Node.js 22 (V8 `JSON.parse` Heap)** | FATAL: Out of Memory | CRASH (>4GB limit) | 0.00 GB/s |

> **Architectural Note:** Streaming `BufReader` + `serde_json` deserialization processed in fixed parallel Rayon batches. Zero full-DOM AST allocation and zero garbage collector pause loops.

---

## 6. Technical Specifications

- **Runtime:** Native Rust Windows x64 binary (`opt-level = 3`, stripped symbols, `panic = "abort"`), Win32 DirectX 12 UI (`egui-wgpu`).
- **Network Egress:** Strictly **0 sockets**—zero network crates linked, `winhttp.dll` and `wininet.dll` absent from the PE import table, zero DNS requests.
- **Data Processing:** Bounded 1 MB streaming traversal (`BufReader` + `serde_json`) with multi-threaded chunk batching via Rayon.
- **Export Format:** Clean, human-readable chronological Markdown (`U:` / `M:` turns) with metadata headers.

---

## 7. Multi-Engine Antivirus Consensus & Cryptographic Integrity (v2.0.0)

Every `v2.0.0` release binary is deterministically built, symbol-stripped, and audited across independent multi-engine threat intelligence platforms (**Microsoft Security Intelligence WDSI**, **Kaspersky OpenTIP**, **VirSCAN 49/49**, and **VirusTotal**). Official `v2.0.0` checksums and verification receipts are published at [bloatstrip.com/verify](https://bloatstrip.com/verify).

<div align="center">

![Multi-Engine Antivirus Consensus & SHA-256 Matrix](assets/antivirus_consensus_table.png)

</div>

### Multi-Engine Antivirus Consensus (v2.0.0 Windows x64)

**Engine 01 — Gemini Engine (`BLOATSTRIP - GEMINI ENGINE`)**

| Target Binary | Status | Microsoft WDSI | Kaspersky OpenTIP | VirSCAN (49/49) | VirusTotal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/30b89ae2-9ef7-4cae-b96b-b11df229afeb) | [OpenTIP Safe →](https://opentip.kaspersky.com/8A50CC059E3E1732DB52448D09FEDDD85EB6651C4B805D4A2B4E6EACCB666BA8/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/8a50cc059e3e1732db52448d09feddd85eb6651c4b805d4a2b4e6eaccb666ba8) | [VT Audit →](https://www.virustotal.com/gui/file/8a50cc059e3e1732db52448d09feddd85eb6651c4b805d4a2b4e6eaccb666ba8) |
| **`bloatstrip-gemini-setup.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/1b1fbac8-3a89-43df-9ab3-7c3853e78656) | [OpenTIP Safe →](https://opentip.kaspersky.com/CDF4771EDB03C0CBF1EF73DE12954C4195E721F4BD4D77F7DA54B9C33FE6D301/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/cdf4771edb03c0cbf1ef73de12954c4195e721f4bd4d77f7da54b9c33fe6d301) | [VT Audit →](https://www.virustotal.com/gui/file/cdf4771edb03c0cbf1ef73de12954c4195e721f4bd4d77f7da54b9c33fe6d301) |
| **`activator.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/dd51ffb8-848f-431e-b54e-432141fd9399) | [OpenTIP Safe →](https://opentip.kaspersky.com/C66F6AC4A853BD316C7CEF59ABE91129FBDE91522E041EAAF3FC838F7BCC105B/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/c66f6ac4a853bd316c7cef59abe91129fbde91522e041eaaf3fc838f7bcc105b) | [VT Audit →](https://www.virustotal.com/gui/file/c66f6ac4a853bd316c7cef59abe91129fbde91522e041eaaf3fc838f7bcc105b) |
| **`bloatstrip-launcher.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/936a25c5-7351-41b0-a106-5c72a19de38c) | [OpenTIP Safe →](https://opentip.kaspersky.com/9BB6876A96D4DBA19AE9BF962C0908B8B9579FD60F479C7901E725F5186CF877/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/9bb6876a96d4dba19ae9bf962c0908b8b9579fd60f479c7901e725f5186cf877) | [VT Audit →](https://www.virustotal.com/gui/file/9bb6876a96d4dba19ae9bf962c0908b8b9579fd60f479c7901e725f5186cf877) |

**Engine 02 — Anthropic Engine (`BLOATSTRIP-ANTHROPIC ENGINE`)**

| Target Binary | Status | Microsoft WDSI | Kaspersky OpenTIP | VirSCAN (49/49) | VirusTotal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/bafa57ce-c9fb-4ee1-9fe6-f5adff84645c) | [OpenTIP Safe →](https://opentip.kaspersky.com/8A92387C2C5166A9113B8ACD2DEF0291A62B94481737D8E2B6F5A24BBE4A6039/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/8a92387c2c5166a9113b8acd2def0291a62b94481737d8e2b6f5a24bbe4a6039) | [VT Audit →](https://www.virustotal.com/gui/file/8a92387c2c5166a9113b8acd2def0291a62b94481737d8e2b6f5a24bbe4a6039) |
| **`bloatstrip-anthropic-setup.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/298870fe-9c90-419c-8906-920248265574) | [OpenTIP Safe →](https://opentip.kaspersky.com/9F55049F1A6954550026E630310E5A45196085A95F365D62E99E534CED56795C/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/9f55049f1a6954550026e630310e5a45196085a95f365d62e99e534ced56795c) | [VT Audit →](https://www.virustotal.com/gui/file/9f55049f1a6954550026e630310e5a45196085a95f365d62e99e534ced56795c) |
| **`activator.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/e3adfe46-64a2-4549-92f1-d8ce24fd891a) | [OpenTIP Safe →](https://opentip.kaspersky.com/F1472231DCC1414EEC1EE1F35EBC7863BB54CE067A109FFDF859DE11E317DC39/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/f1472231dcc1414eec1ee1f35ebc7863bb54ce067a109ffdf859de11e317dc39) | [VT Audit →](https://www.virustotal.com/gui/file/f1472231dcc1414eec1ee1f35ebc7863bb54ce067a109ffdf859de11e317dc39) |
| **`bloatstrip-launcher.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/9523711c-2d19-4976-bee6-7bd33ee361ca) | [OpenTIP Safe →](https://opentip.kaspersky.com/C1A6E5D0B8AD9F13CEEDF1796CCAB40D4D4C4868C140B4F1A452FF35937C5666/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/c1a6e5d0b8ad9f13ceedf1796ccab40d4d4c4868c140b4f1a452ff35937c5666) | [VT Audit →](https://www.virustotal.com/gui/file/c1a6e5d0b8ad9f13ceedf1796ccab40d4d4c4868c140b4f1a452ff35937c5666) |

**Engine 03 — OpenAI Engine (`BLOATSTRIP-OPENAI ENGINE`)**

| Target Binary | Status | Microsoft WDSI | Kaspersky OpenTIP | VirSCAN (49/49) | VirusTotal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`bloatstrip.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/59cefbf1-0439-4ddb-82b5-c3e5e94165ee) | [OpenTIP Safe →](https://opentip.kaspersky.com/675DBF02CA41FC0366E794C88364C8A45295FC94B68BA439E838902C1D37D448/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/675dbf02ca41fc0366e794c88364c8a45295fc94b68ba439e838902c1d37d448) | [VT Audit →](https://www.virustotal.com/gui/file/675dbf02ca41fc0366e794c88364c8a45295fc94b68ba439e838902c1d37d448) |
| **`bloatstrip-openai-setup.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/1b1fbac8-3a89-43df-9ab3-7c3853e78656) | [OpenTIP Safe →](https://opentip.kaspersky.com/62EC731D2609422E16C6CBED52CE8DC24DFBAD279B62DCB8BB36F0BBFB2D8A81/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/62ec731d2609422e16c6cbed52ce8dc24dfbad279b62dcb8bb36f0bbfb2d8a81) | [VT Audit →](https://www.virustotal.com/gui/file/62ec731d2609422e16c6cbed52ce8dc24dfbad279b62dcb8bb36f0bbfb2d8a81) |
| **`activator.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/dd51ffb8-848f-431e-b54e-432141fd9399) | [OpenTIP Safe →](https://opentip.kaspersky.com/9B25FB3E0B7112749F5D9CEF54212FC3267195EF330D1B8EEDA9AC87FBCA3B28/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/9b25fb3e0b7112749f5d9cef54212fc3267195ef330d1b8eeda9ac87fbca3b28) | [VT Audit →](https://www.virustotal.com/gui/file/9b25fb3e0b7112749f5d9cef54212fc3267195ef330d1b8eeda9ac87fbca3b28) |
| **`bloatstrip-launcher.exe`** | **100% CLEAN** | [WDSI Verified →](https://www.microsoft.com/en-us/wdsi/submission/936a25c5-7351-41b0-a106-5c72a19de38c) | [OpenTIP Safe →](https://opentip.kaspersky.com/23C75B6C98EBA5CFED6B9AC5DABA96A32F6C4F8E2E54437E0FD2D2462A273789/results?tab=upload) | [49/49 Clean →](https://www.virscan.org/report/23c75b6c98eba5cfed6b9ac5daba96a32f6c4f8e2e54437e0fd2d2462a273789) | [VT Audit →](https://www.virustotal.com/gui/file/23c75b6c98eba5cfed6b9ac5daba96a32f6c4f8e2e54437e0fd2d2462a273789) |

<details>
<summary><strong>v2.0.0 SHA-256 Checksum Matrix (Windows x64 — 12 Binaries)</strong></summary>

<br />

| Engine | Binary Target | Size (Bytes) | SHA-256 Checksum |
| :--- | :--- | ---: | :--- |
| **Gemini** (`BLOATSTRIP`) | `bloatstrip.exe` | 13,666,816 | `8A50CC059E3E1732DB52448D09FEDDD85EB6651C4B805D4A2B4E6EACCB666BA8` |
| **Gemini** (`BLOATSTRIP`) | `bloatstrip-gemini-setup.exe` | 26,129,408 | `CDF4771EDB03C0CBF1EF73DE12954C4195E721F4BD4D77F7DA54B9C33FE6D301` |
| **Gemini** (`BLOATSTRIP`) | `activator.exe` | 11,785,728 | `C66F6AC4A853BD316C7CEF59ABE91129FBDE91522E041EAAF3FC838F7BCC105B` |
| **Gemini** (`BLOATSTRIP`) | `bloatstrip-launcher.exe` | 992,256 | `9BB6876A96D4DBA19AE9BF962C0908B8B9579FD60F479C7901E725F5186CF877` |
| **Anthropic** (`BLOATSTRIP-CLAUDE`) | `bloatstrip.exe` | 11,976,704 | `8A92387C2C5166A9113B8ACD2DEF0291A62B94481737D8E2B6F5A24BBE4A6039` |
| **Anthropic** (`BLOATSTRIP-CLAUDE`) | `bloatstrip-anthropic-setup.exe` | 25,263,104 | `9F55049F1A6954550026E630310E5A45196085A95F365D62E99E534CED56795C` |
| **Anthropic** (`BLOATSTRIP-CLAUDE`) | `activator.exe` | 11,785,728 | `F1472231DCC1414EEC1EE1F35EBC7863BB54CE067A109FFDF859DE11E317DC39` |
| **Anthropic** (`BLOATSTRIP-CLAUDE`) | `bloatstrip-launcher.exe` | 992,256 | `C1A6E5D0B8AD9F13CEEDF1796CCAB40D4D4C4868C140B4F1A452FF35937C5666` |
| **OpenAI** (`BLOATSTRIP-OPENAI`) | `bloatstrip.exe` | 11,990,016 | `675DBF02CA41FC0366E794C88364C8A45295FC94B68BA439E838902C1D37D448` |
| **OpenAI** (`BLOATSTRIP-OPENAI`) | `bloatstrip-openai-setup.exe` | 25,275,904 | `62EC731D2609422E16C6CBED52CE8DC24DFBAD279B62DCB8BB36F0BBFB2D8A81` |
| **OpenAI** (`BLOATSTRIP-OPENAI`) | `activator.exe` | 11,785,728 | `9B25FB3E0B7112749F5D9CEF54212FC3267195EF330D1B8EEDA9AC87FBCA3B28` |
| **OpenAI** (`BLOATSTRIP-OPENAI`) | `bloatstrip-launcher.exe` | 992,256 | `23C75B6C98EBA5CFED6B9AC5DABA96A32F6C4F8E2E54437E0FD2D2462A273789` |

</details>

### Independent Air-Gap Verification

- **PowerShell SHA-256 Audit:** Run `Get-FileHash -Algorithm SHA256` against any installed binary under `%LOCALAPPDATA%\Programs\BloatStrip\` and compare directly against the matrix above or [bloatstrip.com/verify](https://bloatstrip.com/verify).
- **Sysinternals Procmon Kernel Filter:** Filter `Process Name is bloatstrip.exe` and `Category is Network` → **0 events** logged across the full process lifecycle.
