# presentasi-ruang-bakat

Slide deck for the **Webinar Ruang Bakat** "Perubahan Itu Konstan: Siapkan Kompetensi di Era Intelligence Revolution" (Tantangan Kompetensi Masa Depan & Peluang Remote Job Global).

The deck is a single self-contained HTML file with inline CSS and JavaScript. There is no build step and no dependencies to install.

## Contents

| File | Description |
| --- | --- |
| `index.html` | The full presentation (12 slides) |
| `logo-light.png` | Ruang Bakat logo shown on every slide |
| `ikigai-instagram.png` | Ikigai diagram used on slide 5 |
| `slide4-ai-work.jpg` | Background image used on slide 6 |
| `qr-ruang-karier.svg` | QR code to ruangbakat.id/layanan?layanan=karier, shown on the closing slide (10) |
| `README.md` | This file |

## Running the presentation

Open `index.html` in a modern browser (Chrome, Firefox, Safari, or Edge). Keep the image files in the same folder as `index.html`, because the slides reference them with relative paths.

### Navigation

| Action | Result |
| --- | --- |
| `→`, `Space`, or click anywhere | Next slide |
| `←` | Previous slide |
| `‹` / `›` arrow buttons (bottom center) | Previous / next slide (disabled on the first / last slide) |
| Click an interactive card (slides 4, 5, 8, 12) | Open a detail popup |
| `Esc` or click outside the popup | Close the popup |
| `H` | Hide or show the navigation hints, arrow buttons and slide counter (for screen sharing) |

The slide counter in the top-right corner shows the current position (for example `3 / 12`).

## Slide outline

1. **Title** - Webinar title, speaker name and role, date and time, and Zoom details
2. **Tentang Saya** - Speaker profile: role, highlights, and background
3. **Opening** - "Bumi kita tidak pernah diam" intro with an animated solar system
4. **Empat Revolusi** - Agricultural, Industrial, Information, and Intelligence revolutions (clickable cards with details)
5. **Ikigai** - Ikigai diagram and the four Ikigai questions, with short descriptions
6. **Apa yang Berubah** - From→to contrast of what changes in the Intelligence Revolution
7. **Kompetensi yang Perlu Disiapkan** - Four competencies: adaptasi, berpikir kritis, belajar cepat, menciptakan nilai
8. **Individual Contributor** - Three remote job examples with links to job boards (clickable cards)
9. **Great Time to Be Alive** - Learning and creating in the AI era
10. **Closing** - Call to action and closing message
11. **Thank You** - Contact links (email and website). Clicking a link does not advance the slide.
12. **Lampiran** - Backup remote job examples for Q&A (not part of the main talk)

## Editing the content

All content lives in `index.html`:

- **Speaker name and role:** the `.speaker-name` and `.speaker-role` elements on the title slide
- **Event date, time, and platform:** the `.event-info` block on the title slide
- **Call to action:** the closing slide (10) links to Ruang Karier and WhatsApp consultation. If the link changes, also regenerate `qr-ruang-karier.svg`.
- **Card details and links:** the `data-title`, `data-content`, and `data-link` attributes on the cards
- **Colors and layout:** the `:root` variables (for example `--gold`) and the CSS in the `<style>` block

Each slide is a `<div class="slide">` element inside the `<body>`. To add or reorder slides, copy an existing slide block. The slide counter is updated by the script at runtime, but each slide's `progress` text (for example `3 / 12`) should also be updated by hand so the static HTML stays correct.

## Tech

- Plain HTML, CSS, and vanilla JavaScript
- Fonts use the system UI font stack (`Segoe UI`, `system-ui`, and similar)
- Designed for 16:9 screens and tested at 1920×1080, 1440×900, 1366×768 and 1280×720
