# Getting Started

## Windows and X16Emu

1. Download and extract X16Emu R49. Keep the Windows executable, matching ROM, and DLLs together. [X16Emu R49](https://github.com/X16Community/x16-emulator/releases/tag/r49)
2. Extract the X16Perfect ZIP into a folder directly inside the emulator directory. Keep the launcher, PRG, guide, and demos together. [X16Perfect releases](https://github.com/oodler577/X16Perfect/releases)
3. Double-click `RUN-WINDOWS.bat`. It runs a 65C02 at 8 MHz with 512 KiB of banked RAM and 2× display scaling. Files use device 8, which maps to the package folder in this setup.

```text
X16Emu/
  x16emu.exe
  rom.bin
  X16Perfect/
    RUN-WINDOWS.bat
    X16PERF.PRG
    README.txt
    GUIDE.WPD
    FORMAT.WPD
    WELCOME.TXT
```

## Hardware and other emulator setups

Copy the PRG, guide, and demos from the ZIP to the working directory on device 8. From Commander X16 BASIC, run:

```basic
LOAD "X16PERF.PRG",8
RUN
```

On other platforms, you can run X16Emu from the extracted folder and point it at the matching R49 ROM:

```sh
x16emu -rom /path/to/rom.bin -c02 -mhz 8 -ram 512 -fsroot . -prg X16PERF.PRG -run
```

With an emulated FAT32 SD card, copy the documents onto the image. Device 8 then refers to the card.

## Open the guide

From a blank document, press **Shift+F10**, type `GUIDE.WPD`, and press **Enter**. Alternatively, press **F5**, **Enter**, highlight `GUIDE.WPD`, and press **1**. Use the arrows to read and **F11** to inspect the formatting around its headings. Press **F3 → N** to start a blank document before opening another file.
