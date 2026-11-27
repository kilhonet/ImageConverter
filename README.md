# ImageConverter

**A free Windows image converter: drag in your images and turn them into JPG · PNG · GIF · WEBP · TIFF with one click.**

English · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/imageconverter?lang=en)

![ImageConverter screen](images/imageconverter-en.png)

## Overview

An iPhone HEIC photo that won't open on your PC, a batch of photos to shrink for your blog, a PDF you need as one picture per page — ImageConverter takes care of it.

Drag files or folders into the window and click the **Convert to** button. That's it. JPG is saved smaller with MozJPEG, and when you set a size the image is scaled to it with its proportions kept. You can also convert straight from File Explorer with a right-click.

Results are always saved as **new files**. ImageConverter never overwrites your originals or any existing file.

## Features

- **Many at once** — Add several files, or whole folders (subfolders included), and convert them in one go.
- **6 output formats** — JPG · PNG · GIF · WEBP · TIFF · PDF.
- **Wide input support** — JPG, PNG, GIF, BMP, WEBP, TIFF, HEIC, AVIF, PSD, PDF, SVG, TGA, ICO and more.
- **Smaller JPGs** — MozJPEG stores the same quality in fewer bytes.
- **Resize with proportions kept** — Set only the width or the height; the other follows the aspect ratio.
- **PDF → images** — Saves each page of a multi-page PDF as its own picture.
- **Combine into one PDF** — Puts the images and PDFs in the list into a single PDF, in list order.
- **Recognized without an extension** — The format is read from the file's content, not its name.
- **Originals protected** — If the name is taken, it saves as `photo (1).jpg` instead.
- **Rename** — Save results under the original name, or with a sequential number (`MyImage001`), text added before/after, or a random name.
- **Collect under the original folder** — Gather the results in a folder such as `Converted` beneath each original's folder.
- **Tidy up after converting** — Remove converted files from the list and move converted originals to the Recycle Bin.
- **Explorer right-click menu** — On Windows 10 and 11, including the Windows 11 default menu.
- **Drag to convert** — While dragging files in File Explorer, press `Alt`: a format menu appears around the cursor, and dropping on it converts right away.
- **23 languages** — Follows the Windows regional format, or pick one yourself in Config.
- **Dark theme** — Choose System · Light · Dark.

## Download / Installation

| Type | Link |
|---|---|
| Installer | [Download](https://down.kilho.net/imageconverter?lang=en) |
| Portable (ZIP) | [Download](https://down.kilho.net/imageconverter?lang=en&nosetup) |

The installer opens ImageConverter as soon as it finishes and registers the Start menu entry and the Explorer right-click menu; it also puts an icon in the notification area when Windows starts, so drag to convert is ready. For the portable version, unzip it and run `ImageConverter.exe` — keep the `vendor` folder next to the executable. **The Explorer right-click menu and drag to convert come with the installer.**

## Usage

### Getting started

1. Start ImageConverter. An empty file list appears.
2. Drag the image files or folders you want to convert into the list. Only files whose format is recognized are added; the **Type** column shows the source format and **Status** shows `Ready`.
3. In the size box at the bottom left, choose **Original**, **Width** or **Height**. Choosing Width or Height shows a size (px) box next to it.
4. Check the output format. The button at the bottom right shows it, e.g. **Convert to JPG**. To change it, **right-click** the button and pick JPG · PNG · GIF · WEBP · TIFF · PDF.
5. Click the button. A progress bar appears and each file's status goes `Convert` → `Success`.
6. By default, converted files are saved in the **same folder as the original**, with the same name and the new extension.

### Screen layout

**Main window**

| Element | What it does |
|---|---|
| File list | **FileName** · **Type** (detected source format) · **Status** (`Ready` / `Convert` / `Success` / `Fail`) |
| Right-click on the list | **Delete Selected** · **Delete All** |
| Size choice | **Original** · **Width** · **Height** |
| Size box | Type a number, or pick a common size with the `▾` button (shown only for Width or Height) |
| **Convert to JPG** button | Click to start. Right-click to choose the output format |
| Gear button | On the right of the title bar (left of Minimize). Opens the **Config** window |

**Config → General**

| Element | What it does |
|---|---|
| **Output Path** | **Original File Folder** · **Subfolder** · a chosen folder (default `Desktop\ImageConverter`). Choose **Select Folder…** to change it |
| **Folder name** | With **Subfolder**, the name of the folder created beneath the original's folder (default `Converted`) |
| **Format** | JPG · PNG · GIF · WEBP · TIFF · PDF (the same setting as the button's right-click menu). With JPG · WEBP · PDF a quality box (40–100, default 75) appears next to it; quality is remembered per format |
| **Theme** | **System** · **Light** · **Dark** |
| **Language** | **System** (Windows regional format) or one of 23 languages |
| **Hold and drag** | Start a drag while holding this key to open the drag-to-convert menu — **Off** (default) · Ctrl · Shift · Alt |
| **Press while dragging** | Press this key during a drag to open the drag-to-convert menu — default Alt |
| **Rename** | **Original name** (default) · **Sequential number** · **Add text before/after** · **Random** |
| **Name and digits** | For **Sequential number** — the leading text and the number of digits (1–6). E.g. `MyImage` + `001` → `MyImage001`, `MyImage002` … |
| **Text to add** | For **Add text before/after** — **Before** or **After**, and the text. E.g. `Fix_photo`, `photo_Fix` |
| **Length** · **Characters** | For **Random** — the name length (4–64, default 8) and the characters to use (any of uppercase · lowercase · digits · symbols) |
| **Example** | Shows the name the current rule will produce |
| **Remove converted files from the list** | When on, rows that converted successfully leave the list when the run ends |
| **Move converted originals to the Recycle Bin** | When on, each successfully converted original goes to the Recycle Bin |
| **Run at startup** | Puts the notification-area icon up when you sign in to Windows, so drag to convert is ready (installed version only) |

Changes are saved right away; press `Esc` to close the window. **About** shows the version, author, website and license.

### When you want to…

**Turn iPhone photos (HEIC) into JPG**
Drag the HEIC files, or the folder holding them, into the list, leave the format at **JPG** and click. Photos are saved **upright** according to the rotation recorded by the phone, so there's no need to turn sideways shots by hand.

**Size photos for a blog or online shop**
Choose **Width** in the size box and pick the width you want, such as `1280`. The height follows the aspect ratio, so nothing gets squashed. For a value not in the list, just type the number (1–30000). Photos narrower than that width are also brought to it.

**Make every image the same height, like thumbnails**
Choose **Height**: all results share the same height and each width follows its own proportions. Handy for lining up a mix of landscape and portrait shots in one row.

**Shrink files to send by email or messenger**
With **JPG**, MozJPEG stores the same quality in a smaller file. To go further, lower the quality box next to **Config → Format** to around 60 and reduce the size with **Width** as well. Saving as **WEBP** usually comes out smaller than JPG.

**Keep a transparent background**
PNG, SVG and other images with transparency keep it when saved as **PNG** or **WEBP**. JPG can't hold transparency, so choose PNG or WEBP for logos and icons.

**Export an SVG logo as a PNG at the size you need**
Add the SVG, set **Width** to something like `512`, and convert to **PNG**. Rather than enlarging a small picture, it **draws the image fresh at that size**, so it stays sharp even when large.

**Turn a PDF into one image per page**
Add a PDF and convert: each page is saved as a numbered file — `document-001.jpg`, `document-002.jpg` … With **Original** pages come out at on-screen size; with **Width** they are drawn sharply at that width. The background is white. The status shows `Success` once every page is saved.

**Combine several photos or documents into one PDF**
Right-click the button, choose **PDF** and click **Convert to PDF**: every file in the list goes into a single PDF, **in list order**. Images and PDFs can be mixed; a PDF's pages go in as they are.
- Handy for sending several receipt photos as one document, or merging scanned pictures with an existing PDF.
- The file name and location follow the first file in the list, and the **Rename** rule applies too. E.g. if `receipt1.jpg` comes first, you get `receipt1.pdf`.
- The size setting applies to images, and transparent areas become white. Set the quality box next to **Config → Format** to **100** to keep the images without any quality loss.

**Change an animated GIF into WEBP**
When the output format is **GIF** or **WEBP**, every frame of an animation is carried over. Converting an animated GIF to WEBP keeps the motion and cuts the size. Saving as JPG · PNG · TIFF stores the first frame.

**Save WEBP without any quality loss**
Set **Config → Format** to **WEBP** and raise the quality box next to it to **100**, and it is saved losslessly. Use it to keep an exact pixel-for-pixel copy that's smaller than PNG.

**Convert all the images in a folder**
Drag a whole folder in: it scans every subfolder and adds only the image files. Other files such as documents or videos are left out automatically, and the same file is never added twice.

**Handle files with no extension or the wrong one**
ImageConverter reads the format from the **file's content**, not its name. Files with no extension, or a `.jpg` that is really a PNG, are recognized correctly, and the result gets the proper extension.

**Collect the results in one folder**
In **Config → Output Path**, choose the folder option and every result goes there. The default is `Desktop\ImageConverter`, and it's created when you convert if it doesn't exist yet. Choose **Select Folder…** to use another folder. To keep results next to the originals, choose **Original File Folder**.

**Keep the results in their own folder next to the originals**
Choose **Subfolder** in **Config → Output Path** and the results gather in a `Converted` folder beneath each original's folder. The folder is created when you convert if it doesn't exist yet; change its name in the **Folder name** box. Even when you convert photos from several folders at once, each result lands beneath its own folder and never mixes with the originals. The Explorer menu and drag to convert follow this setting too.

**Give the results sequential names**
In **Config → Rename**, choose **Sequential number** and enter `MyImage` and `001` in **Name and digits**: results are saved as `MyImage001.jpg`, `MyImage002.jpg` … If a name is already taken in the destination folder, it moves on to the next number. The **Example** box below previews the name. For a PDF, the page number follows that name, as in `MyImage001-001.jpg`.

**Tag the original name, or save under a random name**
Choose **Add text before/after** and enter text in **Text to add**: with **Before** you get `Fix_photo.jpg`, with **After** `photo_Fix.jpg`. **Random** saves under a name that doesn't reveal the original, using the **Length** (4–64) and **Characters** (uppercase · lowercase · digits · symbols) you choose. Renaming applies in the main window, the Explorer menu and drag to convert alike.

**Clean up the originals right after converting**
In **Config**, turn on **Remove converted files from the list** and the rows that converted successfully leave the list when the run ends. Turn on **Move converted originals to the Recycle Bin** and each successfully converted original goes to the Recycle Bin. Nothing is deleted permanently, so you can restore them from the Recycle Bin; originals in places without a Recycle Bin, such as a network share, stay where they are. These settings apply when converting from the main window and the Explorer menu, not to drag to convert.

**A file with the same name already exists**
Nothing is overwritten. If `photo.jpg` exists, the result is saved as `photo (1).jpg`, `photo (2).jpg` and so on. Even shrinking a JPG into JPG leaves the original untouched.

**Convert straight from File Explorer**
Select one or more images in File Explorer, right-click → **ImageConverter** → **Convert to WebP**, **Convert to PNG**, **Convert to JPG** or **Convert to PDF**. A window opens with those files; pick a size and click the button. **Convert to PDF** combines all the selected files into one PDF.
- Results are saved in the **same folder as the originals** (beneath it when **Output Path** is **Subfolder**), and the window closes by itself when it's done.
- Right-click other files and convert again: each opens its own window, so they can run at the same time.
- The menu appears when you select JPG · PNG · GIF · BMP · WEBP · TIFF · HEIC · AVIF · PSD · PDF · SVG · TGA files.

**Convert by dragging, without opening the window**
While dragging image files or folders in File Explorer, press `Alt` once: a round menu with six slots — JPG · PNG · GIF · WEBP · TIFF · PDF — appears around the cursor. Release the mouse button over the slot you want and the conversion starts at once. Dropping on **PDF** combines all the dragged files into one PDF.
- Results are saved in the **same folder as the originals** (beneath it when **Output Path** is **Subfolder**), using the size, quality and renaming saved in ImageConverter.
- The menu shrinks into a progress ring while it works and leaves a ✓ when it's done.
- Dropping in the center of the menu does nothing. During a conversion, click the ring or press `Esc` to stop.
- Change the keys in **Config**. **Press while dragging** (default Alt) is the key you press mid-drag; **Hold and drag** (default **Off**) is the key you hold before you start dragging. Each can be Ctrl · Shift · Alt, or **Off**.

**Open it quickly from the notification area**
The installed version puts an ImageConverter icon in the notification area when Windows starts. Click it to open ImageConverter, or to bring its window to the front if it's already open. Right-click the icon and choose **Exit** to close it; drag to convert pauses until it's back. Turn off **Config → Run at startup** and the icon no longer appears from your next sign-in.

**Use a dark screen**
Choose **Dark** in **Config → Theme**. With **System**, it follows the Windows light · dark setting.

**See the screen in another language**
Pick a language in **Config → Language** and the screen switches to it right away. With **System**, it follows the Windows regional format.

**Make the same photos in several formats**
The list stays after converting (unless **Remove converted files from the list** is on). Right-click the button, switch the format and click again to produce the same files in another format.

**Tidy up the list**
Select the rows to remove (`Ctrl` · `Shift` for several), right-click the list and choose **Delete Selected**. To clear everything, choose **Delete All**. Rows are only removed from the list; the actual files are not deleted.

**Stop in the middle of a conversion**
Close the window and it asks **Stop converting and quit?** Click **Yes** and it finishes the file in progress, then quits. Results already saved stay where they are.

## Configuration

Changes made in **Config**, and the size choice in the main window, are remembered automatically for next time.

| Item | Default |
|---|---|
| Format | JPG |
| Size | Original (Width 640 / Height 540) |
| Quality | 75 (JPG · WEBP · PDF each) |
| Output Path | Original File Folder (chosen-folder default: `Desktop\ImageConverter`) |
| Folder name | `Converted` |
| Rename | Original name |
| After converting | Both off |
| Theme | System |
| Language | System — Windows regional format (English if not supported) |
| Run at startup | On (installed version) |
| Hold and drag | Off |
| Press while dragging | Alt |

## Requirements

- Windows 10 · Windows 11 (64-bit)
- Everything needed for conversion is included — nothing else to install. No administrator rights are needed to run the program.
- The Internet connection is used only for new-version notices. All conversion happens on your PC.

## Updates

ImageConverter does **not** update itself. At startup (and, for the installed version, when Windows starts) it checks for a new version and shows a notice; clicking **Yes** opens the download page and closes the program. New versions are released manually after internal verification and announced on the [ImageConverter page](https://kilho.net/imageconverter). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

ImageConverter is **freeware**. Use it free of charge and without restriction anywhere — at work, at home, in government offices, at school — and redistribute it freely.

## Links

- Website: <https://kilho.net/imageconverter>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
