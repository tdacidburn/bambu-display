# Printer and camera display: custom firmware

**Is this what you're looking for?** This is a custom, hybrid firmware made for one particular setup: one or two Bambu Lab printers and up to
two Tapo cameras, on one particular board. It isn't firmware for a printer, and it isn't made by Bambu Lab or Tapo. If you only want a display
for a Bambu Lab printer, [BambuHelper](https://github.com/Keralots/BambuHelper), which this is based on, may suit you better. You're welcome
to use this one too.

Finished firmware for a 4.3" touch display that shows one or two Bambu Lab 3D printers: progress, temperatures, filament and errors. A page of its own shows a Tapo camera beside each printer.

## Your display updates itself from here

There's nothing to do on this page. Once a day the display looks for a new version. When there is one, a green **UPDATE** shows at the
top of its screen: tap it, then **Install now**. It takes about two minutes. Your settings stay, and a running print doesn't notice.

This works from version 0.3.0 on. What's new in each version is under
[Releases](https://github.com/tdacidburn/bambu-display/releases).

## Installing a version by hand

For a display that runs an older version, or can't reach this page:

1. Download `bambu_p4_jc4880.bin` from the [newest release](https://github.com/tdacidburn/bambu-display/releases/latest). It's for the
   Guition JC4880P443C_I_W, the one board this firmware is made for.
2. Double-tap the clock on the display. It shows its address.
3. Open that address in a browser on the same Wi-Fi.
4. Type the display's password, choose the file, and press **Install Update** (**Upload OTA Firmware** in older versions).
5. Leave the display plugged in. It restarts by itself.

Make sure it's this file. Newer versions refuse any other, the oldest don't.

## What a display accepts

Only firmware that's signed with this project's own key and newer than what it runs. `update.txt` in each release holds that signature and
the checksum of each file.

## Credits

Based on [BambuHelper](https://github.com/Keralots/BambuHelper) by Rafał Stolarek (MIT licence). The other software in it and the licences
are in [NOTICE.txt](NOTICE.txt).

This is a hobby project. It isn't made by Bambu Lab or Tapo, and has no connection with them.
