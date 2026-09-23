# Getting Started

## System Requirements

- **Windows 10 or Windows 11**
- No Python, no runtimes, no extra libraries, everything APC needs is included

---

## Download and Installation

1. Open the [Releases page](https://github.com/avarwand/APC/releases/tag/apc) and download the latest version
2. Choose your edition:
   - **Portable**: unzip it anywhere (desktop, USB stick) and start `APC.exe`, nothing is installed
   - **Installer**: unzip it and run the installer, then start APC from the Start menu
3. Start APC

> **Windows SmartScreen:** APC is freeware from an independent developer, so Windows may show *"Windows protected your PC"* on the first start. If you downloaded APC from the official releases page, click **More info → Run anyway**. See also [Troubleshooting](Troubleshooting#windows-smartscreen-or-antivirus-warning).

---

## The Main Window

<!-- Screenshot suggestion: annotated main window -->

| Area | What it does |
|---|---|
| **Import rectangle** | Click to browse, or drag & drop pictures and folders onto it. It also lists all accepted formats |
| **Format counters** | One chip per imported format, e.g. `PNG (12)`, click to select those pictures. Gray chips show skipped files, e.g. `XXX (skipped)` |
| **File list** | Every imported picture with its full path |
| **Remove selected / Clear input** | Take pictures out of the list, your files on disk are never touched |
| **Output Format** | The target format: JPEG, PNG, BMP, WebP, TIFF, TGA, or DDS |
| **Hold the Folder Structure** | On by default: pictures imported through folders are saved in the same subfolder layout |
| **Output Path** | The folder where results are written |
| **Start Conversion / Start Compression** | Starts the run, which one is active depends on the [mode](Compression-Mode#when-does-compression-mode-activate) |
| **Size slider** | Only in Compression Mode: the maximum file size per picture |
| **Progress bar** | Shows the progress; the window stays responsive during the run |
| **Info** | Opens the Info window with formats, features, and version |

---

## Your First Conversion

1. **Import** pictures: drag them, or a whole folder, onto the import rectangle
2. **Check the list**: the format counters show what was recognized; gray chips show what was skipped
3. **Choose the Output Format**, e.g. PNG
4. **Choose the Output Path**
5. Click **Start Conversion**
6. Read the **summary** at the end, done!

Next: learn all the ways to [import pictures](Importing-Pictures).
