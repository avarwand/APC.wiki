# Troubleshooting

## Files are skipped on import
Look at the **gray chips** above the file list — they show the skipped format, e.g. `XXX (skipped)`.

- The format is not supported → see [Supported Formats](Supported-Formats)
- The extension is wrong or missing (`NO EXT (skipped)`) → rename the file with its correct extension
- Unsupported files inside dropped folders are skipped too — that is normal

---

## Drag & drop does not work
Windows blocks drag & drop from Explorer into a program that runs **as administrator**. Start APC normally (not *Run as administrator*) and try again. Clicking the import rectangle always works as an alternative.

---

## Windows SmartScreen or antivirus warning
APC is freeware from an independent developer and is not code-signed, so Windows SmartScreen may warn on the first start. Some antivirus programs also flag single-file Windows programs by heuristics.

- Download APC **only from the official [Releases page](https://github.com/avarwand/APC/releases)**
- SmartScreen: **More info → Run anyway**
- If your antivirus blocks it, you can report a false positive to your antivirus vendor

---

## A RAW file cannot be converted
Very new camera models may not be supported yet by the RAW decoding library included in APC. Convert the file with your camera maker's software to DNG or TIFF, then use APC — and let us know the camera model by email.

---

## A picture fails during conversion
The other pictures are still processed; the summary lists the failed ones. Common causes:

- The file is damaged or incomplete (e.g. an interrupted download)
- The extension does not match the real content — open the file in another viewer to check

---

## The compression target is not reached
Every format has a minimum size. Pictures that cannot reach the target are saved at their **smallest possible size** and reported in the summary. For photos, JPEG and WebP reach much smaller sizes than PNG, BMP, TIFF, or TGA.

---

## I can't find my results
- **Hold the Folder Structure ON**: pictures from folder imports are inside a subfolder named like the dropped folder
- **Hold the Folder Structure OFF**: everything is directly in the output path
- Results may carry `_2`, `_3`, … or `_compressed` in their names

See [Output and Folder Structure](Output-and-Folder-Structure).

---

## Reporting a Bug
Send an email to 📧 [avarwand@yahoo.com](mailto:avarwand@yahoo.com) with:

1. Your APC version (shown in the **Info** window)
2. Your Windows version
3. What you did, step by step, and what happened
4. The format of the affected files — a sample file helps a lot
