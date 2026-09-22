# Game Textures: DDS and TGA

APC reads **and** writes both formats of the game and 3D world.

---

## The Two Formats

### DDS — DirectDraw Surface
The texture format **games feed directly to the graphics card**. Its data is stored in GPU block compression (DXT1/DXT5, BC1–BC7), so the card can use it without unpacking. DDS files often contain *mipmaps* — pre-scaled smaller copies of the texture.

You meet DDS in **game mods** (Skyrim, Fallout, and many other titles), flight-simulator liveries, and DirectX projects. Windows cannot display DDS files by itself.

### TGA — Truevision Targa
A classic, simple, **lossless** format with a **full alpha channel**. Game engines, 3D programs, and texture painters use it as an exchange and source format.

---

## Typical Workflows

### View and edit game textures
1. Drop your DDS files (or the whole mod folder)
2. Output Format **PNG**
3. Start Conversion — transparency is preserved, and every image viewer and editor can open the results

### Convert a whole texture tree, keeping the layout
Thousands of DDS files in hundreds of nested subfolders → TGA, same names, same places:

1. Drop the **top folder** onto the import rectangle — every subfolder is searched
2. Output Format **TGA**
3. Keep **Hold the Folder Structure** ticked
4. Choose an empty Output Path and click **Start Conversion**

The output contains the same folder tree with every `.dds` replaced by a `.tga` of the same name. No command line, no scripts. See [Output and Folder Structure](Output-and-Folder-Structure).

### Deliver TGA for an engine pipeline
Convert PNG, TIFF, or other sources to **TGA** — written losslessly with RLE compression and full alpha.

---

## Good to Know

- **DDS output is uncompressed** — the best quality a DDS can hold, and it opens everywhere DDS is supported. It contains **no mipmaps** and no block compression, so for *final* game-ready textures use a dedicated texture tool (e.g. texconv or NVIDIA Texture Tools)
- **Compression Mode** for DDS steps from uncompressed to DXT5 and DXT1 to reach a target size
- **Colors under transparent pixels** are kept exactly in PNG, TGA, DDS, and WebP output. They are invisible, but engines sample them when filtering textures
