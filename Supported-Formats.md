# Supported Formats

## Input Formats (20)

| Group | Format | Extensions | Notes |
|---|---|---|---|
| **Standard** | JPEG | `.jpg` `.jpeg` `.jpe` | |
| | JFIF | `.jfif` | Technically a JPEG — has its own counter, compresses like JPEG |
| | PNG | `.png` | |
| | BMP | `.bmp` | |
| | WebP | `.webp` | |
| | TIFF | `.tif` `.tiff` | Multi-page files are split into single pictures |
| | HEIC / HEIF | `.heic` `.heif` | Typical iPhone photos |
| | AVIF | `.avif` | |
| | JXL | `.jxl` | JPEG XL |
| **RAW Camera** | ARW | `.arw` | Sony |
| | CR2 / CR3 | `.cr2` `.cr3` | Canon |
| | DNG | `.dng` | Adobe / many smartphones |
| | NEF | `.nef` | Nikon |
| | ORF | `.orf` | Olympus / OM System |
| **HDR / Scientific** | EXR | `.exr` | OpenEXR high dynamic range |
| | FITS | `.fits` | Astronomy |
| **Game / Texture** | DDS | `.dds` | All common DXT/BC variants — see [Game Textures](Game-Textures) |
| | TGA | `.tga` `.targa` | |

---

## Output Formats (7)

Conversion always uses the **highest possible quality** of the target format:

| Format | Quality setting | Transparency |
|---|---|---|
| **JPEG** | Quality 100, no chroma subsampling (4:4:4) | ✗ (JPEG has none) |
| **PNG** | Lossless | ✓ |
| **WebP** | Lossless, *exact* — even colors under fully transparent pixels are kept | ✓ |
| **TIFF** | Lossless Adobe Deflate compression | ✓ |
| **BMP** | Uncompressed | ✗ flattened on white |
| **TGA** | Lossless RLE compression | ✓ |
| **DDS** | Uncompressed, maximum quality, no mipmaps | ✓ |

---

## Why are some formats input-only?

- **RAW formats** (ARW, CR2, CR3, DNG, NEF, ORF) are sensor data straight from the camera — they are *developed* into pictures, not written
- **HEIC, HEIF, AVIF, JXL, EXR, FITS** are read so you can bring them into widely compatible formats

Pick PNG or TIFF when you need lossless results, JPEG or WebP when you want small files.
