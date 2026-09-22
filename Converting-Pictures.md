# Converting Pictures

## How a Conversion Works

1. [Import](Importing-Pictures) your pictures — any mix of formats
2. Pick the **Output Format** and the **Output Path**
3. Leave **Hold the Folder Structure** on or off — see [Output and Folder Structure](Output-and-Folder-Structure)
4. Click **Start Conversion**

APC processes **several pictures in parallel** on multi-core computers. The work runs in the background, so the window never freezes, and the progress bar shows how far it is.

> If every imported picture already has the chosen output format, APC switches to [Compression Mode](Compression-Mode) instead.

---

## Quality

APC never asks you for quality settings — it always uses the **best quality the target format offers** (see [Supported Formats](Supported-Formats#output-formats-7)):

- **Lossless** wherever the format allows it: PNG, WebP, TIFF, TGA, DDS
- **JPEG** at quality 100 without chroma subsampling
- **Transparency preserved** in every format that supports it. JPEG has no transparency, BMP output is flattened on a white background

---

## Special Inputs

### Multi-page TIFF
Every page becomes its own picture:
`scan.tiff` → `scan_page_1.png`, `scan_page_2.png`, …

### RAW camera pictures
RAW files are **developed with 16-bit processing** before saving, for maximum tonal quality. For the best results from RAW, pick a lossless target like **TIFF** or **PNG**.

### DDS and TGA textures
See [Game Textures](Game-Textures).

---

## After the Run

A **summary** reports how many pictures were processed. If single files fail (for example a damaged picture), the others are still converted and the summary lists the errors.

Your **original files are never modified, moved, or deleted** — results are always new files in the output folder, and [no existing file is ever overwritten](Output-and-Folder-Structure#no-overwriting-_2-_3-).
