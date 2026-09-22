# Frequently Asked Questions

### Is APC really free?
Yes. APC is **freeware** — free for personal **and** commercial use. See [License](License).

### Does APC change or delete my original pictures?
**Never.** APC only reads your originals and always writes new files into the output path.

### Can APC overwrite existing files in my output folder?
No. If a name is taken, APC appends `_2`, `_3`, … — see [No Overwriting](Output-and-Folder-Structure#no-overwriting-_2-_3-).

### Why is a file named `photo_2.png`?
Its name was already taken — by an older file in the output folder or by another result with the same name, typically from a different subfolder. Turn on **Hold the Folder Structure** to keep same-named pictures apart in their own subfolders.

### Why is "Start Conversion" disabled?
All imported pictures already have the chosen output format, so APC is in [Compression Mode](Compression-Mode). Choose another output format to convert, or use **Start Compression**.

### Why doesn't Compression Mode activate?
At least one imported picture has a different format than the output. Compression Mode needs **all** pictures in the output format — use the [format counters](Importing-Pictures#format-counters) to spot and remove the odd ones.

### Can I convert pictures *to* HEIC, AVIF, or RAW?
No — these are input formats. APC writes JPEG, PNG, BMP, WebP, TIFF, TGA, and DDS.

### Why did my transparent picture get a white background?
You converted to **BMP** (flattened on white) or **JPEG** (no transparency at all). Use PNG, WebP, TIFF, TGA, or DDS to keep transparency.

### Why are my DDS files so large?
APC writes DDS **uncompressed** for maximum quality. Use [Compression Mode](Compression-Mode) with DDS output to get DXT5/DXT1 files — details in [Game Textures](Game-Textures).

### Where do the results of a folder import go?
With **Hold the Folder Structure** on: into the same subfolder layout under the output path. With it off: flat into the output path. See [Output and Folder Structure](Output-and-Folder-Structure).

### How many pictures can I process at once?
There is no fixed limit — batches of hundreds or thousands of pictures work. Large RAW or TIFF files simply take longer.

### Does APC need Python or other software?
No. Everything is included.

### Does APC run on macOS or Linux?
APC is made for **Windows 10 and 11**.

### How do I see which version I have?
Open the **Info** window — the version is shown at the top.
