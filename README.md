# Blackbox

A hardware monitor for Windows with a cyberpunk look. It shows temperatures, loads, power and fan speeds, tests your internet speed, and has overlays for your games with FPS, ping and more.

## [Download Blackbox.zip](https://github.com/derekjordanlanders-sketch/blackbox-download/raw/main/Blackbox.zip)

Version 0.1, updated December 25, 2026, about 75 MB. For 64-bit PCs with Windows 10 or 11.

New in this update:

- **Speed test:** at the bottom of the Dashboard. It checks the closest test servers one at a time, shows each one's location, address and speed, and then tests with the fastest. It uses all available bandwidth, which isn't good for a large network, so only use it on your personal network. One test can use several hundred MB, so be careful if your internet plan has a limit.
- **Live view of your connection:** next to the speed test, with your provider's name, ping, lost packets and dropouts. If you have a Starlink dish, the numbers are for the whole house.
- **Tutorial:** the first time you open this version, it shows what each part does. You can see it again from Settings.

Already have Blackbox? `READ ME FIRST.txt` in the zip explains how to update it. Your settings are kept.

## Setting it up

1. Right-click the downloaded zip and choose **Extract All**.
2. Move the Blackbox folder to where you want to keep it, such as `C:\Blackbox`.
3. Open `Blackbox.exe`. Windows may warn that the publisher is unknown, because the app isn't signed. Only continue if you trust the person who sent you here. Then choose **More info**, **Run anyway**.
4. If Blackbox asks to set up sensors, choose **Set it up** and approve the Windows prompt. That gives it admin rights and installs [PawnIO](https://pawnio.eu), a separate free driver it needs for CPU temperature and motherboard fan speeds.

`READ ME FIRST.txt` in the folder explains the rest, including how to remove Blackbox.

## Good to know

- **Fans:** leave the Fans tab on Automatic until you know which fan is which. Slowing a liquid cooling pump can overheat your processor.
- **Privacy:** Blackbox doesn't send your data anywhere. It goes online to download the sensor driver after you agree, to check your connection with a tiny message once a second, to find out your provider's name, and to test your speed when you ask. `READ ME FIRST.txt` says exactly what goes where.
- **No guarantees:** this is a personal project, shared as it is. It has been tested on one PC.

Blackbox uses parts made by others. Their licenses are in the `Licenses` folder inside the zip.
