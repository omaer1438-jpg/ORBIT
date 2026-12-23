# ORBIT

A light Windows 11 app that puts the settings of all your gear in one place: mouse, keyboard, headphones, microphone, lighting and the volume of every app.

**by Omar Alolayan**

## [⬇ Download ORBIT](https://github.com/omaer1438-jpg/ORBIT/releases/latest)

1. Download `ORBIT-0.3.34-win-x64.zip` from that page.
2. Unzip it and run `Orbit.exe`. There is nothing to install.
3. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. It appears because the app is not code-signed.

Closing the window keeps ORBIT next to the clock. To exit, right-click its icon and choose **Quit**.

![Earphones page](images/earphones.png)

## What it does

- **Headphones:** 15 ready sounds for headsets and 15 for in-ear monitors, all about equally loud, a correction for about 6,000 measured models, "Tune by ear" to build your own sound, and a separate sound for each game.
- **Microphone:** EQ, high-pass filter, de-esser, noise removal, noise gate, expander, compressor and limiter. They work on the microphone itself, so Discord and games hear them with the input you already use.
- **Lighting:** one colour and effect across your supported devices, or colours taken from your wallpaper.
- **Mouse and keyboard:** speeds, buttons, key remaps and macros, depending on what your device supports.
- **Mixer and profiles:** a volume for every app, and settings that switch with the game you open.

| Keyboard | Mouse |
|---|---|
| ![Keyboard page](images/keyboard.png) | ![Mouse page](images/mouse.png) |

![Lighting page](images/lighting.png)

## Good to know

- Everything ORBIT needs comes with it, and nothing starts until you turn it on. A "Finish setting up" card shows what your PC still needs.
- Headphone sounds and mic tone use [Equalizer APO](https://sourceforge.net/projects/equalizerapo/): press **Install**, say Yes to Windows, tick your headphones and your mic, press OK, then restart the PC once.
- To send a song along with your voice in Discord, ORBIT uses [VB-CABLE](https://www.vb-cable.com) by VB-Audio. It is donationware: all participations are welcome.
- Lights use Windows Dynamic Lighting or [OpenRGB](https://codeberg.org/OpenRGB/OpenRGB); some headsets use [HeadsetControl](https://github.com/Sapd/HeadsetControl); RAM lights use [PawnIO](https://github.com/namazso/PawnIO).
- Not every device is fully supported. ORBIT shows only the controls your device can really use.
- Your settings stay on your PC.

## Something doesn't work?

- **A sound preset changes nothing:** Equalizer APO isn't on that device yet. ORBIT shows a "Finish setting up" card that says what is missing. With Bluetooth earbuds such as AirPods, Windows may treat them as new after pairing again: tick them once more.
- **Discord sounds the same whatever voice you pick:** in Discord, open **Settings › Voice & Video** and turn off **Bypass System Audio Input Processing**.
- **ORBIT asks to be run as administrator:** that was a mistake in older versions. Get 0.3.34 or newer.
- **The keyboard's lights don't change:** ORBIT controls lights on keyboards that Windows Dynamic Lighting or OpenRGB knows. Key remaps, macros, hotkeys and game mode work on every keyboard.
- **A device is missing:** press **Scan devices** on the Devices page. If it still isn't there, press **Settings › Device support › Copy report** and send the text to whoever is helping you. ORBIT itself sends it nowhere.

---

© 2026 Omar Alolayan. All rights reserved. Programs and parts by others keep their own licenses: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The source code of the GPL programs is on each release page.
