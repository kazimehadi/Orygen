# Orygen — Agency Website

A single-page marketing site for **Orygen**, built with plain HTML, CSS and
JavaScript (no build step, no framework) so it can be pushed straight to
GitHub Pages and later pointed at a custom domain.

Design direction is inspired by Riveup Digital and Musemind — dark navy +
orange brand palette (pulled directly from your logo), an animated orbit
motif in the hero, scroll reveals, a magnetic-button nav, and section-by-
section motion without needing a JS framework.

## 1. Preview it locally

No build tools needed. From this folder, run any static server, e.g.:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

or just double-click `index.html` (some browser security settings may block
the Google Fonts request over `file://` — a local server avoids that).

## 2. Put it on GitHub

```bash
cd orygen-website
git init
git add .
git commit -m "Initial Orygen website"
git branch -M main
git remote add origin https://github.com/<your-username>/orygen-website.git
git push -u origin main
```

## 3. Turn on GitHub Pages (free hosting, no domain needed yet)

1. On GitHub, open the repo → **Settings** → **Pages**.
2. Under "Build and deployment" → Source, choose **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)` → **Save**.
4. Your site will be live in a minute or two at:
   `https://<your-username>.github.io/orygen-website/`

## 4. When you buy a domain later

1. Add a `CNAME` file to the repo root containing just your domain, e.g.:
   ```
   orygen.agency
   ```
2. At your domain registrar, point the domain at GitHub Pages:
   - `A` records for the apex domain → GitHub's IPs (`185.199.108.153`,
     `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)
   - or a `CNAME` record for `www` → `<your-username>.github.io`
3. In repo Settings → Pages, enter your custom domain and enable
   **Enforce HTTPS** once it verifies.

## 5. Wiring up the contact form

The form in the Contact section is fully styled but not connected to an
inbox yet (static sites can't send email on their own). Easiest options:

- **[Formspree](https://formspree.io)** – free tier, 2 minutes to set up.
  Change the `<form>` tag in `index.html` to:
  ```html
  <form class="contact__form" id="contactForm" action="https://formspree.io/f/yourFormId" method="POST">
  ```
  and you can remove the `preventDefault()` handling in `js/main.js` (or
  leave it — Formspree also works via `fetch`, see their docs).
- **[Getform](https://getform.io)** or **Basin** work the same way.
- Or wire it to a Google Sheet with a Google Apps Script web app.

## 6. Things to personalize before launch

- `hello@orygen.agency` — swap for your real inbox everywhere it appears
  (contact section + footer).
- LinkedIn is already wired to
  `https://www.linkedin.com/company/orygen-agency`. Add Instagram/X/
  Facebook/Behance links in the footer's "Connect" column and the `<head>`
  meta tags once you have them.
- Replace the placeholder FAQ answers / timelines with your real numbers
  once you've run a few projects.
- The "Tools we build with" marquee lists the platforms mentioned in your
  brief (WordPress, Shopify, Webflow, Figma, etc.) rather than fake client
  logos — swap in real client logos there once you have case studies to
  show, alongside a genuine testimonials section.
- `assets/logo.png` is your uploaded logo; `assets/favicon-src.png` /
  `favicon-*.png` are cropped/resized versions of the icon mark used for
  the browser tab and nav bar.

## File structure

```
orygen-website/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   ├── logo.png            # full logo lockup you uploaded
│   ├── favicon-src.png      # cropped icon mark (used in nav)
│   └── favicon-*.png/.ico   # generated favicon sizes
└── README.md
```

## Tech notes

- No dependencies to install — Google Fonts (Inter, JetBrains Mono) and
  Fontshare (Clash Display) load from CDN; everything else is hand-rolled
  vanilla JS (scroll reveals via `IntersectionObserver`, a marquee and
  orbit animation via CSS `@keyframes`, a magnetic-button effect and
  custom cursor via `mousemove`).
- Fully responsive down to small mobile, with a `prefers-reduced-motion`
  fallback that disables animation for people who've asked their OS to
  reduce motion.
- Everything after "About Orygen" is copy you should feel free to edit —
  it was written honestly for a new studio (no invented client logos,
  fake stats, or testimonials) so you're not shipping anything you'd need
  to walk back later.
