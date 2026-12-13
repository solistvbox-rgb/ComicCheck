# ComicCheck

Check and repair a single `.cbz` or `.cbr` comic so that it opens in Emby's built-in comic reader.

**Open the app:** https://solistvbox-rgb.github.io/ComicCheck/

Everything runs locally in your browser. Your file is never uploaded.

## What it checks

- Archive: readable or damaged, RAR named `.cbz` / ZIP named `.cbr`, unnecessary files (`Thumbs.db`, `__MACOSX/`, `.DS_Store`), no page Emby's reader accepts.
- Every image: real format (JPEG, PNG, GIF, WebP, BMP, AVIF, JPEG XL, TIFF, HEIC, SVG) compared with the file extension, upper-case extensions, damaged images, dimensions.

## Why comics fail in Emby

Emby's web comic reader (Emby 4.10 / 4.11):

- only uses files ending exactly with `.jpg .jpeg .png .gif .bmp .webp .svg .jxl .avif` – `001.JPG` is skipped; if all pages are upper case you get *"No supported image files in archive"*;
- reads the size of every `.jpg/.jpeg/.png/.gif/.webp` page from its header, assuming the format matches the extension. A JPEG named `.png`, a file that isn't an image, a `__MACOSX/._001.jpg` file or a JPEG with an unusual header makes the whole book fail with *"Cannot read properties of null (reading 'width')"*.

## Repair

Creates a new `.cbz` (the original stays unchanged):

- lower-case extensions that match the real image format
- removes unnecessary files
- re-saves JPEGs whose header Emby can't read
- optionally converts TIFF, JPEG XL and BMP in every browser (HEIC only if your browser can display it) – to PNG for TIFF/BMP and JPG for JPEG XL/HEIC, or always to JPG or always to PNG
- CBR is always saved as CBZ
- page order is kept; damaged images are only reported

## Libraries

[fflate](https://github.com/101arrowz/fflate) (ZIP), [node-unrar-js](https://github.com/YuJianrong/node-unrar.js) (RAR), [UTIF.js](https://github.com/photopea/UTIF.js) (TIFF) and [jSquash](https://github.com/jamsinclair/jSquash) (JPEG XL), loaded from jsDelivr only when needed.

## Licence

MIT © SoliFlix
