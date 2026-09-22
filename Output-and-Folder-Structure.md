# Output and Folder Structure

## The Output Path

All results are written below the **Output Path** you choose. Originals stay exactly where and how they are.

---

## Hold the Folder Structure

The checkbox **Hold the Folder Structure** sits right below the Output Format dropdown and is **on by default**.

### When it is ON
Pictures imported **through a folder** are saved into the **same subfolder layout** under the output path — including the dropped folder itself. Every picture keeps its place and its name; only the format changes.

Dropping `Textures` and converting to PNG:

```
Input                               Output path
Textures\                           Output\
├── wood.dds                        └── Textures\
├── Walls\                              ├── wood.png
│   └── brick.dds                       ├── Walls\
└── Floors\                             │   └── brick.png
    └── Stone\                          └── Floors\
        └── tile.dds                        └── Stone\
                                                └── tile.png
```

Pictures imported **individually** (by click or dropped as single files) have no folder layout to rebuild — they are saved directly in the output path.

### When it is OFF
All results are written **flat** into the output path, regardless of where they came from.

> Use **ON** for game mods, photo archives, or any collection where the folder layout matters. Use **OFF** to gather pictures from many places into one folder.

The setting applies to [Compression Mode](Compression-Mode) as well.

---

## No Overwriting (_2, _3, …)

APC **never overwrites a file**. If a result's name is already taken — by an existing file or by another result of the same run — a number is appended:

`a.png` → `a_2.png` → `a_3.png` …

This matters most with **Hold the Folder Structure OFF**: two `a.png` from different subfolders end up in one folder as `a.png` and `a_2.png`. With the structure ON, they stay in their own subfolders and keep their names.

Running the same conversion twice into the same folder therefore creates a second set (`_2`) instead of replacing the first.

---

## Name Patterns at a Glance

| Situation | Result name |
|---|---|
| Normal conversion | `photo.jpg` → `photo.png` |
| Extensions used | `.jpeg` `.png` `.bmp` `.webp` `.tiff` `.tga` `.dds` |
| Multi-page TIFF | `scan_page_1.png`, `scan_page_2.png`, … |
| Compression Mode | `photo_compressed.jpeg` |
| Name already taken | `photo_2.png`, `photo_3.png`, … |
