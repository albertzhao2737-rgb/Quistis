# [PC Remaster / Android / 13 PC] Quistis v1.180 — FF8 patch editor & usage guide

**Download: [Releases](https://github.com/albertzhao2737-rgb/Quistis/releases)**

Hi everyone,

Quistis is a single-file Windows patch editor for FINAL FANTASY VIII. It applies documented, byte-validated patches to the game files, with automatic backup and one-click revert. **v1.180 (2027-01-02)** is the current build.

It is not a game-file mod by itself: it edits your own copy of the game, checks every site against the expected original bytes first, and refuses (rather than corrupts) when the target is a version it does not know.

---

## Supported targets (three independent platforms)

| Target | File | Notes |
|---|---|---|
| **19 PC** | `FFVIII_EFIGS.dll` (Steam Remastered, PC EFIGS) | 32-bit PE. The Japanese DLL is not supported (the tool refuses it). |
| **19 Android** | `libguardianEFIGS.so` (Remastered, Android EFIGS, ARM64) | Patches the .so, then re-packs and re-signs an APK. Device layout and BlueStacks/emulator layout are different — the tool picks the right one. |
| **13 PC** | `FF8_EN.exe` (FINAL FANTASY VIII Steam 2013, 1.0.11, 32-bit) | Offsets are bound to this exe build; unknown builds are refused. |

Patch tables, offsets and detection are per-platform. Do not mix them.

---

## What is in it

### 19 PC — FFVIII_EFIGS.dll

- **Damage cap 9999 → 60000** (all clamp sites + cap selector)
- **Cover**: damage-taken % (can be tuned 0 / 25 / 50 / …), trigger HP % , return damage multiplier (vanilla ÷4), 32-bit return-damage accumulation with 60000 clamp, pre-Cover accumulation option, 'wearer only' mode
- **Ability multipliers**: Angel Wing, Berserk, Darkside (damage) + Darkside self-damage mode (fixed K / % of MaxHP / original)
- **Renzokuken finisher odds**: RD / FC / BZ / LH weights, per-move adjustable
- **Default Hit**: fixed value, or 'follow the character panel Hit'; **cancel 'Hit 255 = guaranteed hit'**
- **Gunblade**: type 9 damage multiplier + type 10 hit/crit handling
- **Grudge (type 34)**: when used by the party, uses the caster's kill count
- **1 HP Damage (type 35)**: damage = missing HP × Power
- **Scan (type 12)**: target takes the next physical hit as VIT0 (one-shot)
- **Skill fixes (one switch)**: Aqua Breath / Bad Breath true all-target 11 hits, Shockwave Pulsar cap 44, Laser Eye multi-hit fix, limit-break record window expanded (80 slots)
- **Disable Cheats** (the 7 menu cheat entries) / **Disable Boost** (Battle Assist + No Encounter), keeping the built-in 3x speed
- **Speed multiplier: original ×B / 3x-on ×K** — includes countdown compensation, card-game logic and CG/movie pacing
- **Element damage formula** (three-platform new formula; element %, zombie-holy fallback, multi-element best)
- **ATB outrun fix** (ATB pauses while a party action is pending), status/GF timer init following the ATB speed K, auto-potion rule takeover, GF Boost per-press gain (four values: start / cap / danger reset / gain per press)

### 19 Android — libguardianEFIGS.so (EFIGS, ARM64)

The same core set (cap, Cover, Angel Wing / Berserk / Darkside / return damage, Renzokuken odds, default Hit, gunblade, Grudge, 1 HP Damage, Scan VIT0, Skill Fix, ATB hold, element formula, GF Boost, auto-potion, K-timers, boost disable, …) plus:

- **a_speed19** — the 3x speed patch: base multiplier B (3x off) / boost multiplier K (3x on), card logic, and CG 3x: video *and* the 3D character layer run in sync (12 hook sites)
- Device (APK) and emulator (BlueStacks / houdini) ELF layouts are separate — `bs` builds are not for real phones; the tool has a layout checker

### 13 PC — FF8_EN.exe (2013, 1.0.11)

- Damage cap 9999 → 60000 (10 clamp sites + selector)
- Berserk / Darkside / Angel Wing multipliers, Cover damage-taken % (0/50/100/200), return damage multiplier, return-damage 60000 clamp
- **Limit fix master switch** (Renzokuken no-RD, four finisher weights, hit-follow, true all-target multi-hit pools)
- Cover trigger HP T, Cover wearer-only damage reduction, Darkside self-damage fixed K
- Enemy 40-slot resistances (VIT0 + 20 extended slots copied into the battle copy)
- Grudge (type 34), 1 HP Damage (type 35), Scan VIT0
- **Attack-flag rework**: decouple the low two bits into independent flags (bit0 pierce / bit1 no-break / bit2 MedData), incl. MedData ×2
- **ATB outrun fix** (ATB and GF countdown stop while the player action is pending)
- **Auto-potion takeover** — smart nearest-heal selection, editable rule table (6 items), legacy 2-tier order (compatible mode)
- **Status / GF timer initial values follow K + ATB multiplier override**
- **Element damage formula** (new formula for 13 PC)
- **GF Boost** — start value / cap / danger reset / gain per press, all adjustable
- **Global speed multiplier (speed13)** — F1 hotkey toggle, B (F1 off) / K (F1 on), CG/Bink gate included

---

## Speed multipliers (the newest part — how they behave)

**19 PC — 'original ×B / 3x-on ×K'**
- B = the multiplier while the game's built-in 3x speed is **off** (default 2); K = while 3x is **on** (default 6).
- Scales the virtual clock (RDTSC + ms), sleep / wait durations, frame pacing, and keeps countdowns real-time; card logic and CG follow the same gate. In menus / when the game's own gate disables speed, it falls back to normal.
- Behaviour is the same as the built-in 3x feature, just with tunable B / K.

**13 PC — speed13 (F1 hotkey)**
- F1 toggles between **B (F1 off, default 2×)** and **K (F1 on, default 3×)**. B/K each 1..8 (default B=2, K=3).
- Mechanics: frame budget T of the main-loop pacer is divided by the active multiplier, and the elapsed-time value is scaled by the same factor (so the pacer's debt state machine stays consistent).
- CG: when F1 is on, the Bink `BinkWait` loop is skipped → the movie advances with the main loop (K×), together with the on-screen 3D characters. When F1 is off, BinkWait paces the movie itself → CG stays 1× (does not take the B multiplier).
- Measured on a 30.5 fps baseline field: F1 off → 59–60 loops/s (2×); F1 on → 91–97 loops/s (3×).
- The patch is a plain file patch: 4 hook sites + a new RWX `.spd13` section. It does **not** depend on the runtime 'F1 HiSPEED' booster some mods inject — if that booster is present, F1 also turns it on (the two add up).

---

## How to use

1. **Close the game.**
2. Run `Quistis.exe` (self-contained; no .NET install needed).
3. Pick the target type and the file (`.dll` / `.so` / `.exe`). The tool reads the file and ticks what is already applied, and fills in the values.
4. Tick features, set parameters, click **Apply → write file**. A backup is created automatically.
5. Android only: **Build APK**, then install it (re-signed; keep the OBB).
6. Revert: untick the item and Apply again, or use 'Restore from backup'.

**13 PC CLI example** (same actions as the GUI):
```
Quistis.exe --13-speed "FF8_EN.exe" 2 3      (B=2, K=3; F1 toggles)
Quistis.exe --13-speed-check "FF8_EN.exe"
Quistis.exe --13-speed-revert "FF8_EN.exe"
```

---

## Notes / limitations

- **19 PC**: EFIGS DLL only. The Japanese PC DLL has different offsets and is refused.
- **13 PC**: offsets are bound to the 2013 1.0.11 `FF8_EN.exe`. A different build → the check reports Unknown and nothing is written. Several features need a new PE section (`.qk13`, `.gfb13`, `.spd13`, …); they are refused in the 'runtime memory only' mode (they need a permanent write).
- **19 Android**: after patching the .so you must rebuild/re-sign the APK; a plain .so copy on disk changes nothing on the phone. Emulator (bs) and device ELF layouts are different — do not cross them.
- The 19 PC / 19 Android / 13 PC patch tables are separate; a patch from one platform will never validate on another.
- Anything with a new code section should be applied while the game is closed.
- Version-bound: if the game is ever updated, hooks must be re-located.

---

## Recent changes (highlights)

- **v1.157–v1.172** — 19 PC speed patch rebuilt with base B / boost K; 19 Android a_speed19: CG 3x (video + character sync), card logic, countdown compensation; calibration passes.
- **v1.173** — GF Boost: four adjustable values (start / cap / danger reset / per-press gain) on all three platforms.
- **v1.174–v1.179** — 13 PC **speed13**: F1 hotkey B/K; CG/Bink gate (3x off = CG 1×, on = CG + characters K×); elapsed-time scaling for a stable pacer; `.spd13` section made RWX (fix for the access violation when the section was read-only).
- **v1.180** — element formula (all three platforms): fixed the magic percent guard that compared the attacker battle slot (`0x1D27AD8`) instead of the command type (`0x1D27AD9`). It made the 4th enemy in a 4-enemy battle (slot 6) deal 0 with elemental magic (status effects still landed); party slots 0/1 with a 0% magic override were also mis-evaluated. Android action-id offset adjusted (`#0x1c` → `#0x1b`). Emulator tests now write command type and attacker slot separately; no other element-formula bugs found.
- **v1.147–v1.156** — new element damage formula on all three platforms; Cover wearer-only + heal protection; attack-flag rework.
- **v1.145–v1.146** — 13 PC auto-potion takeover + status/GF timer init following K + ATB multiplier override.
- **v1.128–v1.144** — 19 PC auto-potion (smart nearest heal) + K-timers; 19 Android auto-potion / K-timers; UI: two-pane layout, column-first flow with horizontal scroll.

---

## Credits / disclaimer

- Author: J·Z. Thanks to the Qhimm community and to the authors of the Battle Mechanics FAQ, Doomtrain, Carbuncle and the FF8 Modding Wiki.
- For use with a legally owned copy of the game. No game files or copyrighted assets are included. This tool does not circumvent any DRM.
- Feedback / bug reports welcome — please mention your game version (19 PC / 19 Android / 13 PC), the file and what you did.

---

## Support / Links

- Bilibili: [space.bilibili.com/21594](https://space.bilibili.com/21594)
- AcFun: [acfun.cn/u/94407](https://www.acfun.cn/u/94407)
- Patreon: [patreon.com/c/Jessica_zhao](https://www.patreon.com/c/Jessica_zhao)

---

## License

Apache License 2.0 — see [LICENSE](LICENSE).
