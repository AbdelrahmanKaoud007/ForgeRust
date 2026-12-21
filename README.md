# ForgeRust

Official project page and issue tracker for **ForgeRust** (`v1.0.0` — NeoForge Minecraft `1.21.1`, `1.21.4`, and `26.1.2`).

> **Version Support (`1.0.0`):**
> - **Minecraft 1.21.1 (NeoForge 21.1.x):** Full release (Memory, Server, WorldGen, Rust Native Runtime, Client Rendering).
> - **Minecraft 1.21.4 (NeoForge 21.4.x):** Full release (Memory, Server, WorldGen, Rust Native Runtime, Client Rendering).
> - **Minecraft 26.1.2 (NeoForge 26.1.x):** Partially ported — full Core, Memory, Server, WorldGen, and Rust Native Runtime; remaining client rendering optimizations will follow in an upcoming update.

> **License Notice:** ForgeRust is distributed under **All Rights Reserved**. This repository is for releases information, documentation, bug reports, and performance feedback; source code is not published here.

---

## How ForgeRust Works

### 1. Core Architecture (Java Adapter + Rust Native Runtime)

```mermaid
flowchart LR
    MC["Minecraft 1.21.1\nNeoForge 21.1.x"] -->|"Mixins & Lifecycle Hooks"| AD["ForgeRust Java Adapter\nCompat & Auto-Stand-Down"]
    AD -->|"RegisterNatives (JNI)"| RS[("Rust Native Runtime\nforgerust_native.dll\nAVX2 / FMA / SSE4.2")]
    AD -->|"Non-Windows / Load Failure"| FB["Pure Java Fallback\nFail-Closed Safety Path"]
```

### 2. Off-Heap Compression Stores in Rust

```mermaid
flowchart LR
    SP["Static Atlas Sprites\nRaw C NativeImage Buffers"] -->|"LZ77 pack + free C buffer"| S1[("Rust Sprite Store\nOn-demand pixel/unpack")]
    LG["Client Translations\nClientLanguage Maps"] -->|"LZ77 block compress"| S2[("Rust Lang Store\nUTF-8 off-heap lookup")]
    CC["Cold Chunk Sections\nNon-Ticking Server Chunks"] -->|"Hybrid Word-RLE + LZ77"| S3[("Rust Chunk Compactor\nTransparent inflate on read")]
```

### 3. Fast Chunk Loading & Singleplayer CoW Sharing

```mermaid
flowchart LR
    MCA[("Region Files (.mca)\nCompressed NBT")] -->|"Parallel DEFLATE + Zero-DFU"| SRV["Integrated Server\nLevelChunk Sections"]
    SRV -->|"Freeze & Share long[] (CoW)"| CLI["Local Client\nLevelChunk (Zero Duplicate Array)"]
    CLI -->|"Block Edit (Write)"| DET["Copy-on-Write Detach\nSafe Private Copy"]
```

### 4. Adaptive Memory Lifecycle & OS RAM Trimming

```mermaid
flowchart LR
    ST["Startup / TitleScreen\nPrune Mixin ASM & ScanData"] --> SUP["AdaptiveMemorySupervisor\nLifecycle & Pressure Control"]
    IG["In-World Load / Pause\nPurge Ingredient & Model Caches"] --> SUP
    EX["World Exit\nSever Dead World Graphs"] --> SUP
    SUP -->|"GetProcessHeaps + Working-Set Trim"| OS[("Windows Physical RAM\nDecommit Free Native & Cold Pages")]
```

---

## Before Opening an Issue

1. Confirm you are running the latest release of **ForgeRust** from **CurseForge** or **Modrinth**.
2. Search existing [Issues](../../issues) to check whether the problem has already been reported.
3. Attach the required logs so the issue can be reproduced and fixed quickly:
   - **Crashes / World-Switch OOM:** Attach `logs/latest.log` and the latest file from `crash-reports/` (via [mclo.gs](https://mclo.gs/) or GitHub file attachment).
   - **FPS / Server Lag:** Run `/sparkc profiler start --timeout 15` (for FPS) or `/spark profiler start --timeout 15` (for TPS/MSPT) and include the Spark link.
   - **Compatibility Issues:** Include your Minecraft version, NeoForge version, Modpack name/version, and conflicting mod name.

---

## In-Game Diagnostic Commands

- `/forgerust status` : Shows active runtime mode (`NATIVE_ACTIVE` or `JAVA_FALLBACK`) and platform details.
- `/forgerust memory` : Shows live JVM heap, direct buffer, and native memory pool statistics.
- `/forgerust diagnostics` : Outputs full diagnostic details to include in bug reports.

---

## License

Copyright (c) 2026 ASTRO (ForgeRust). **All Rights Reserved.**
See [LICENSE](LICENSE) for full terms and modpack inclusion rules.
