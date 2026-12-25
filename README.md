# Blackbox

A hardware monitor for Windows with a cyberpunk look. It shows temperatures, loads, power and fan speeds, and has overlays for your games with FPS, ping and more.

## [Download Blackbox.zip](https://github.com/derekjordanlanders-sketch/blackbox-download/raw/main/Blackbox.zip)

Version 0.1, about 75 MB. For 64-bit PCs with Windows 10 or 11.

## Setting it up

1. Right-click the downloaded zip and choose **Extract All**.
2. Move the Blackbox folder to where you want to keep it, such as `C:\Blackbox`.
3. Open `Blackbox.exe`. Windows may warn that the publisher is unknown, because the app isn't signed. Only continue if you trust the person who sent you here. Then choose **More info**, **Run anyway**.
4. If Blackbox asks to set up sensors, choose **Set it up** and approve the Windows prompt. That gives it admin rights and installs [PawnIO](https://pawnio.eu), a separate free driver it needs for CPU temperature and motherboard fan speeds.

`READ ME FIRST.txt` in the folder explains the rest, including how to update an older copy and how to remove Blackbox.

## Good to know

- **Fans:** leave the Fans tab on Automatic until you know which fan is which. Slowing a liquid cooling pump can overheat your processor.
- **Privacy:** Blackbox doesn't send your data anywhere. It only goes online to download the sensor driver after you agree, and to measure your ping while an overlay shows it.
- **No guarantees:** this is a personal project, shared as it is. It has been tested on one PC.

Blackbox uses parts made by others. Their licenses are in the `Licenses` folder inside the zip.
