# Version History

## v2.6
- **Hold the Folder Structure** checkbox (on by default): pictures imported through folders are saved in the same subfolder layout in the output path — every picture keeps its place and its name
- Works in Compression Mode too
- The Info window now shows the APC icon in its title bar

## v2.5
- **TGA** and **DDS** added as input **and** output formats (20 input / 7 output formats)
- **Import whole folders**, searched to any depth — only files are listed, never folders
- **No overwriting**: taken output names get `_2`, `_3`, … automatically
- Compression Mode for TGA (RLE + color reduction) and DDS (uncompressed → DXT5 → DXT1)
- WebP lossless output is now exact: colors under fully transparent pixels are kept

## v2.4
- **Canon CR3**, **Nikon NEF**, and **JFIF** added as input formats
- JFIF shown as its own format, compressed like JPEG
- **Skipped files show their format** as gray counters, e.g. `XXX (skipped)`

## v2.3
- **Import rectangle** with click-to-browse and **drag & drop**
- **Mixed-format import** with automatic recognition of every file
- JPEG, PNG, and BMP accepted as input formats
- **File list** with **Remove selected** and **Clear input**
- **Per-format counters** to select all pictures of one format
- **Compression Mode** with target-size slider
- Conversion always at the best possible quality, transparency preserved
- **Multi-page TIFF** split into single pictures
- Parallel processing on multi-core computers
- Redesigned, scrollable Info window

## Initial Release — October 2025
