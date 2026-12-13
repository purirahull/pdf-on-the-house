# PDF On The House

**Every PDF tool you need. On the house.**

22 free PDF tools that run entirely in your browser. Merge, split, compress, OCR, convert Word, Excel and PowerPoint, sign, redact, protect and unlock PDFs, without uploading a single byte.

👉 **Live site: [purirahull.github.io/pdf-on-the-house](https://purirahull.github.io/pdf-on-the-house/)**

---

## Why this exists

Most "free" PDF websites work the same way: you upload your file to their server, they process it, and you download the result. Then you hit a limit, like "2 tasks left today", "file too large" or "OCR is a Premium feature", and you're asked to pay.

That model has two problems:

1. **Privacy.** Your contracts, bank statements, ID cards and medical reports end up on someone else's computer.
2. **Paywalls.** Basic operations that your own device can easily do are locked behind a subscription.

PDF On The House does it differently:

- 🔒 **Zero uploads.** All processing happens locally in your browser using JavaScript and WebAssembly. Your files never leave your device.
- 💸 **Actually free.** No premium plan, no trials, no sign-up, no daily limits, no watermarks on your files.
- 🧑‍💻 **Open source.** Every line of code that touches your files is right here for you to read.
- ⚡ **Fast.** No upload or download wait. Most tools finish in about a second.

---

## Tools

### Organize
| Tool | What it does |
|---|---|
| **Merge PDF** | Combine several PDFs into one, in the order you choose |
| **Split PDF** | Split into one file per page, or one file per custom range (e.g. `1-3, 4-end`) |
| **Extract pages** | Keep only the pages you pick, in a single PDF |
| **Remove pages** | Delete the pages you don't need |
| **Organize pages** | Visual page grid: drag to reorder, rotate or delete individual pages |

### Optimize
| Tool | What it does |
|---|---|
| **Compress PDF** | Shrink scanned and image-heavy PDFs (light, medium or strong) |
| **Repair PDF** | Rebuild a damaged PDF's structure, or recover pages by redrawing them |
| **OCR PDF** | Make scanned PDFs searchable and copyable, or export the text as `.txt` |

### Convert to PDF
| Tool | What it does |
|---|---|
| **JPG to PDF** | Turn JPG, PNG or WebP images into one PDF (fit to image or A4) |
| **Word to PDF** | Convert `.docx` documents |
| **Excel to PDF** | Convert `.xlsx`, `.xls`, `.csv` and `.ods` spreadsheets into tidy landscape tables |
| **PowerPoint to PDF** | Convert `.pptx` slides, keeping text, pictures, shape colours and backgrounds |

### Convert from PDF
| Tool | What it does |
|---|---|
| **PDF to JPG** | Save every page as a JPG or PNG image (zipped when there are several) |
| **PDF to Word** | Extract the text and paragraphs into an editable `.docx` |

### Edit
| Tool | What it does |
|---|---|
| **Rotate PDF** | Rotate all, odd or even pages |
| **Page numbers** | Add page numbers in six positions and four formats (`1`, `Page 1`, `Page 1 of 10`, `1 / 10`) |
| **Watermark** | Stamp text diagonally, centred, at the top or bottom, with your own colour and opacity |
| **Sign PDF** | Draw your signature with a mouse, finger or trackpad and place it on any page |

### Security
| Tool | What it does |
|---|---|
| **Redact PDF** | Drag boxes over private information. Redacted pages are flattened so the hidden text is truly removed, not just covered |
| **Protect PDF** | Add a password, with options to block printing or copying |
| **Unlock PDF** | Remove the password from a PDF you're allowed to open |
| **Compare PDFs** | See which lines were added or removed between two versions of a document |

---

## How your data is handled

Nothing is ever sent to a server. The site only keeps a few things **in your own browser** so it feels familiar when you come back:

| What | Where | How long |
|---|---|---|
| Tool settings (e.g. compression level, watermark text) | `localStorage` | Until you clear them |
| Recently used tools | `localStorage` | Until you clear them |
| Files you're working on (so a refresh doesn't lose your work) | `IndexedDB` | **Automatically deleted after 24 hours** |
| Passwords | Nowhere | Never stored, not even in settings |

The home page shows exactly what's stored right now, and the **Clear my data** button wipes all of it in one click.

---

## How it works

The whole site is static HTML, CSS and JavaScript. There is no backend, database or build step.

| Library | Used for |
|---|---|
| [`@cantoo/pdf-lib`](https://github.com/cantoo-scribe/pdf-lib) | Creating and editing PDFs (merge, split, rotate, watermark, page numbers, sign) plus encryption for Protect and Unlock. It's a maintained version of pdf-lib with password support. |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Reading and rendering PDF pages (thumbnails, PDF to JPG, compress, redact, text extraction) |
| [JSZip](https://stuk.github.io/jszip/) | Zipping multiple outputs, building `.docx` files, reading `.pptx` files |
| [Tesseract.js](https://tesseract.projectnaptha.com/) | OCR, running as WebAssembly in your browser |
| [Mammoth](https://github.com/mwilliamson/mammoth.js) | Reading `.docx` files for Word to PDF |
| [SheetJS](https://sheetjs.com/) | Reading spreadsheets for Excel to PDF |
| [html2canvas](https://html2canvas.hertzen.com/) | Drawing converted Word and Excel pages |

The heavier libraries (OCR, Word, Excel) are **loaded only when you open a tool that needs them**, so the home page stays light.

> **A note on CDNs:** the libraries themselves are downloaded from public CDNs (cdnjs and jsDelivr), and OCR language data comes from Tesseract's CDN. That's just code and dictionaries coming *to* your browser. Your files are never sent anywhere.

### Project structure

```
pdf-on-the-house/
├── index.html          # The whole app: home page, every tool, styles and logic
├── merge-pdf/
│   └── index.html      # Same app, opens straight into Merge PDF (one folder per tool, for SEO)
├── split-pdf/
│   └── index.html
├── ...                 # 22 tool folders in total
├── sitemap.xml         # Every page, for search engines
└── robots.txt
```

Each tool folder contains a copy of the app with its own title, description and canonical URL. That gives every tool its own page that search engines can index (for example `/merge-pdf/` or `/ocr-pdf/`).

---

## Run it locally

No install or build step is needed. Serve the folder with any static server:

```bash
git clone git@github.com:purirahull/pdf-on-the-house.git
cd pdf-on-the-house

# pick one
python3 -m http.server 8000
# or
npx serve .
```

Then open **http://localhost:8000**.

> Opening `index.html` directly with `file://` mostly works, but the per-tool folders and some browser features behave better over `http://`.

---

## Deploy your own copy

It's a static site, so it runs anywhere that serves files.

**GitHub Pages (free)**
1. Fork this repo.
2. Go to **Settings → Pages**, set **Deploy from a branch**, choose **main** and **/ (root)**, and save.
3. Your copy is live at `https://<your-username>.github.io/pdf-on-the-house/` within a minute or two.

If you rename the repo or use a custom domain, find and replace `https://purirahull.github.io/pdf-on-the-house/` across the files so the canonical links, sitemap and social tags point to your address.

Netlify, Vercel, Cloudflare Pages and any plain web server work too: just upload the folder.

---

## Known limitations

Being honest about what a browser can and can't do:

- **Compress PDF** re-saves pages as images. It's great for scans and photo-heavy files, but text stops being selectable, and already-lean PDFs may get bigger (the tool tells you when that happens).
- **Word and Excel to PDF** produce image-based pages with a simplified layout. Exact fonts and spacing may differ from the original.
- **PowerPoint to PDF** keeps text, pictures, shape fills and backgrounds. Charts, SmartArt, theme fonts and effects are simplified, and non-Latin text may not render with the built-in fonts.
- **PDF to Word** extracts text and paragraphs, not images or exact layout. For scanned PDFs, run **OCR PDF** first.
- **Redact** flattens the pages you redact into images. That's intentional, so the hidden text is really gone.
- **Compare** compares text line by line, not images or formatting.
- **Watermark and page numbers** use the standard PDF fonts, so they support English letters, numbers and common symbols.
- Very large files are limited by your device's memory, since everything runs locally.

---

## Roadmap

Ideas for what could come next:

- [ ] Light theme toggle
- [ ] Add images, text and shapes to a PDF (full editor)
- [ ] Fill and flatten PDF forms
- [ ] PDF to Excel and PDF to PowerPoint
- [ ] HTML to PDF (pasted HTML)
- [ ] Batch mode: run one tool on many files at once
- [ ] Offline support with a service worker (installable PWA)
- [ ] More OCR languages
- [ ] Translations of the interface

Suggestions are welcome. Open an issue.

---

## Contributing

Contributions of any size are welcome: bug reports, fixes, new tools, design tweaks or translations.

1. Fork the repo and create a branch: `git checkout -b my-improvement`
2. Make your change in `index.html`
3. Test it locally with `python3 -m http.server`
4. Open a pull request describing what you changed and why

**Ground rules for new tools:**
- Everything must run **client-side**. No servers, APIs or uploads, ever.
- No tracking, analytics or ads.
- Load heavy libraries lazily, only when the tool is opened.
- Be clear in the interface about any limitations.

Found a bug? [Open an issue](https://github.com/purirahull/pdf-on-the-house/issues) with the tool name, your browser, and (if you can) the error from the browser console. Please don't attach private documents.

---

## License

See the [LICENSE](LICENSE) file in this repository. The libraries this project uses keep their own licenses.

---

## Credits

Built by [Rahul Puri](https://github.com/purirahull), with a lot of help from the open-source projects listed above. Huge thanks to their maintainers.

If this saved you a subscription, consider giving the repo a ⭐. It helps other people find it.