# Building and Testing

Install cc65, make, and Python 3. The compiler baseline is cc65 2.19.

```sh
git clone https://github.com/oodler577/X16Perfect.git
cd X16Perfect
make X16PERF.PRG
python3 scripts/package.py dist/X16Perfect-Windows.zip
```

Packaging generates `GUIDE.WPD` from `packaging/guide.txt` and places it beside the demos, PRG, README, and launcher. GitHub Actions publishes the PRG and ZIP. [Builds](https://github.com/oodler577/X16Perfect/actions)

## Emulator profiles

Use X16Emu R49 and its matching ROM. Put documents on a disposable writable FAT32 image when testing SD access.

```sh
x16emu -c02 -mhz 2 -ram 512 -sdcard working.img -prg X16PERF.PRG -run
x16emu -c02 -mhz 8 -ram 512 -sdcard working.img -prg X16PERF.PRG -run
x16emu -c02 -mhz 8 -ram 2048 -sdcard working.img -prg X16PERF.PRG -run
```

## Diagnostics

```sh
make RETRIEVE.PRG SAVETEST.PRG STORAGE.PRG
python3 tests/make-fixture.py 128 BIG.WPD
```

- `RETRIEVE.PRG` tests insertion at a bank boundary, safe failure, and ASCII import.
- `SAVETEST.PRG` tests replacement and temporary-file handling.
- `STORAGE.PRG` expects `BIG.WPD` and writes `LARGEOUT.WPD`. Fixtures can be 64, 128, or 512 KiB. Add `-echo iso` for timing in KERNAL ticks. Extract the result and compare it with `python3 tests/check-storage.py BIG.WPD LARGEOUT.WPD`.

For the ZIP smoke test, open `GUIDE.WPD` in a blank document, toggle Reveal Codes, save under a new name, and retrieve the copy. Try formatted retrieval and ASCII insertion with the two demos. [Verification report](https://github.com/oodler577/X16Perfect/blob/master/COVERAGE.md)
