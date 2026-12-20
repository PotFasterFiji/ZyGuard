# ZyGuard Lens

**A Windows anti-cheat scanner for Minecraft staff reviews.** ZyGuard Lens examines a running Java session for cheat-client signatures, suspicious mods, injected native code, and macro indicators, then saves the evidence for staff review.

[**Download the latest EXE**](https://github.com/PotFasterFiji/ZyGuard/releases/latest) · [Release history](https://github.com/PotFasterFiji/ZyGuard/releases)

## Get started

1. Download **Zyguard-Lens.exe** from the latest release.
2. Run it and accept the Windows administrator prompt.
3. Select the Minecraft Java process and click **Scan**.
4. Expand findings to review their evidence, severity, and explanation.

Reports are saved as **HTML, JSON (`report.json`), `class-provenance.json`, text, and `evidence-bundle.zip`** in the `reports` folder beside the EXE. Review evidence in context before taking action against a player.

## What it reviews

| Area | Review capabilities |
| --- | --- |
| **Client signatures** | Memory strings, class names, mod archives, and bounded live JVM constant pools; selected decoded literals retain their class attribution. |
| **Injectable clients** | Private executable memory, validated PE headers, headerless indicators, DLL-copy samples, hook destinations, and thread evidence grouped by allocation. |
| **Module ownership** | Fresh module snapshots, direct PEB entries, mapped-image backing files, and available JVM native-library information. |
| **JVM provenance** | Class loaders, code sources, runtime class changes, and source JAR identity. |
| **Macros** | Optional mouse-button timing capture, supplied mouse-profile exports, and server replay comparisons. |
| **Web device settings** | Supplied browser HID/USB permission settings and profile origins provide review context. Website access or a permission alone does not establish macro use. |
| **Windows artifacts** | Available process, executable identity, history, and security-event evidence. Availability and scan limits appear in the report. |
| **Staff workflow** | Severity filters, expandable evidence, report export, watch mode, and seven appearance options. |

## Latest update — v2.0.2

- **Compact, readable `report.json`:** `classProvenance` is now written to `class-provenance.json` (and bundled inside `evidence-bundle.zip`) instead of inflating `report.json`.
- **LWJGL native JAR validation:** official LWJGL native archives (`.dll`, `.so`, `.dylib`) are recognized when their vendor/platform manifest and `META-INF/*.sha1` sidecar digest match; missing or mismatched digests are still flagged.
- **KotlinX Coroutines agent recognition:** JetBrains `kotlinx-coroutines-core` DebugProbes manifests/APIs are recognized only when both manifest metadata and expected `kotlinx.coroutines` classes match.
- **Additional false-positive fixes:** added `shaderc` to known legitimate native names; excluded `.fabric/processedMods` and `.fabric/remappedJars` from external JAR memory references; scoped exceptions for `me.steinborn.krypton.*`, `com.deathmotion.marlowcrystal.*`, MixinExtras generated ref classes, and `MCSS-Scanner-Tests-*` temp executables.
- **EXE SHA-256:** `d029792277ac60ed88408d312d3c61c619d826fab7e375b365d70b0cde9b1caf` (standalone build with embedded `ClassBytesAgent.dll` verified).

## Requirements

- Windows 10 or 11, **64-bit**.
- .NET Framework **4.8**.
- Administrator access for process inspection.
- A compatible **JDK with `jcmd`** for live JVM diagnostics. Checks that cannot run are reported as unavailable.

Download and distribute **Zyguard-Lens.exe** by itself. Optional custom rules and staff-supplied exports can be placed beside it when needed.

## Reading results

Findings are grouped into **Critical**, **High**, **Medium**, and **Info**. Evidence scores are rule-based scores, not probabilities. A name, string, unusual allocation, device permission, or missing inventory entry can have legitimate explanations. Check the class, file, address, and related evidence before making a decision.

The scanner reports incomplete coverage. It cannot guarantee detection of every cheat, hardware macro, or external device. Collected reports can contain local paths and session details; review them before sharing.

## Distribution

This public repository hosts release documentation and downloadable executables. Internal build files and scanner name maps are kept out of the public repository. Release assets include a SHA-256 checksum for verifying downloads.

Built by **PotFasterFiji** and **xkzuto**.
