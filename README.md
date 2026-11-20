# ForgeRust

Official project page and issue tracker for **ForgeRust** (NeoForge Minecraft 1.21.1).

> **License Notice:** ForgeRust is distributed under **All Rights Reserved**. This repository is for releases information, documentation, bug reports, and performance feedback; source code is not published here.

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
