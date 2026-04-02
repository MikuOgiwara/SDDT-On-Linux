SDDT is a really easy game to set up and run on Linux using Wine and some layers. Tested on Arch Linux using KDE on Wayland, plus SDDT 1.55 and 1.52 work perfectly!  
**I don’t provide any game links. Dump your own data. I’m not responsible for what you do.**

# Install and play SDDT on Linux

---

Start by setting up your game like on Windows. (If you don't know how to do it, read [this tutorial](https://two-torial.maimaidxprism.plus/games/sega/ongeki/refresh/setup/))

## Required mods
You can find them on https://www.rainycolor.org/package/ or https://gitea.tendokyu.moe/akanyan/mu3-mods .

- DisableEncryption  
- ExclusiveAudio  
- TestMenuConfig  

## Requirements

- Wine 10 or later  
- Visual C++ 2012 Redistributable (vcrun2012)  
- GPU driver  
- A functional game on Windows  

Now just click on `launch.bat` and your game is going to start.

If it doesn't, try running in the packages folder:  

`WINEDEBUG="fixme-all" wine start.bat`

I will give you a console that writes what is happening, and with that, you can try to debug.

---

# Setup a controller

I have only tested ONTROLLER. For other controller you are free to contribute to this guide !

## ONTROLLER

A eternal thanks to Nyairobi, who has done incredible work.

The original DLL has an issue that prevents the WAD LEDs from working. This is due to a limitation of SDDT on Linux. To fix this issue, I have forced the WAD LEDs to a solid pink color. If you want to change this, open `led.c` and modify the RGB values. You can find more information in the `README`.

Go to:  
https://github.com/MikuOgiwara/brutally-simple-ontroller-driver

Download `mu3io_bsod.dll` and `mu3io_bsod.so`.

By default, ONTROLLER seem to be inaccessible in user space. Add a udev rule:

```sh
# echo 'SUBSYSTEMS=="usb", ATTRS{idVendor}=="0e8f", ATTRS{idProduct}=="1216", MODE="0666"' > /etc/udev/rules.d/10-ontroller.rules
# udevadm control --reload-rules
```

Re-plug the ONTROLLER if it was connected.

Add `mu3io_bsod.dll` and `mu3io_bsod.so` to the game directory and point to the DLL in `segatools.ini`:

```ini
[mu3io]
path=mu3io_bsod.dll
```

Now your controller is going to work on Linux!

---

## YuanGeki

I don't have one, I can't help to make it work. You’re welcome to contribute to this guide.

---

## Diy con

I don't have one, I can't help to make it work. You’re welcome to contribute to this guide.

---

# Some tweaks

- You can run the game at 120 FPS or more using `FrameRate`.

---

Now just enjoy Ongeki o/