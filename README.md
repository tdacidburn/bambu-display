# Bambu display: firmware

Finished firmware for a 4.3" touch display that shows one or two Bambu Lab 3D printers: progress, temperatures, filament and errors.

## Your display updates itself from here

There's nothing to do on this page. Once a day the display looks for a new version. When there is one, a green **UPDATE** shows at the
top of its screen: tap it, then **Install now**. It takes about two minutes. Your settings stay, and a running print doesn't notice.

This works from version 0.3.0 on. What's new in each version is under
[Releases](https://github.com/tdacidburn/bambu-display/releases).

## Installing a version by hand

For a display that runs an older version, or can't reach this page:

1. Download the file for your board from the [newest release](https://github.com/tdacidburn/bambu-display/releases/latest):

   | Board | File |
   |---|---|
   | Guition JC4880P443C_I_W | `bambu_p4_jc4880.bin` |
   | Waveshare ESP32-P4-WIFI6-Touch-LCD-4.3 | `bambu_p4.bin` |

2. Double-tap the clock on the display. It shows its address.
3. Open that address in a browser on the same Wi-Fi.
4. Type the display's password, choose the file, and press **Install Update** (**Upload OTA Firmware** in older versions).
5. Leave the display plugged in. It restarts by itself.

Make sure it's the file for your own board. Newer versions refuse the other one, the oldest don't.

## What a display accepts

Only firmware that's signed with this project's own key and newer than what it runs. `update.txt` in each release holds that signature and
the checksum of each file.

## Credits

Based on [BambuHelper](https://github.com/Keralots/BambuHelper) by Rafał Stolarek (MIT licence). The other software in it and the licences
are in [NOTICE.txt](NOTICE.txt).

This is a hobby project. It isn't made by Bambu Lab, and has no connection with them.
