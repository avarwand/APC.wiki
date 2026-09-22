# Importing Pictures

APC accepts any mix of the [20 supported formats](Supported-Formats) in one go — every single file is recognized automatically.

---

## Three Ways to Import

### 1. Click to browse
Click the import rectangle and select one or many pictures in the file dialog.

### 2. Drag & drop files
Select pictures in Windows Explorer and drop them onto the import rectangle.

### 3. Drag & drop folders
Drop **one or many folders** onto the import rectangle:

- Every folder is searched **to any depth** — down to the deepest subfolder
- **Only files are listed, never folders**
- Every supported picture inside is imported; everything else is skipped and reported
- The folder layout is remembered, so APC can [rebuild it in the output](Output-and-Folder-Structure)

You can combine all three: drop two folders, then add a few single files by clicking.

---

## The File List

- Shows every imported picture with its full path
- The header shows the total, e.g. **Imported pictures: 240 (3 unsupported skipped)**
- The same file is never listed twice, even if you import it again
- **Remove selected** takes the selected pictures out of the list
- **Clear input** empties the whole list

Removing pictures from the list **never deletes or changes the files on your disk**.

---

## Format Counters

Above the list, APC shows one chip per imported format:

`JPEG (120)` `PNG (34)` `NEF (58)` `DDS (12)`

- **Click** a chip to select all pictures of that format
- **Ctrl-click** to add them to the current selection

Example: to drop all PNGs from a mixed import, click `PNG (34)`, then **Remove selected**.

---

## Skipped Files

Files APC cannot process are skipped — never touched — and shown as **gray chips** with their format:

| Chip | Meaning |
|---|---|
| `TXT (skipped)` | One `.txt` file was skipped |
| `XXX (3 skipped)` | Three files with the `.xxx` extension were skipped |
| `NO EXT (skipped)` | A file without any extension was skipped |

Gray chips are not clickable and describe only the **last** import. They disappear after the next clean import, **Remove selected**, or **Clear input**.

> **Tip:** A picture with a wrong or missing extension is skipped too — APC decides by the extension. Rename it correctly and import it again.
