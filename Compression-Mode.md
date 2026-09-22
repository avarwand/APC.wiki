# Compression Mode

Compression Mode **shrinks pictures to a maximum file size without changing their format** — ideal for email attachments, upload limits, and web images.

---

## When Does Compression Mode Activate?

Automatically, when **all imported pictures already have the chosen Output Format**:

- *Start Conversion* switches off
- **Start Compression** and the **size slider** switch on

Examples with Output Format **JPEG**:

| Imported | Mode |
|---|---|
| Only `.jpg` / `.jpeg` files | Compression |
| `.jpg` + `.jfif` files | Compression — JFIF pictures *are* JPEGs |
| `.jpg` + one `.png` | Conversion |

RAW, HEIC/HEIF, AVIF, JXL, EXR, and FITS pictures can never enter Compression Mode, because they are not output formats.

> **Want to compress a mixed batch?** Convert everything to one format first, then import the results and compress them.

---

## The Size Slider

- Sets the **maximum file size per picture**
- Its range runs from the **smallest reachable size** of the biggest imported picture up to its **current size**

For every single picture, APC then searches the **best quality that still fits** the target.

---

## How Each Format Is Compressed

| Format | Method |
|---|---|
| **JPEG** | Quality search |
| **WebP** | Quality search |
| **TIFF** | JPEG-in-TIFF |
| **PNG** | Color reduction |
| **BMP** | Bit-depth reduction (24 → 8 → 1 bit) |
| **TGA** | RLE + color reduction |
| **DDS** | Uncompressed → DXT5 → DXT1 block compression |

> Color and bit-depth reduction work best on graphics, screenshots, and icons. For photos, **JPEG** and **WebP** give by far the smallest files at good quality.

---

## Results

- Saved as **`name_compressed.ext`** in the output path — [folder structure](Output-and-Folder-Structure) included when enabled
- Your **originals stay untouched**
- Pictures **already below the target** are copied unchanged
- Pictures that **cannot reach the target** are saved at their minimum possible size
- The **summary** after the run reports all of these cases
