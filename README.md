# ForgeRust

**Hybrid Java–Rust memory and performance optimization for Minecraft.**

[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/forgerust) · [Report an issue](https://github.com/AbdelrahmanKaoud007/ForgeRust/issues) · [Discord](https://discord.gg/zXVstXR6WX)

ForgeRust reduces memory overhead and improves selected game systems through a Java integration layer and a native Rust runtime. It is designed as a reusable optimization layer for modded Minecraft, particularly large modpacks and memory-constrained environments.

This repository serves as the official documentation and issue tracker. ForgeRust's source code is not published here.

## Highlights

- **Native off-heap compression:** Compresses selected static textures, language resources, and inactive chunk sections in Rust with transparent on-demand access.
- **Reduced singleplayer duplication:** Shares identical chunk and recipe data between the integrated server and client using copy-on-write safety.
- **Adaptive memory lifecycle:** Trims stale mod caches, idle DataFixerUpper (DFU) structures, and dead world graphs across loading, gameplay, and world exit, while supporting automatic heap uncommit without requiring custom JVM flags.
- **Faster world loading & generation:** Parallel region-file reading, direct chunk decoding, persistent structure DFU caching, and accelerated terrain/biome math.
- **Targeted rendering & gameplay optimizations:** Conservative occlusion culling, leaf-face culling, JEI deferred/compact indexing, and reduced per-tick allocation overhead.
- **Universal multi-OS native runtime:** Bundles SHA-256 verified native libraries for Windows, Linux, and macOS with automatic pure-Java fallback and zero network calls or telemetry.

## Downloads and installation

Official builds are published on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/forgerust).

| Requirement | Support |
| :--- | :--- |
| Current release | `1.1.1` |
| Mod loaders | Forge (`1.20.1`) & NeoForge (`1.21.1`, `1.21.4`, `26.1.2`) |
| Environment | Client and dedicated server |
| Native runtime | Windows `x86_64`, Linux `x86_64`, macOS `ARM64` & `x86_64` (bundled & SHA-256 verified) |
| Fallback runtime | Automatic pure-Java fallback on unsupported platforms (including Android / FCL Launcher) + self-healing `FeatureCrashGuard` |

> **Note on Android / FCL Launcher:** Native Rust binaries for Android (`aarch64-linux-android`) are currently unsupported. ForgeRust automatically runs in pure-Java fallback mode on Android devices.

### Minecraft version support (`1.1.1`)

| Minecraft | Loader | Java | Port status |
| :--- | :--- | :--- | :--- |
| **1.20.1** | Forge `47.x` | Java 17 | **Full release** (Core, Memory, Server, WorldGen, Rust Native, Client Rendering, SafeGuard) |
| **1.21.1** | NeoForge `21.1.x` | Java 21 | **Full release** (Core, Memory, Server, WorldGen, Rust Native, Client Rendering, SafeGuard) |
| **1.21.4** | NeoForge `21.4.x` | Java 21 | **Full release** (Core, Memory, Server, WorldGen, Rust Native, Client Rendering, SafeGuard) |
| **26.1.2** | NeoForge `26.1.x` | Java 25 | **Full release** (Core, Memory, Server, WorldGen, Rust Native, Client Rendering, SafeGuard) |

Place the matching JAR in your instance's `mods` directory and launch the game or server. No separate Rust installation or custom JVM flags are required. Always back up your worlds before installing or updating performance mods.

## Architecture

ForgeRust integrates with Minecraft through NeoForge lifecycle hooks and Mixins. Where supported, Java communicates with the bundled Rust native runtime via JNI (`RegisterNatives`) over bounded, verified buffers. If a platform is unsupported or native loading fails, ForgeRust cleanly switches to its built-in pure-Java fallback.

### Memory subsystem

- Compresses selected static atlas sprites, language tables, and inactive chunk sections off-heap in Rust with on-demand decompression.
- Uses copy-on-write sharing for selected singleplayer chunk and recipe data so the integrated server and client avoid keeping redundant copies.
- Actively trims cold mod caches, deduplicates identical read-only JarJar/ZipFS archive buffers in RAM, trims idle DFU rewrite caches, and severs detached world references on world exit to help prevent world-switch out-of-memory failures.
- Supports returning unused committed memory to the OS on supported JVM/platform configurations while respecting user JVM settings. Because moving data off-heap alone does not automatically lower total process RSS, both Java heap and OS process memory should be evaluated separately.

### Game optimizations

ForgeRust optimizes saved-world region I/O, chunk section decoding, terrain/noise computation, selected rendering paths, entity contact checks, and JEI indexing. Overlapping features automatically stand down when competing optimization mods are detected.

## Performance

### Community-reported process memory

| Configuration | Windows Task Manager memory |
| :--- | ---: |
| Without ForgeRust | 12,062 MB |
| With ForgeRust | 5,049.5 MB |
| Observed reduction | **58.1%** |

This comparison was submitted by a community member; the exact workload, JVM flags, modpack configuration, and test procedure were not supplied, so it should be treated as an anecdotal observation rather than a controlled benchmark.

### Project test: All the Mods 10 (`1.21.1`)

| Test detail | Observed value |
| :--- | :--- |
| Mod count | 494 |
| Maximum Java heap | 4 GB (`-Xmx4G`) |
| Render distance | 8–12 chunks |
| Title-screen heap | ~1.96 GB – 2.59 GB |
| In-world heap | ~2.75 GB – 3.5 GB (workload-dependent) |

These values describe Java heap usage under `-Xmx4G`, not total physical host RAM consumption. Actual results depend on modpack composition, loaded chunks, shaders, JVM settings, and hardware.

For reproducible performance reports, keep Minecraft and mod versions, world seed/save, JVM flags, video settings, and test duration consistent between runs, and report Java heap and OS process memory separately.

## Compatibility and configuration

ForgeRust is tested alongside Sodium, Iris, Distant Horizons, ImmediatelyFast, ModernFix, FerriteCore, AllTheLeaks, JEI, Create, Mekanism, AE2, KubeJS, JourneyMap, and Apotheosis. Compatibility can still vary across mod updates and modpack configurations.

Overlapping optimizations (such as terrain renderers or parallel worldgen when Sodium, Iris, C2ME, or Noisium are installed) automatically stand down. Individual features can be configured in:

```text
config/forgerust-common.toml
config/forgerust-client.toml
```

## Diagnostics

| Command | Description |
| :--- | :--- |
| `/forgerust status` | Shows active runtime mode (`NATIVE_ACTIVE` or `JAVA_FALLBACK`) and platform details |
| `/forgerust memory` | Shows live JVM heap, direct buffer, and native Rust memory statistics |
| `/forgerust diagnostics` | Outputs detailed environment info for bug reports |
| `/forgerustc gpuprof <on\|off\|status\|reset>` | Opt-in non-blocking OpenGL `GL_TIMESTAMP` GPU frame profiler (client-side) |

## Reporting issues

Before opening an issue:

1. Verify that you are running the latest compatible ForgeRust release.
2. Search [existing issues](https://github.com/AbdelrahmanKaoud007/ForgeRust/issues) to avoid duplicates.
3. Include Minecraft, NeoForge, and ForgeRust versions, OS/architecture, Java version, JVM flags, and modpack details.
4. Provide reproduction steps and relevant logs.

For crashes, attach `logs/latest.log` and the latest file from `crash-reports/` (e.g., via [mclo.gs](https://mclo.gs/)). For performance reports, include comparable before-and-after numbers and a Spark profile link (`/spark` or `/sparkc`) when available, plus the output of `/forgerust diagnostics`.

Please review logs for personal or sensitive information before uploading them.

## License

Copyright © 2026 ASTRO (ForgeRust). All rights reserved.

See [LICENSE](https://github.com/AbdelrahmanKaoud007/ForgeRust/blob/main/LICENSE) for applicable terms, including modpack inclusion and redistribution rules.

This repository is intended for documentation, bug reports, and performance feedback; it is not an open-source distribution of the mod.
