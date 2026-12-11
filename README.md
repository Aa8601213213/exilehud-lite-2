# ExileHUD Lite 2 — Overwolf-Free Native Win32 Overlay for Path of Exile 2 (V1.6 Visual Redesign)

[![Get ExileHUD Lite 2 V1.6 on itch.io](https://img.shields.io/badge/Get_V1.6_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![V1.6 Visual Redesign](https://img.shields.io/badge/Release-V1.6_Visual_Redesign-FF6B00?style=for-the-badge)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![Platform Windows 10/11](https://img.shields.io/badge/Platform-Windows_10%2F11_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GGG ToS Safe](https://img.shields.io/badge/GGG_ToS_Safe-100%25_Zero_Memory_Reading-2EA44F?style=for-the-badge)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GitHub Issues](https://img.shields.io/badge/Feedback_%26_Support-GitHub_Issues-24292F?style=for-the-badge&logo=github)](https://github.com/Aa8601213213/exilehud-lite-2/issues)

> **V1.6 Visual Redesign Live:** **77 Hand-Drawn Static Zone Layout & Boss-Area Schematics**, **4-Tab Beginner 3-Step Visual Control Dock**, **Mini Overlay Schematic**, **1-Click 4-Tier `.filter` Loot Filter Studio**, **38 Spirit/Passive Tracker**, **Anti-Price-Fixer DPS Pricer**, and **100% Zero Memory Reading** (`<35 MB` RAM, `0.0%` Combat CPU).

![ExileHUD Lite 2 V1.6 — 77 Hand-Drawn Zone Schematics & 3-Step Visual Control Dock](./itch_v16_banner_1280x720.png)

👉 **[Download ExileHUD Lite 2 V1.6 on itch.io ($7.99 One-Time)](https://yjynkiaw.itch.io/exilehud-lite-2)**

---

## 🔥 What's New in V1.6 — Major Visual Redesign

V1.6 replaces technical toggles with a beginner-friendly visual experience while keeping **0 Bytes Game Memory Reading** and **0.0% Combat CPU**:

- **77 Hand-Drawn Static Zone Layout & Boss-Area Schematics**
  - Dark-parchment visual schematics covering all **77 campaign & cruel zones**—marking **Gold Dashed Wall-Hug Routes**, red-ringed **BOSS Common Spawn Areas**, green-starred **+30 Permanent Spirit Zones**, and **Cyan Exit Portals**.
  - Auto-switches in real time via read-only `Client.txt` + renders as a **Mini Overlay Schematic** in-game so you never have to alt-tab to web guides.
- **4-Tab Beginner 3-Step Visual Control Dock + Native Win32 System Tray Guardian**
  - Go from download to in-game overlay in three visual clicks:
    1. **Step 1 — Borderless Fullscreen Check** (verifies `WS_EX_TRANSPARENT` click-through readiness)
    2. **Step 2 — 1-Click Live Preview & Hotkeys (`F9`)**
    3. **Step 3 — Minimize to System Tray Guardian** (`0.0%` Combat CPU silent standby)
- **1-Click 4-Tier Dynamic `.filter` Loot Filter Studio**
  - Deploy `[T1] Campaign`, `[T2] Early Maps`, `[T3] Speed Farm`, or `[T4] Strict Endgame` loot filters with custom currency beams & drop alerts straight into `Documents\My Games\Path of Exile 2` in one click.
- **38 Spirit & Permanent Skill Point Tracker (`Alt+D`)**
  - Automatically tracks all **38 permanent Act 1–6 rewards** (`+30 Spirit` bosses, `+2 Weapon Set Skill Points`, permanent elemental resistances).
- **Anti-Price-Fixer IQM Trade Check & Weapon DPS % (`Ctrl+C`)**
  - Statistical **IQM / IQR outlier filter** + stale-listing pruning (`>14 days`) strips fake 1-Exalt price-fixer bait while calculating exact **pDPS / eDPS** and **Weapon DPS Upgrade %** (EN / ZH-TW / ZH-CN).
- **100% Zero Memory Reading (GGG ToS Safe)**
  - Strictly **0 bytes** read/written from PoE2 process memory, **0 DLL injections**, **0 kernel drivers**, and **0 automated keystrokes/macros**.

👉 **[Get V1.6 Portable Binary on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

---

## Why ExileHUD Lite 2?

Most Path of Exile 2 overlays ship wrapped inside **Overwolf** or **Electron/Chromium**, eating **600 MB – 950 MB+ of RAM**, injecting background telemetry/ads, stalling for **6+ seconds** on launch, and triggering frame-time micro-stutters inside dense Breaches, Delirium mirrors, and endgame bosses. Worse yet, standard price checkers blindly sort by the lowest listing—letting **1-Exalt price-fixers** trick players into underpricing high-value drops.

**ExileHUD Lite 2 V1.6** is built from the ground up as a featherweight **Native Win32 + GDI+ layered click-through overlay**:
- **31 MB typical RAM** (`<35 MB` total footprint — lighter than a single browser tab)
- **0.0% Combat CPU overhead** (smart idle-only polling pauses background work in combat)
- **0.3s cold launch** (standalone portable Windows tool, zero installers, zero ads, zero subscriptions)
- **One-time `$7.99` license** on itch.io (includes V1.6 and all v2.x league updates)

---

## Core Modules in V1.6

1. **77-Zone Hand-Drawn Static Schematic & Mini Overlay Compass** (`Client.txt` read-only watcher)
2. **4-Tab Beginner 3-Step Visual Control Dock & System Tray Menu** (Borderless check, live preview, tray guardian)
3. **1-Click 4-Tier `.filter` Studio** (`[T1]`–`[T4]` presets written straight to PoE2 filter folder)
4. **38 Permanent Spirit & Skill Point Tracker** (`Alt+D` quick mark)
5. **Anti-Price-Fixer IQM Trade Check & Weapon DPS %** (`Ctrl+C`, EN / ZH-TW / ZH-CN)
6. **Instance Server Drift & Packet-Loss Guard** (passive `iphlpapi.GetExtendedTcpTable` telemetry alerts on **`CA -> TX Drift Detected!`**)

---

## Real-World Benchmark: Overwolf vs. ExileHUD Lite 2

![Why Players Ditch Overwolf for ExileHUD Lite 2](./itch_comparison_1280x720.png)

| Metric | Bloated Overwolf / Electron Apps | **ExileHUD Lite 2 V1.6** |
| :--- | :--- | :--- |
| **Memory Usage (RAM)** | 600 MB – 950 MB+ (640 MB typical) | **`<35 MB` (31 MB typical)** |
| **Combat CPU Impact** | 3% – 6% (4.8% typical frame drops) | **`0.0% Combat CPU`** |
| **Cold Startup Time** | ~6.2 sec | **`0.3 sec`** |
| **Campaign Routing** | Alt-tabbing to external wikis | **77 Hand-Drawn Zone & Boss Schematics** |
| **Onboarding & UI** | Complex JSON / hidden hotkeys | **3-Step Beginner Visual Control Dock** |
| **Loot Filters** | Manual web sync / heavy updaters | **1-Click 4-Tier Dynamic `.filter` Studio** |
| **Price-Fixer Protection** | Shows manipulated 1-Exalt floors | **IQM/IQR Anti-Price-Fixer DPS Pricer** |
| **Game Memory Access** | Varies / Heavy Hooks | **`100% Zero Memory Reading (0 Bytes)`** |
| **Pricing Model** | Ads / Telemetry / Subscriptions | **$7.99 One-Time Purchase (itch.io)** |

---

## 100% GGG Terms of Service Safe — Zero Memory Reading

ExileHUD Lite 2 is engineered strictly as a **passive side-channel companion**:
- **0 bytes** read from or written to Path of Exile 2 process memory (`ReadProcessMemory` / `WriteProcessMemory` are never used).
- **0 DLL injections** and **0 kernel drivers**.
- **0 automated keystrokes, clickers, or macro inputs**.
- **Only 3 standard OS/file inputs**:
  1. Windows Clipboard text (`CF_UNICODETEXT` on manual `Ctrl+C`)
  2. Read-only tailing of PoE2's official `Client.txt` log file
  3. Passive OS TCP socket endpoint inspection (`iphlpapi.GetExtendedTcpTable`)

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **PoE2 Display Mode:** **Windowed Fullscreen (Borderless)** (required so the click-through Win32 HUD floats cleanly on top)
- **Dependencies:** None — standalone portable Win32 executable, no Overwolf, no Electron, no .NET bloat

---

## Quick FAQ

**Q: Can ExileHUD Lite 2 get my Path of Exile 2 account banned?**  
No. It performs 100% zero game memory reading/writing, zero DLL injection, and zero input automation—fully aligned with Grinding Gear Games' third-party tool policy.

**Q: Why does Windows SmartScreen sometimes warn on indie Win32 tools?**  
Standalone indie builds do not pay for an expensive EV code-signing certificate. Click **More info → Run anyway** (no admin privileges or kernel drivers required).

**Q: Where do I download ExileHUD Lite 2 V1.6?**  
Exclusively on itch.io (no subscription, instant download, all v2.x league updates included):  
👉 **[Get ExileHUD Lite 2 V1.6 on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

**Q: Found a bug, new league mod, or area edge case?**  
Open a ticket in **[GitHub Issues](https://github.com/Aa8601213213/exilehud-lite-2/issues)** with your PoE2 version and item text/screenshot—we ship fast league updates.

---

<div align="center">

### Ready to upgrade to V1.6 Visual Redesign and ditch Overwolf bloat?

[![Get ExileHUD Lite 2 V1.6 on itch.io](https://img.shields.io/badge/Get_ExileHUD_Lite_2_V1.6_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)

</div>
