# ExileHUD Lite 2 — Overwolf-Free Native Win32 Overlay for Path of Exile 2 (V1.5)

[![Get ExileHUD Lite 2 V1.5 on itch.io](https://img.shields.io/badge/Get_V1.5_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![V1.5 Major Update](https://img.shields.io/badge/Release-V1.5_Major_Update-FF6B00?style=for-the-badge)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![Platform Windows 10/11](https://img.shields.io/badge/Platform-Windows_10%2F11_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GGG ToS Safe](https://img.shields.io/badge/GGG_ToS_Safe-100%25_Zero_Memory_Reading-2EA44F?style=for-the-badge)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GitHub Issues](https://img.shields.io/badge/Feedback_%26_Support-GitHub_Issues-24292F?style=for-the-badge&logo=github)](https://github.com/Aa8601213213/exilehud-lite-2/issues)

> **V1.5 Major Update Live:** **77-Zone Auto Wall-Hugging Layout & Quest Compass via `Client.txt`**, **1-Click 4-Tier Dynamic `.filter` Loot Filter Studio**, **Visual Control Dock + Native Win32 System Tray Menu**, **38 Spirit/Passive Tracker**, **Anti-Price-Fixer DPS Pricer**, and **100% Zero Memory Reading** (`<35 MB` RAM, `0.0%` Combat CPU).

![ExileHUD Lite 2 V1.5 — 77-Zone Layout Compass, 4-Tier Loot Filter Studio & Native Win32 HUD](./itch_v15_banner_1280x720.png)

👉 **[Download ExileHUD Lite 2 V1.5 on itch.io ($7.99 One-Time)](https://yjynkiaw.itch.io/exilehud-lite-2)**

---

## 🔥 What's New in V1.5 Major Update

- **77-Zone Auto Wall-Hugging Layout & Quest Compass via `Client.txt`**
  - Automatically tails your read-only `Client.txt` log on every zone transition across **77 campaign & endgame zones** and flashes exact wall-hugging routing directions (left/right wall, clock-face quadrant, and objective/boss callouts) so you stop running empty full-map circles.
- **1-Click 4-Tier Dynamic `.filter` Loot Filter Studio**
  - Built-in loot filter generator creates clean, ready-to-load `.filter` presets across **4 strictness tiers** (*League Start*, *Campaign Rush*, *Early Mapping*, *Strict Endgame*) directly inside your Path of Exile 2 filter directory in one click.
- **Visual Control Dock + Native Win32 System Tray Menu**
  - Launching the standalone `.exe` before opening Path of Exile 2 immediately surfaces a compact **Visual Control Dock** plus a **Native Win32 System Tray Menu**—letting you verify launch status at a glance, generate loot filters, toggle hotkeys/language, and exit cleanly without guessing.
- **38 Spirit/Passive Tracker**
  - Tracks all **38 permanent Act 1–6 power rewards** (including `+30 Spirit` bosses, `+2 Weapon Set Skill Points`, and permanent elemental resistance bonuses) automatically as you progress.
- **Anti-Price-Fixer DPS Pricer**
  - Uses **IQM (Interquartile Mean) & IQR statistical outlier filtering** plus stale zombie-listing pruning (`>14 days`) to strip fake 1-Exalt price-fixer bait while calculating exact **pDPS / eDPS** and **Weapon DPS Upgrade %** (`Ctrl+C` / `Alt+D`).
- **100% Zero Memory Reading (GGG ToS Safe)**
  - Strictly **0 bytes** of PoE2 process memory read or written, **0 DLL injections**, **0 kernel drivers**, and **0 automated keystrokes/macros**.

👉 **[Get V1.5 Portable Binary on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

---

## Why ExileHUD Lite 2?

Most Path of Exile 2 overlays ship wrapped inside **Overwolf** or **Electron/Chromium**, eating **600 MB – 950 MB+ of RAM**, injecting background telemetry/ads, stalling for **6+ seconds** on launch, and triggering frame-time micro-stutters inside dense Breaches, Delirium mirrors, and endgame bosses. Worse yet, standard price checkers blindly sort by the lowest listing—letting **1-Exalt price-fixers** trick players into underpricing high-value drops.

**ExileHUD Lite 2 V1.5** is built from the ground up as a featherweight **Native Win32 + GDI+ layered click-through overlay**:
- **31 MB typical RAM** (`<35 MB` total footprint — lighter than a single browser tab)
- **0.0% Combat CPU overhead** (smart idle-only polling pauses background work in combat)
- **0.3s cold launch** (standalone portable Windows tool, zero installers, zero ads, zero subscriptions)
- **One-time `$7.99` license** on itch.io (includes V1.5 and all v2.x league updates)

---

## Core Modules in V1.5

### 1. 77-Zone Auto Wall-Hugging Layout & Quest Compass (`Client.txt`)
- Watches local read-only `Client.txt` zone transitions with zero hooks into the game client.
- Surfaces directional wall-hugging rules, exit quadrants, and priority quest/boss cues across 77 campaign & endgame layouts.

### 2. 1-Click 4-Tier Dynamic `.filter` Loot Filter Studio
- Generates clean, customizable `.filter` files across 4 progression strictness tiers straight into your PoE2 Documents filter folder—ready to select in-game without external websites.

### 3. Visual Control Dock + Native Win32 System Tray Menu
- Works cleanly both before PoE2 launches (pre-launch Visual Control Dock) and in-game (`WS_EX_TRANSPARENT` click-through HUD + Win32 tray icon for quick actions, hotkeys, and clean exit).

### 4. 38 Spirit/Passive Tracker (Acts 1–6)
- Tracks all 38 permanent character power rewards across Acts 1–6—including `+30 Spirit` bosses (*Freythorn — The King in the Mists*, *Azak Bog — Ignagduk*), `+2 Weapon Set Skill Points`, and permanent elemental resistance bonuses.

### 5. Anti-Price-Fixer DPS Pricer (`Ctrl+C` / `Alt+D`)
- Pulls instant fair-value estimates on `Ctrl+C` using **IQM/IQR outlier rejection** and stale-listing pruning (`>14 days`) to defeat 1-Exalt price-fixers.
- Computes exact **pDPS / eDPS** locally and shows **Weapon DPS Upgrade %** against your equipped weapon (`Alt+D`).

### 6. Instance Server Drift & Packet-Loss Guard
- Correlates `Client.txt` gateway logs with passive Windows `iphlpapi.GetExtendedTcpTable` socket telemetry on PoE2 ports (`20000–25000`) plus a 12-sample sliding RTT/jitter/packet-loss window—alerting you the moment **`CA -> TX Drift Detected!`** occurs so you can re-open a clean instance.

---

## Real-World Benchmark: Overwolf vs. ExileHUD Lite 2

![Why Players Ditch Overwolf for ExileHUD Lite 2](./itch_comparison_1280x720.png)

| Metric | Bloated Overwolf / Electron Apps | **ExileHUD Lite 2 V1.5** |
| :--- | :--- | :--- |
| **Memory Usage (RAM)** | 600 MB – 950 MB+ (640 MB typical) | **`<35 MB` (31 MB typical)** |
| **Combat CPU Impact** | 3% – 6% (4.8% typical frame drops) | **`0.0% Combat CPU`** |
| **Cold Startup Time** | ~6.2 sec | **`0.3 sec`** |
| **Campaign Routing** | Alt-tabbing to external wikis | **77-Zone Auto Wall-Hugging & Quest Compass** |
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

**Q: Where do I download ExileHUD Lite 2 V1.5?**  
Exclusively on itch.io (no subscription, instant download, all v2.x league updates included):  
👉 **[Get ExileHUD Lite 2 V1.5 on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

**Q: Found a bug, new league mod, or area edge case?**  
Open a ticket in **[GitHub Issues](https://github.com/Aa8601213213/exilehud-lite-2/issues)** with your PoE2 version and item text/screenshot—we ship fast league updates.

---

<div align="center">

### Ready to upgrade to V1.5 and ditch Overwolf bloat?

[![Get ExileHUD Lite 2 V1.5 on itch.io](https://img.shields.io/badge/Get_ExileHUD_Lite_2_V1.5_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)

</div>
