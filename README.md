# Visual QR Studio

Visual QR Studio is a single-file, browser-based application for producing artistic QR codes that remain reliably machine-readable. You provide the content (a URL or any arbitrary text) and a background image, then use a small set of real-time controls to blend the two: fade, zoom, position on both axes, brightness, contrast, and saturation. When the result looks right, you export a high-resolution PNG at up to 6480 by 6480 pixels, suitable for print or digital sharing.

The project intentionally has no build step, no package manager, and no framework. Markup, styles, and logic all live inside one `index.html` file, so the tool can be copied to a USB drive, attached to an email, or dropped onto any static host and used immediately.

## Features

### Custom background images
Upload a PNG, JPG, or SVG file and use it as the backdrop for the QR code. The image is composited behind the code layer and blended with a white overlay, so the code stays legible while the artwork remains visible around and between the modules. SVG input is rasterized at render time, which means vector artwork stays sharp at higher export scales.

### Real-time image controls
Every control updates the preview immediately, so you can judge the final appearance without exporting first.

| Control | Purpose | Default |
|---|---|---|
| Background Fade | Sets the strength of the white overlay between the image and the code. Higher values lighten the background and improve contrast; lower values let more artwork show through. | 65% |
| Zoom | Scales the background image inside the canvas. Useful for cropping into a detail of a larger photo. | 100% |
| Position X / Y | Pans the background image horizontally and vertically to frame the subject behind the code. | Centered |
| Brightness | Lightens or darkens the background image before the overlay is applied. | 100% |
| Contrast | Expands or compresses tonal range, which helps separate a busy image from the code. | 100% |
| Saturation | Controls color intensity, from fully desaturated grayscale to boosted color. | 100% |

### Stylized module rendering
Dark QR modules are drawn as circles rather than squares, giving the code a softer, modern appearance. Alignment patterns are deliberately rendered as traditional squares, because scanners rely on those specific shapes to locate and orient the code. This mixed rendering keeps the aesthetic change without breaking detection.

### High-resolution export
The export routine re-runs the same drawing pipeline on an offscreen canvas sized to the selected multiplier, then converts the result to a PNG download.

| Export scale | Output dimensions |
|---|---|
| 1x | 810 x 810 px |
| 2x | 1620 x 1620 px |
| 4x | 3240 x 3240 px |
| 6x | 4860 x 4860 px |
| 8x | 6480 x 6480 px |

Print work generally benefits from 4x or higher. Screen use rarely needs more than 2x.

### Zero dependencies to install
There is nothing to install, compile, or bundle. The QR matrix library and the Inter typeface are loaded from public CDNs, and everything else is inline. No `node_modules`, no bundler configuration, no lockfile.

### Responsive layout
The interface reflows for desktop and mobile screens. Controls remain reachable on narrow viewports, and the preview canvas scales with the available width.

### Drag-and-drop upload
Images can be dragged directly onto the upload zone instead of using the file picker. This is faster when iterating over several candidate backgrounds.

## Live Demo

Open `index.html` in any modern browser. No server, build step, or installation is required. Double-clicking the file from a file manager is sufficient.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 Canvas | Rendering the QR code, applying image filters, and compositing layers |
| Vanilla JavaScript | All application logic, state management, and export handling |
| CSS3 Custom Properties | Theming, layout, and modern interface styling |
| qrcode-generator | QR matrix generation (loaded via CDN) |
| Inter | Clean, modern typography (loaded via Google Fonts) |

No frameworks. No bundlers. No `node_modules`.

## Getting Started

### Prerequisites

A modern browser with Canvas support and CSS custom property support (Chrome, Firefox, Safari, or Edge from the last several years). An internet connection is needed on first load so the CDN-hosted QR library and font can be fetched; after that, normal browser caching usually covers repeat visits.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/visual-qr-studio.git
cd visual-qr-studio
