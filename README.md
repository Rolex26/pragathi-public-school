# Pragathi Public School Website

Static single-page website for **Pragathi Public School** (Hongasandra, Bangalore), built with semantic HTML, custom CSS properties, and vanilla JavaScript — no bundler or build step required.

## Page Sections

- **Navigation (`#navbar`)** — Sticky header with brand links, direct call link, active-section highlighting, and responsive mobile hamburger menu
- **Hero (`#home`)** — Full-bleed banner with preloaded background image (`hero.jpg`) and primary headline
- **About (`#about`)** — School introduction paired with classroom photography
- **Features (`#features`)** — Responsive grid highlighting key academic and campus facilities
- **Gallery (`#gallery`)** — Campus photo grid covering assembly, classroom, sports, computer lab, cultural events, and campus view
- **Admissions (`#admissions`)** — Admissions information with direct phone and email actions
- **Contact (`#contact`)** — Location, office hours, and phone/email contact details
- **Footer** — Summary info and quick links

## Folder Structure

```text
.
├── index.html          # Single-page markup, metadata, and Google Fonts links
├── style.css           # Design tokens (:root), layouts, animations, and responsive breakpoints
├── script.js           # Mobile nav toggle, sticky shadow, active link spy, scroll reveal, smooth scroll
├── hero.jpg            # Active images referenced by index.html and style.css
├── assembly.jpg
├── classroom.jpg
├── computer-lab.jpg
├── cultural-event.jpg
├── sports.jpg
├── reference.jpeg      # Unused design reference image
├── assets/
│   └── images/         # Backup copies of the 6 campus images
├── package.json        # Dev dependency only (shadcn CLI); not needed to run the site
└── package-lock.json
```

> **Image Asset Note:** `index.html` and `style.css` currently load the six `.jpg` files from the **repository root** (e.g., `src="classroom.jpg"` and `url('hero.jpg')`), not from `assets/images/`. Update both root images or switch those paths to `assets/images/<file>.jpg` if you consolidate them later.

## Interactive Features (`script.js`)

- Responsive mobile navigation drawer with animated hamburger toggle
- Sticky navbar shadow applied on scroll
- Passive scroll-spy highlighting the active navigation link per `<section id="...">`
- `IntersectionObserver` scroll-reveal animations for `.reveal` elements
- Smooth-scroll fallback for in-page anchor links

## Customization Guide

1. **Colors & Typography:** Edit `:root` variables in `style.css` (`--navy`, `--navy-dark`, `--burgundy`, `--gold`, `--bg-main`, `--bg-alt`, `--text-dark`, `--text-body`, `--text-muted`, `--border-color`). Fonts (`Playfair Display` and `Source Sans 3`) load from Google Fonts in `index.html`.
2. **Text & Contact Info:** Update school copy, admissions details, phone numbers (`tel:`), and email addresses (`mailto:`) directly in `index.html`.
3. **Photos:** Replace the root-level `.jpg` files (`hero.jpg`, `assembly.jpg`, `classroom.jpg`, `computer-lab.jpg`, `cultural-event.jpg`, `sports.jpg`) keeping the same filenames, or update the references in `index.html` and `style.css`.
4. **Metadata:** Adjust `<title>` and `<meta name="description">` inside `index.html` for SEO.

## Running Locally

No `npm install` or build command is required to preview the site. Open `index.html` directly or serve the directory locally:

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then visit `http://localhost:8000`.

## Deployment

Host the repository root directly on any static host (GitHub Pages, Netlify, Cloudflare Pages, or Vercel) with no build command or output directory override.
