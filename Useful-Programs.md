# AuroraStore

[Aurora Store](https://auroraoss.com/) is an alternate to Google's Play Store. Some games/apps are flagged as unsupported on the Retroid Pocket 4 Pro, using the Aurora Store will bypass this and allow you to use the apps that you own.

* Google Play Services will need to be enabled to use games that you own.
* Install AuroraStore > Sign-in > Spoof Manager > Choose `Google Pixel 3A` or `Samsung S9+` > Close App > Restart Device.
* Might take a few restart for option to take effect.

# CDMage

[CDMage](https://www.romhacking.net/utilities/1435/) is a useful program to use if (for some reason) you don't want to use CHD files but want single bin/cue files for your disc based games. The program has more usages such as extracting files from a game.

Simply Load Cue > File > Save As > (Don't change track modes) Ok

# CHDMan

CHD is a compressed file format. It can be used for various emulators and is quite useful to save on space. You can use CHDMan to convert your bin/cue, bin/gdi, or iso files to chd.

[Download](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/chdman.zip)

Simply place your bin/cue, gdi, or iso files into the same folder as CHDMan and run this command or use the bat file included

> CUE/GDI to CHD (createcd)
```
for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd"
```

For PPSSPP you'll need to use the createdvd option:

> ISO to CHD (createdvd)
```
for /r %%i in (*.iso) do chdman createdvd -i "%%i" -o "%%~ni.chd"
```

AetherSX2/NetherSX2 supports both creatcd and creatdvd options. For createdvd you need to enable the zlib compression

> ISO to CHD (createdvd w/zlib compression)
```
for /r %%i in (*.iso) do chdman createdvd -c zlib -i "%%i" -o "%%~ni.chd"
```

# CSO converter

[CSO Gui](https://forums.ppsspp.org/showthread.php?tid=5384) is a batch ISO to CSO converter for PSP. Converting PSP games from ISO to CSO can cut file sizes down, great for those that are limited on file space.

<details>
<summary>Example Saved Space</summary>
<br>

Game|ISO size|CSO size|
:---|:-------|:-------|
Medal of Honor - Heroes (USA)|1.3GB's|489MB's
Midnight Club 3 - DUB Edition (USA)|1.5GB's|1GB
Pangya - Fantasy Golf (USA)|1.4GB's|735MB's
Ridge Racer 2 (Europe, Australia) (En,Fr,De,Es,It)|1.4GB's|874MB's
Shin Megami Tensei - Persona 3 Portable (USA)|1.2GB's|1GB
Tekken - Dark Resurrection (USA) (En,Fr,De,Es,It)|1.7GB's|1.2GB's

</details>

# namDHC

[namDHC](https://github.com/umageddon/namDHC) is a chdman frontend. Great for those that want a user interface to convert their disc games to chd format.

# Patching Games

Tool|Notes
:---|:----
[Floating IPS](https://www.romhacking.net/utilities/1040/)|IPS patching tool
[Lunar IPS](https://www.romhacking.net/utilities/240/)|IPS patching tool
[Delta Patcher](https://www.romhacking.net/utilities/704/)|Xdelta patching tool
[UniPatcher](https://www.romhacking.net/utilities/959/)|ROM patcher for Android
[Hack64](https://hack64.net/tools/patcher.php)|Online patcher
[IPS ROM Patcher](https://bbbradsmith.github.io/ipstool/)|Online patcher
[Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)|Online patcher

# PNGoo

[PNGoo](https://pngquant.org/PNGoo.0.1.1.zip) is a lossy PNG compressor program. It can be used to compress or png files down with losing much quality. This is extremely useful when cutting down file sizes of cover art.

# Scrcpy

[Scrcpy](https://github.com/Genymobile/scrcpy) is an application that provides display and control of Android devices connected via USB or over TCP/IP. It does not require any root access. It works on GNU/Linux, Windows and macOS.

# Syncthing

[Syncthing](https://syncthing.net/) is a continuous file synchronization program. It synchronizes files between two or more devices in real time. While this is not a cloud service, this program can be used to sync your saves between your computer, phone, and Retroid Pocket 4 Pro.

<details>
<summary>PC Setup</summary>
<br>

`What you need`:

1. [SyncTrayzor]( https://github.com/canton7/SyncTrayzor/releases/latest)
2. [RetroArch](https://www.retroarch.com/?page=platforms) _*Not needed but this guide will reference folders related to RetroArch_

`Setup`

1. Install & launch SyncTrazyor 
2. Click "Add Folder"
3. Name the `Folder ID` "Retroarch Saves"
4. Locate the directory path of your RetroArch saves on your PC and input it into `Folder Path` (My path is `C:\Users\jetup\AppData\Roaming\RetroArch\saves`. Yours will be different) 
5. Click `Save`
6. Click `Action` > `Show Device ID`
7. Move onto Android Setup

</details>

<details>
<summary>Android Setup</summary>
<br>

`What you need`:

1. [SyncThing](https://play.google.com/store/apps/details?id=com.nutomic.syncthingandroid)
2. [RetroArch](https://www.retroarch.com/?page=platforms) _*Not needed but this guide will reference folders related to RetroArch_

`Setup`

1. Install and launch Syncthing
2. Click `Devices` and click the `+` 
3. In the `Device ID` field you need to input your PC Device ID. Check step 6 on PC setup to find `Device ID`
4. Name the PC in the `Name` field. Click the checkmark to save
5. On your PC you should get a notification of a new device. Press `Add Device` and name it `Retroid Pocket 4 Pro`
6. On PC click on the `Retroarch Saves` folder > `Edit` > `Sharing` tab and check `Retroid Pocket 3 Plus` > Save
7. On Android you'll get a notification of a folder being shared click it > in the directory filled find your RetroArch Saves on your device (by default `/storage/emulated/0/RetroArch/saves`) > Click Save

</details>

<details>
<summary>Preview Images</summary>
<br>

Android|PC|
-------|--|
![](https://github.com/Jetup13/Retroid-Pocket-2-Plus-Wiki/blob/main/Images/sta.png)|![](https://github.com/Jetup13/Retroid-Pocket-2-Plus-Wiki/blob/main/Images/stb.png)

</details>

Congrats! You should now have Syncthing setup to sync your RetroArch saves on between your Retroid Pocket 4 Pro and PC.

_If your worried about battery drain or don't like the Syncthing notification on android simply swipe the bottom of the screen up > recent apps button (square button) > swipe the synching card up to close app. Just make sure to load into to the app for your saves to sync. Same goes for your desktop. It will only sync if your desktop is on and the app is running._