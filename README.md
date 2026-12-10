# ExileHUD Lite 2 — Overwolf-Free Native Win32 Overlay for Path of Exile 2

[![Get ExileHUD Lite 2 on itch.io](https://img.shields.io/badge/Get_ExileHUD_Lite_2_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![Platform Windows 10/11](https://img.shields.io/badge/Platform-Windows_10%2F11_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GGG ToS Safe](https://img.shields.io/badge/GGG_ToS_Safe-0_Bytes_Memory_Access-2EA44F?style=for-the-badge)](https://yjynkiaw.itch.io/exilehud-lite-2)
[![GitHub Issues](https://img.shields.io/badge/Feedback_%26_Support-GitHub_Issues-24292F?style=for-the-badge&logo=github)](https://github.com/Aa8601213213/exilehud-lite-2/issues)

> **Ultra-light ~10 MB standalone native Win32 companion overlay for Path of Exile 2.**  
> **No Overwolf. No Electron. `<35 MB` RAM. `0.0%` Combat CPU. `0` Bytes Game Memory Access.**

![ExileHUD Lite 2 — 4-in-1 Native Win32 HUD](./itch_banner_1280x720.png)

---

## Why ExileHUD Lite 2?

Most Path of Exile 2 trade overlays ship wrapped inside **Overwolf** or **Electron/Chromium**, eating **600 MB – 950 MB+ of RAM**, injecting background telemetry/ads, stalling for **6+ seconds** on launch, and triggering frame-time micro-stutters inside dense Breaches, Delirium mirrors, and endgame bosses. Worse yet, standard price checkers blindly sort by the lowest listing—letting **1-Exalt price-fixers** trick players into underpricing high-value drops.

**ExileHUD Lite 2** is built from the ground up as a featherweight **Native Win32 + GDI+ layered click-through overlay**:
- **31 MB typical RAM** (`<35 MB` total footprint — lighter than a single browser tab)
- **0.0% Combat CPU overhead** (smart idle-only polling pauses background work in combat)
- **0.3s cold launch** (standalone portable Windows tool, zero installers, zero ads, zero subscriptions)
- **One-time `$7.99` license** on itch.io (includes all v2.x league patches)

👉 **[Download ExileHUD Lite 2 on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

---

## 4 Integrated Side-Channel Modules

### 1. Anti-Price-Fixer Trade Check & Weapon DPS Upgrade % (`Ctrl+C` / `Alt+D`)
- Press `Ctrl+C` on any item in Path of Exile 2 to pull an instant fair-value market estimate.
- Applies an **IQM (Interquartile Mean) & IQR statistical outlier filter** plus stale zombie-listing pruning (`>14 days`) to strip fake **1-Exalt price-fixer bait** automatically.
- Computes exact **pDPS / eDPS** locally and shows your **Weapon DPS Upgrade %** against your currently equipped weapon (`Alt+D` instant compare).

### 2. Act 1–6 Permanent Spirit & Skill Point Checklist
- Automatically tails your local read-only `Client.txt` log to detect zone transitions and quest milestones—no manual ticking required.
- Tracks every permanent character power reward across **Acts 1–6**, including `+30 Spirit` bosses (e.g., *Freythorn — The King in the Mists*, *Azak Bog — Ignagduk*), `+2 Weapon Set Skill Points`, and permanent elemental resistance bonuses.

### 3. Instance Server Drift & Packet-Loss Guard
- Path of Exile 2 silently reroutes instances to distant backup datacenters when regional servers saturate (e.g., picking **California** at login, then getting placed on a **Texas** map instance with a sudden 118 ms spike).
- Correlates `Client.txt` gateway logs with Windows `iphlpapi.GetExtendedTcpTable` socket telemetry on active PoE2 ports (`20000–25000`) plus a 12-sample sliding RTT/jitter/packet-loss window—alerting you the moment **`CA -> TX Drift Detected!`** occurs so you can re-open a clean instance.

### 4. Pure Native Win32 Click-Through HUD (`WS_EX_TRANSPARENT`)
- Uses native Windows `WS_POPUP` + `WS_EX_TOPMOST | WS_EX_TRANSPARENT | WS_EX_TOOLWINDOW | WS_EX_LAYERED | WS_EX_NOACTIVATE` with GDI+ `UpdateLayeredWindow`.
- Never steals focus, never blocks mouse clicks, and leaves zero Chromium/Overwolf background services running when closed.

---

## Real-World Benchmark: Overwolf vs. ExileHUD Lite 2

![Why Players Ditch Overwolf for ExileHUD Lite 2](./itch_comparison_1280x720.png)

| Metric | Bloated Overwolf / Electron Apps | **ExileHUD Lite 2** |
| :--- | :--- | :--- |
| **Memory Usage (RAM)** | 600 MB – 950 MB+ (640 MB typical) | **`<35 MB` (31 MB typical)** |
| **Combat CPU Impact** | 3% – 6% (4.8% typical frame drops) | **`0.0% Combat CPU`** |
| **Cold Startup Time** | ~6.2 sec | **`0.3 sec`** |
| **Price-Fixer Protection** | Shows manipulated 1-Exalt floors | **IQM outlier filter strips fake bait** |
| **Runtime & Bloat** | Mandatory Overwolf + Chromium + Ads | **Standalone Portable Win32 (~10 MB)** |
| **Game Memory Access** | Varies / Heavy Hooks | **`0 Bytes` Read / Write** |
| **Pricing Model** | Ads / Telemetry / Subscriptions | **$7.99 One-Time Purchase (itch.io)** |

---

## 100% GGG Terms of Service Safe — Zero Memory Access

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
- **Dependencies:** None — standalone portable package, no Overwolf, no Electron, no .NET bloat

---

## Quick FAQ

**Q: Can ExileHUD Lite 2 get my Path of Exile 2 account banned?**  
No. It performs zero game memory reads/writes, zero DLL injection, and zero input automation—100% aligned with Grinding Gear Games' third-party tool policy.

**Q: Why does Windows SmartScreen sometimes warn on indie Win32 tools?**  
Standalone indie builds do not pay for an expensive EV code-signing certificate. Click **More info → Run anyway** (no admin privileges or kernel drivers required).

**Q: Where do I download ExileHUD Lite 2?**  
Right here on itch.io (no subscription, instant download, all v2.x league updates included):  
👉 **[Get ExileHUD Lite 2 on itch.io ($7.99)](https://yjynkiaw.itch.io/exilehud-lite-2)**

**Q: Found a bug, new league mod, or area edge case?**  
Open a ticket in **[GitHub Issues](https://github.com/Aa8601213213/exilehud-lite-2/issues)** with your PoE2 version and item text/screenshot—we ship fast league updates.

---

<div align="center">

### Ready to ditch Overwolf bloat?

[![Get ExileHUD Lite 2 on itch.io](https://img.shields.io/badge/Download_ExileHUD_Lite_2_on_itch.io-%247.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/exilehud-lite-2)

</div>
