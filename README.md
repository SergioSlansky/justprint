<div align="center">

# JustPrint

**Your photos. Ready to print.**

A little utility for making the moments you love fit the paper you have.

[Get JustPrint](https://raw.githubusercontent.com/SergioSlansky/justprint/main/index.html) · [How it works](#how-it-works) · [Installation](#installation)

</div>

![JustPrint product illustration showing an empty letter-size artboard and compact paper, image and export controls](assets/empty-artboard.svg)

## Make room for the moments that matter.

There is something special about a printed photograph. A favorite family memory on the fridge. A picture tucked into a frame. A last-minute gift that needs to be just the right size.

But getting an image from your phone or computer onto a piece of paper shouldn't require a full design application, a subscription, or a tutorial.

**JustPrint gets out of the way.** Choose the paper. Add your image. Make it fit. Export a print-ready JPEG.

![JustPrint product illustration showing a coastal landscape arranged on a 5 × 7 inch artboard](assets/photo-layout.svg)

### Designed to do one thing well

- **Choose your paper.** Common print presets in portrait or landscape.
- **Make it fit.** Scale proportionally, drag to position, fit, fill, center, or rotate.
- **Print with confidence.** See the effective resolution of your original image and export a high-quality JPEG at 300 DPI.
- **Keep your photos yours.** Images are processed locally in your browser. No uploads, accounts, or server required.

## Installation

JustPrint is a self-contained web app. There is nothing to install, no package manager, and no build step.

### Option 1 — Download

1. Open [index.html](https://github.com/SergioSlansky/justprint/blob/main/index.html) in this repository.
2. Select the **Download raw file** button and save the file to your computer. You can rename it to `JustPrint.html`.
3. Double-click the downloaded HTML file to open it in your browser.

Use a modern browser such as Chrome, Edge, Safari, or Firefox. A desktop browser is recommended for precise image positioning and exporting.

### Option 2 — Clone the project

```bash
git clone https://github.com/SergioSlansky/justprint.git
cd justprint
```

Open `index.html` in your browser. For optional local development:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## How it works

1. **Choose a paper size.** Select Letter, 5 × 7, 4 × 6, or 3 × 5 inches, then choose portrait or landscape.
2. **Add a photo.** Drag an image onto the artboard, click **Choose photo**, or paste a copied image.
3. **Make it fit.** Adjust the scale slider or percentage, or use **Fit** to preserve the entire image and **Fill** to cover the paper. Drag the image to frame it; use arrow keys for small adjustments.
4. **Export JPEG.** Choose the JPEG quality and select Export JPEG. Where the browser supports a save picker, choose a destination. Otherwise, check your browser's Downloads folder.
5. **Print.** Open the exported image in your preferred print application. Select the matching paper size and print at **Actual Size / 100%** when available. Printer hardware and driver settings may leave margins even when the artboard is fully filled.

### Print sizes

All presets export at 300 DPI. Landscape orientation swaps the pixel dimensions.

| Paper size (in) | Portrait pixel dimensions |
| --- | ---: |
| Letter — 8.5 × 11 | 2550 × 3300 |
| 5 × 7 | 1500 × 2100 |
| 4 × 6 | 1200 × 1800 |
| 3 × 5 | 900 × 1500 |

The effective image resolution depends on the original image dimensions and how much you enlarge it. A 300-DPI output file does not magically restore lost detail from a low-resolution source.

## Built for simplicity

JustPrint is written in vanilla HTML, CSS, and JavaScript. The Canvas API renders a white print artboard, and the exporter sets the JPEG's density metadata to 300 DPI. It is designed around a 4-point spacing system, Helvetica Neue, a restrained monochromatic palette, and an orange accent.

No third-party runtime dependencies. No analytics. No network requests required for the editing workflow.

## Project structure

```text
justprint/
├── index.html
├── assets/
│   ├── empty-artboard.svg
│   └── photo-layout.svg
└── README.md
```

## Feedback

If you have an idea that would make preparing a photo for print a little easier, open an [issue](https://github.com/SergioSlansky/justprint/issues).

The Compress icon is from [Font Awesome Free](https://fontawesome.com/icons/classic/solid/compress) (CC BY 4.0, [license](https://fontawesome.com/license/free)). The product illustrations are illustrative previews of the interface.

---

**Add a photo. Make it fit. JustPrint.**

Created by [Sergio Slansky](https://github.com/SergioSlansky).
