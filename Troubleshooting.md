# Troubleshooting

| Symptom | What to check |
| --- | --- |
| Windows launcher cannot find the emulator | Put the extracted program folder directly inside the X16Emu R49 folder. The parent folder should contain `x16emu.exe`, `rom.bin`, and the emulator DLLs. |
| F5 misses the guide or demo | Check the device 8 working directory and try an exact name such as `GUIDE.WPD`. The list shows up to 24 entries. |
| Retrieve or List Files seems to do nothing | Clear an active block with Esc. |
| Retrieve inserts instead of opening a new document | Start a blank document with F3 → N, then retrieve. |
| Alt+F4 closes the emulator | Use F12 for Block. Use F11 for Reveal Codes if Alt+F3 is intercepted. |
| Document opens read-only | The document contains records outside the editable subset. Use DOS WordPerfect to edit the original. |
| Enter at the overwrite prompt keeps the file | No is the default. Press Y to replace the named file. |
| F10 fails | Check that device 8 is writable and has room. Try a short new filename. Make sure the document is editable. |
| A file opened from ASCII no longer looks like plain text | F10 writes WP5 data. Save a new .WPD copy to keep the original ASCII file. |
| Print or View Document produces no output | These menu items are stubs. Use F11 to inspect formatting codes. |

When reporting an issue, include the release tag, emulator and ROM or hardware version, clock and RAM, HostFS or SD setup, the key sequence, and the exact status line. Include a small shareable sample file when possible. [Open an issue](https://github.com/oodler577/X16Perfect/issues)
