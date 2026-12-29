# DeadlockVN Toolkit (2026) — Source 2 FPS Autoexec, Pro Crosshairs, 138 Pro Settings CSV & Vietnamese Mod

> Clean, VAC-safe, zero-executable resource pack maintained by **[DeadlockVN](https://deadlockvn.io.vn)** (`EN` & `VI`).
> Every value is pulled from live Valve Source 2 client files and verified tournament setups — zero dead CS:GO cvars, zero DLL injection.

[![Live Hub](https://img.shields.io/badge/Live_App-deadlockvn.io.vn-e4ae3f?style=flat-square)](https://deadlockvn.io.vn)
[![Pro Settings](https://img.shields.io/badge/Pro_Settings-138_Players-34d399?style=flat-square)](https://deadlockvn.io.vn/en/pro-settings)
[![ConVars](https://img.shields.io/badge/Source_2_ConVars-3%2C553-efe4cc?style=flat-square)](https://deadlockvn.io.vn/en/convars)

---

## What's Inside

| File | Description | Live Interactive Tool |
|---|---|---|
| [`autoexec-fps-netcode.cfg`](./autoexec-fps-netcode.cfg) | Verified Source 2 Deadlock-only FPS & low-jitter netcode config | [3,553 ConVars Studio](https://deadlockvn.io.vn/en/convars) |
| [`crosshairs-pro-dl-codes.md`](./crosshairs-pro-dl-codes.md) | 1-click native Valve `DL.*` crosshair codes (MikaelS1, Hydration, Vegas, Lefaa, Shroud…) | [80+ Pro Crosshairs](https://deadlockvn.io.vn/en/crosshairs) |
| [`pro-settings-138.csv`](./pro-settings-138.csv) | Open CSV dataset of 138 Deadlock Pros & FPS Legends (DPI, Sens, eDPI, cm/360°, Mouse, Keyboard, Monitor) | [138 Pro Settings + `m_yaw 0.044°` Converter](https://deadlockvn.io.vn/en/pro-settings) |
| **Vietnamese Localization v17** | 25 original Valve fonts extended to 134/134 Vietnamese glyphs, 100% UI/Shop/44 Heroes, 45,961 VO subtitles (1-Click Grimoire `.vpk`) | [Download Việt Hóa v17](https://deadlockvn.io.vn/vi/viet-hoa) |

---

## 138-Pro Settings & Gear Census Snapshot

![Deadlock 138 Pro Settings & Gear Census](https://deadlockvn.io.vn/api/pro-settings/census.svg?lang=en)

- **Native Deadlock Yaw:** `m_yaw = 0.044°` (exactly `2×` CS2/Apex).
  - CS2 / Apex → `Deadlock Sens = Old Sens ÷ 2`
  - Valorant → `Deadlock Sens = Valorant Sens × 1.5909`
  - Overwatch 2 → `Deadlock Sens = OW2 Sens × 0.15`
- **Interactive Converter & Autoexec Generator:** https://deadlockvn.io.vn/en/pro-settings

---

## Embeddable Widgets (for Streamers, Blogs & Discord Guides)

**Mini Deadlock Sensitivity Converter (`m_yaw 0.044°`):**
```html
<iframe src="https://deadlockvn.io.vn/embed/sens?lang=en" width="460" height="225" style="border:0;border-radius:6px;overflow:hidden" loading="lazy"></iframe>
```

**Pro Player Settings Card (replace `mikaels1` with any of 138 slugs):**
```html
<iframe src="https://deadlockvn.io.vn/embed/pro/mikaels1?lang=en" width="460" height="235" style="border:0;border-radius:6px;overflow:hidden" loading="lazy"></iframe>
```

---

## Quick Install (`autoexec.cfg`)
1. Copy `autoexec-fps-netcode.cfg` to:
   `Steam\steamapps\common\Deadlock\game\citadel\cfg\autoexec.cfg`
2. In Steam → Deadlock → **Properties → Launch Options**, add:
   `+exec autoexec.cfg`

---

## More Free Browser Tools (100% VAC-Safe)
- **Live 44-Hero Meta & Ban Rates:** https://deadlockvn.io.vn/en/meta
- **How to Counter Every Hero (31.4M Purchases):** https://deadlockvn.io.vn/en/counter
- **No-Upload Valve Replay Audit (`demo_gototick`) & 2D Minimap:** https://deadlockvn.io.vn/en/check · https://deadlockvn.io.vn/en/replay
- **Live 12P Lobby Scout:** https://deadlockvn.io.vn/en/live-checker
