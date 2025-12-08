# Glossary

 Item|Note|
:---:|:---|
🟩|Playable with little to no issues (Game is enjoyable to play)
🟦|Playable with minor FPS dips, graphical errors, or has issues in non-essential areas. 
🟧|Playable with consistent FPS dips &/or graphical errors. Some might not find it an enjoyable experience
🟥|Not playable or enjoyable experience
🖱️|Mouse and Keyboard settings used
🎮|Gamepad settings used

# Winlator

Note||
:---|:---
[Winlator.glibcmod](https://github.com/coffincolors/winlator/releases)|
[Wine 9.2 from Winlator 8.0r1 for Glibc](https://github.com/coffincolors/winlator/releases/tag/wine_9.2_winlator8)|
[Box64 3.1 5d941f7](https://github.com/coffincolors/box64/releases/tag/box64_5d941f7)|
Retroid Pocket 5|
High Performance Mode|
15 Minute Playtime or until crash|


<details>
<summary>Settings</summary>
<br>

* Unless otherwise noted these are the settings that are used
* If its not within this list then assume it uses the container defaults
* Due to Winlator constantly changing, this list is most likely outdated


Category|Setting
:-------|:------
_**Container**_|
Screen Size|1280x720
Wine Version|Wine-9.2-custom
Graphical Driver|Turnip
DX Wrapper|DXXVK
_**Wine Configuration**_|
Audio Driver|ALSA
MIDI SoundFont|Disabled
CSMT (Command Stream Multi-Thread)|Enabled
GPU Name|NVIDIA GeForce GTX 1080 Ti
Offscreen Rendering Mode|FBO
Strict Shader Math|Enable
Video Memory Size|4096 MB
Mouse Warp Override|Disable
_**Win Components**_|
Direct3D|Native (Windows)
DirectSound|Native (Windows)
DirectMusic|Builtin (Wine)
DirectShow|Builtin (Wine)
DirectPlay|Builtin (Wine)
Visual C++ 2010|Native (Windows)
Windows Media Decode|Native (Windows)
_**Advanced**_|
Box64 Preset|Compatibility
RC File|Default
Startup Selection|Aggressive (Stop services on startup)

</details>

Game Name|Playable|Controls|Notes/Fixes
:--------|:-------:|:---------:|:----------|
[Narcissu Web Edition](http://narcissu.insani.org/down.html)|🟩|🖱️|Used Linux build with [OnscripterYuri](https://github.com/iyzsong/OnscripterYuri)
[WipeOut Phantom Edition](https://github.com/wipeout-phantom-edition/wipeout-phantom-edition)|🟩|🎮|

# Gamehub-Lite

* All games tested are are done with the following:

Name|
:-----|
Retroid Pocket 5
Gamehub-Lite
15 minute playtime, 1 or 2 levels, or until consistent crash

## Generic Settings

Two settings you should first try to get games launching with Steam

Compatibility Layer|Translation Params|Dinput Library|Skip Audio/Video Decode|GPU Driver|Surface Format|Audio Driver|DXDK Version|VKD3D Version|CPU Core Limit|
:-------|:-----|:-------|:-----|:-------|:-----|:-------|:-----|:-------|:-----|
Proton10.0arm64x-2|Performance|Prefer Native|Off|Turnip_v25.0.0_R1|RGBA8|Pulse|dxvk-2.3.1-async|vkd2.3.1-async|Fex-20251025|
Proton9.0-x64x-3|Performance|Prefer Native|Off|Turnip_v25.0.0_R1|RGBA8|Pulse|dxvk-2.3.1-async|vkd2.3.1-async|Box64-0.38|

## Games

Game|Playable|Controls|Compatibility Layer|GPU Driver|CPU Translator|Steam|Notes
:---|:------:|:------:|:-----------------:|:--------:|:------------:|:---:|:----
Bomb Rush Cyberfunk|🟦|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.38|🟩|Low settings for more stability
CHAOS;HEAD NOAH|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
CHRONO Trigger|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Demonschool|🟦|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|Disable VKD3D Version so it plays in DX11 mod. dxvk-v2.6.2-1async used
Dusk Diver|🟥|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.38|🟩|Low settings. Playable yet had consistent crashing
Everhood|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Everyday Shooter|🟥|NA|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|Application load error 2:0000065558
Fire Pro Wrestling World|🟥|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|Hard crashes the device while loading a wrestler
Fotonica|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
HoloCure – Save the Fans!|🟧|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.38|🟩|640x360
Hotshot Racing|🟧|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.39|🟩|Crashed once
Jet Set Radio|🟩|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.37-b1|🟩|Small flashing textures
Jigoku Kisetsukan - Sense of the Seasons|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Lofi Ping Pong|🟩|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.38|🟩|
Milk outside a bag of milk outside a bag of milk|🟩|🎮🖱️|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.37-b1|🟩|Press F to enter fullscreen
Mitsurugi Kamui Hikae🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Narcissu 1 & 2|🟩|🎮🖱️|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Overture|🟩|🎮🖱️|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Panzer Dragoon Remake|🟩|🎮🖱️|Proton10.0arm64x-2|Turnip_v25.3.0_R6_mem|Fex-20251025|🟩|960x544 resolution & VSync Disabled
Psychonauts|🟩|🎮🖱️|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Project Rhombus|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Quake (2021)|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Relic Hunters Zero - Remix|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Ridge Racer Unbounded|🟧|🎮🖱️|Proton10.0arm64x-2|Turnip_v25.3.0_R6_mem|Fex-20251025|🟩|960xx544 & Lock FPS @30. Crashes randomly
ScourgeBringer|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Sea of Stars|🟦|🎮|Proton10.0-x64-1|Turnip_v25.0.0_R1|Box64-0.38|🟩|
Super House of Dead Ninjas|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
Titan Souls|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
THE KING OF FIGHTERS 2002 UNLIMITED MATCH|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|Launch second executable 
THE KING OF FIGHTERS XII GLOBAL EDITION|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|Enable Steam Client and Turn on Offline mode
THE KING OF FIGHTERS XII STEAM EDITION|🟩|🎮|Proton10.0arm64x-2|Turnip_v25.0.0_R1|Fex-20251025|🟩|
To the Moon|🟩|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.38|🟩|
TRAUMA|🟩|🖱️|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.37-b1|🟩|
Ultra Street Fighter IV|🟩|🎮|Proton9.0-x64-3|Turnip_v25.0.0_R1|Box64-0.37-b1|🟩|
Undertale|🟩|🎮|Proton10.0-x64-1|Turnip_v25.0.0_R1|Box64-0.38|🟩|