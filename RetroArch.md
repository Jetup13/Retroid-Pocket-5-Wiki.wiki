# RetroAchievements 

RetroAchievements are achievements for retro games. Simply create an account with [RetroAchievements](http://retroachievements.org/) and sign in on RetroArch.

`RetroArch > Settings > Achievements > On`

<details>
<summary>Cores that support RetroAchievements</summary>
<br>

System|Core(s)
:-----|:-----
3DO Interactive Multiplayer|Opera
Amstrad CPC|Caprice32
Arcade|Final Burn Neo, Final Burn Alpha, Flycast
Arduboy|arduous
Atari 2600|Stella
Atari 7800|ProSystem
Atari Jaguar|Virtual Jaguar
Atari Lynx|Beetle Lynx, Handy
Bandai WonderSwan|Beetle WonderSwan
Bandai WonderSwan Color|Beetle WonderSwan
Coleco Vision|blueMSX
Magnavox Odyssey 2|O2EM
Mattel Intellivision|FreeIntv
MSX|blueMSX
NEC PC Engine|Beetle PCE Fast, Beetle SuperGrafx
NEC PC-FX|Beetle PC-FX
Nintendo 64|Mupen64Plus-Next, ParaLLEI
Nintendo DS|DeSmuME, melonDS
Nintendo Entertainment System|FCEUmm, Messen, QuickNES
Nintendo GameBoy Advance|gpSP, mGBA, VBA Next, VBA-M
Nintendo GameBoy|Gambatte, Gearboy, mGBA, VBA-M
Nintendo GameBoy Color|Gambatte, Gearboy, mGBA, VBA-M
Nintendo Virtual Boy|Beetle VB
Pokemon Mini|PokeMini
Sega 32X|PicoDrive
Sega CD/Mega CD|Genesis Plus GX, Genesis Plus GX Wide, PicoDrive
Sega Dreamcast|Flycast
Sega Game Gear|Gearsystem, Genesis Plus GX
Sega Genesis/MegaDrive|Genesis Plus GX, Genesis Plus GX Wide, PicoDrive
Sega Master System|Gearsystem, Genesis Plus GX, Genesis Plus GX Wide, PicoDrive
Sega Saturn|Beetle Saturn
Sega SG-1000|Gearsystem, Genesis Plus GX, Genesis Plus GX Wide, blueMSX
SNK Neo Geo Pocket|Beetle NeoPop
Super Nintendo Entertainment System|Snes9x, bsnes-mercury (Balanced), bsnes-mercury (Performance)
Sony PlayStation|Beetle PSX, Beetle PSX HW, DuckStation, PCSX-ReArmed, SwanStation
Sony PlayStation Portable|PPSSPP
Vectrex|VecX
WASM-4|WASM4
Watara Supervision|Potator

</details>

_Please note that cores that appear on this list might not be supported on the Retroid Pocket 3 Plus. This list just covers cores that support RetroAchievements_

# Softpatching

Some cores support a feature called [softpatching](https://docs.libretro.com/guides/softpatching/). Meaning it can apply a patch (in  .UPS, .IPS or .BPS extensions) on the fly. 

Simply place the patch in the same folder as the rom and make sure its the same name.

> Example

```
./Bishoujo Senshi Sailor Moon SuperS - Fuwafuwa Panic (Japan).ips
./Bishoujo Senshi Sailor Moon SuperS - Fuwafuwa Panic (Japan).zip
```

If the core doesn't support softpatching you can use online patching tools.

Tool
:---
[Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
[Hack64](https://hack64.net/tools/patcher.php)
[IPS ROM Patcher](https://bbbradsmith.github.io/ipstool/)

# Updating

### Updating RetroArch

* Simply download apk and install to update RetroArch
* Nightly builds are the latest compiled but may have problems
* Recommended to use stable releases
* RetroArch without AArch64 and 32bit in the title is both 64/32 bit
* Google Play builds are ancient & should be avoided
* Pre-installed build is 1.16.0

Version|Download|Recommended
:------|:-------|:---------|
Google Play|[Download](https://play.google.com/store/apps/developer?id=Libretro)|❌
Nightly RetroArch|[Download](https://buildbot.libretro.com/nightly/android/RetroArch.apk)|🔶
Nightly RetroArch 32bit|[Download](https://buildbot.libretro.com/nightly/android/RetroArch_ra32.apk)|🔶
Nightly RetroArch 64bit|[Download](https://buildbot.libretro.com/nightly/android/RetroArch_aarch64.apk)|🔶
Stable RetroArch|[Download](https://buildbot.libretro.com/stable/1.19.1/android/RetroArch.apk)|✔️
Stable RetroArch 32bit|[Download](https://buildbot.libretro.com/stable/1.19.1/android/RetroArch_ra32.apk)|✔️
Stable RetroArch 64bit|[Download](https://buildbot.libretro.com/stable/1.19.1/android/RetroArch_aarch64.apk)|✔️

### Updating Cores

* `RetroArch` > `Online Updater` > `Update Installed Cores`

# Vibration

RetroArch > Settings > Input > Haptic Feedback/Vibration > Enable Device Vibration (For Supported Cores) > On. Save Configuration

* _Enabling Vibration can hit performance. Leave it off you feel like your getting bad performance._

Core|Setting|Notes|
:------|:------|:----|
Cannonball (Outrun)|Enabled by default|
Duckstation|RetroArch Quick Menu > Controls > Port 1 Controls > Analog Controller (DualShock).|Core will auto switch after setting to DualShock for non-supported games
Flycast|RetroArch Quick Menu > Options > Input > Purupuru Pack/Vibration Pack
PCSX-Rearmed|RetroArch Quick Menu > Controls > Port 1 Controls > DualShock.|Not all games use DualShock
Swanstation|RetroArch Quick Menu > Controls > Port 1 Controls > Analog Controller (DualShock).|Core will auto switch after setting to DualShock for non-supported games
vitaQuake II (Quake 2)|RetroArch Quick Menu > Options > Input > Rumble Effects