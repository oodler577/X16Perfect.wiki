# Working with Documents

## Retrieve or insert

- **Open a file for editing.** Start with a blank document. Press **Shift+F10**, enter a filename, and press **Enter**. **F3 → N** starts a blank document when you are done with the current one.
- **Insert a file.** In a nonempty document, **Shift+F10** inserts at the cursor and keeps the active filename.
- **Use the file list.** Press **F5** and enter a pattern such as `*.WPD`, or press **Enter** for the default. Highlight an entry and press **1**. The list asks for confirmation before inserting into a nonempty document. **Enter** or **N** keeps the list open.
- **Cancel.** Use **F1** for prompts. Clear an active block with **Esc** before Retrieve or List Files.

File commands use the current directory on device 8. Direct filenames can be up to 20 characters and use letters, digits, dots, underscores, or hyphens. F5 lists up to 40 matching entries across two pages, with names up to 16 characters.

## Edit and format

Open `FORMAT.WPD` in a blank document. **F6** toggles bold and **F8** toggles underline. The editor shows both attributes using text colors. **F11** shows the underlying codes. With the cursor immediately after a code in an editable document, **Backspace** removes it.

Press **F12**, then move the cursor to select text. Use **Ctrl+C** or **Ctrl+X** and paste with **Ctrl+V**. The clipboard holds up to 8 KiB. **F2** searches forward, **Shift+F2** searches backward, and **Alt+F2** replaces text.

Open **F3 → L** for Layout. Choose **H** for left/right margins, **V** for top/bottom margins, or **B** for a hard page break. Margin entry uses 1,200 units per inch. Screen wrapping uses the editor dimensions.

## Save a copy

1. Press **F10**. The current name is offered when the document has one.
2. Use **Backspace** to clear the suggested name and type `MYDEMO.WPD`.
3. Press **Enter**. If the new name already exists, **Y** replaces it, **Enter** or **N** keeps it, and **F1** or **Esc** cancels.

F10 writes WordPerfect 5.x even after ASCII import. Use a new .WPD name to keep your original .TXT file. A file with unsupported records may open read-only.

**Practice.** Open `FORMAT.WPD`, move the cursor to the insertion point, retrieve `WELCOME.TXT`, and save as `MYDEMO.WPD`. Start a blank document and retrieve your copy to check it.
