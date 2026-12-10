# Michal Jor — Personal CV Website

Source code for the personal resume website of **Michal Jor**, a QA Engineer. The site has a modern "cyber-grid" look that reflects a passion for technology, clean code, and multimedia, and it is available in **English and Czech**.

## 🚀 Overview

The website works as a digital business card and professional portfolio. It highlights Michal's path from manual testing towards automation and front-end development, with professional experience at companies such as Generali, Gen Digital (Avast), and ŠKODA AUTO.

### Key Features
* **Responsive design:** mobile-first layout using CSS Flexbox and Grid, scaling from smartphones to desktop displays.
* **Czech by default, English on demand:** the site loads in Czech, and a compact **CS | EN** toggle in the top bar switches the whole page to English (the original text). An explicit choice is remembered between visits.
* **Print-ready, language-aware PDF:** the **Print or save as PDF** button opens the browser's print dialog. A dedicated `print.css` produces a clean resume in whichever language is active.
* **Subtle motion:** scanline effects, background parallax, and scroll-reveal animations; reduced-motion preferences disable the motion and reveal content immediately.
* **Modern aesthetic:** dark theme built on CSS variables for easy re-branding.
* **Automated verification:** Playwright tests cover language switching, localization, PDF output, responsive behavior, favicons, and the web manifest. A project-local verification skill documents repeatable browser journeys.

---

## 🛠 Tech Stack

* **HTML5:** semantic markup for SEO and accessibility.
* **CSS3:** custom properties (CSS variables), animations, and Google Fonts (Syne, DM Sans, JetBrains Mono).
* **Vanilla JavaScript:** scroll-reveal animations, background parallax, and the EN/CS language switch (no frameworks or build step).
* **Playwright + TypeScript:** end-to-end tests with strict type checking (`tsc`), plus `pdf-parse` to verify PDF text. The website itself stays plain HTML/CSS/JS.

---

## 📁 Project Structure

```text
MichalJorCV/
├── index.html                    # Main entry point and structural markup
├── favicon.ico                   # Browser tab icon (16/32/48 px)
├── favicon.svg                   # Vector tab icon for modern browsers
├── apple-touch-icon.png          # iOS home-screen icon (180×180)
├── site.webmanifest              # Web app manifest (Android/Chrome icons, colours)
├── assets/
│   ├── screen.css                # Primary styling for web display (incl. language switch)
│   ├── print.css                 # Styles for PDF/print output
│   ├── main.js                   # Scroll animations + background parallax
│   ├── i18n.js                   # EN ⇄ CS language switch + Czech translations
│   ├── photo.jpg                 # Profile photography
│   └── icons/
│       ├── favicon-16x16.png
│       ├── favicon-32x32.png
│       ├── android-chrome-192x192.png
│       ├── android-chrome-512x512.png
│       ├── maskable-icon-512x512.png
│       └── michaljorcv_logo.png  # Master logo (transparent PNG, source for all icons)
├── tests/
│   ├── language-switch.spec.ts   # Playwright: switcher + Czech localization
│   ├── pdf-export.spec.ts        # Playwright: PDF download in EN and CS
│   ├── favicon.spec.ts           # Playwright: favicon links, icon files, transparency, manifest
│   └── helpers/
│       ├── site.ts               # Shared types, expected strings and helpers
│       └── static-server.ts      # Zero-dependency local server used by the tests
├── playwright.config.ts          # Playwright configuration
├── tsconfig.json                 # TypeScript settings (strict) for the tests
├── package.json                  # Scripts and dev dependencies (Playwright, TypeScript, tsx)
├── .cursor/
│   └── skills/
│       └── verify-michal-jor-cv/
│           ├── SKILL.md          # Launch, doctor, drive, evidence, and cleanup instructions
│           ├── features/         # Feature-by-feature verification journeys
│           └── helpers/          # Screenshot and state capture helper
└── README.md                     # Documentation
```

---

## ▶️ Running the Site Locally

The site is plain static files, so you can simply open `index.html` in a browser. To serve it over HTTP instead:

```bash
npm start        # serves the project on http://localhost:4173
```

---

## 🔧 Developer Information

### Customization
The visual theme is controlled by the `:root` variables at the top of `assets/screen.css`. Change the "glow" colour or background depth by adjusting these values:

```css
:root {
  --blue-deep:    #0a0e2e;
  --blue-accent:  #2d6fff;
  --cyan:         #00d4ff;
}
```

### Language Switch (CS ⇄ EN)
An **EN | CS** toggle sits in the top bar next to the PDF button. **Czech is the default** and is shown when the site loads.

* English is the original content and stays in `index.html`; Czech lives in `assets/i18n.js` and is applied on load.
* **Which language opens:** `?lang=` in the URL → the language the visitor chose earlier → Czech. The default itself is not saved, only explicit choices.
* **Changing the default:** edit `DEFAULT_LANG` at the top of `assets/i18n.js` and keep the initial `aria-pressed` / `is-active` button state in `index.html` consistent.
* Translatable elements carry a `data-i18n="key"` attribute. On load, the script remembers each element's original English markup, so switching back restores it exactly.
* An explicit choice is saved in `localStorage` (key `preferredLang`). A link such as `index.html?lang=en` opens the English version directly; unsupported values fall back to Czech.
* `<html lang>`, the tab title, portrait alt text, and meta description are updated with the page content.

**Editing a translation:** change the matching key in the `CS` object in `assets/i18n.js`.

**Adding new text:** add `data-i18n="new-key"` to the element in `index.html` and a `'new-key'` entry to the `CS` object. Keep inline tags and links identical to the English markup.

### Favicon & App Icons
All icons are generated from `assets/icons/michaljorcv_logo.png` (transparent background, brand colour `#02D4FF`). The `<head>` of `index.html` links the `.ico`, the vector `favicon.svg`, the 16/32 px PNGs, the iOS `apple-touch-icon.png`, and `site.webmanifest` (192/512 px and a *maskable* 512 px icon for Android).

* **Transparent:** `favicon.ico`, `favicon.svg`, the 16/32 px PNGs and the 192/512 px Android icons have no background, so they work on light and dark browser tabs.
* **Solid navy `#0B0E2D`:** only `apple-touch-icon.png` and the maskable icon, because iOS fills transparency with black and Android masking needs a full-bleed image.
* Small sizes use a slightly bolder stroke so the thin outline stays visible at 16 px.
* `favicon.ico` and `apple-touch-icon.png` stay in the project root because browsers and iOS request those paths by default.

To change the logo, regenerate these files from the new master image keeping the same names and sizes.

### PDF Generation
The **Print or save as PDF** button opens the browser's print dialog. Because it prints the live page, the PDF matches the language shown when the button is pressed.

* `print.css` hides interactive controls, removes screen-only decoration, reveals scroll-animated content, and renders high-contrast text on white.
* While printing, the document title becomes `Michal Jor – CV` (EN) or `Michal Jor – Životopis` (CS), which browsers use as the default PDF file name. The normal title is restored afterwards.

### Motion and reduced motion
Scroll reveals and background parallax run only when the visitor has not requested reduced motion. The CSS also makes reveal content immediately visible and disables the remaining decorative animations when `prefers-reduced-motion: reduce` is active.

### Page hierarchy
The page uses plain section headings without numbered badges. The top bar is focused on the language switch and print action; the portrait has descriptive alt text in both languages.

---

## ✅ Automated Tests

Tests are written in **TypeScript** with [Playwright](https://playwright.dev/) (`@playwright/test`). Playwright compiles the `.ts` files on the fly, so there is no build step. The config starts the local static server automatically, and external hosts (e.g. Google Fonts) are blocked during tests so runs are fast and deterministic.

```bash
npm install
npm run install:browsers   # one-time Chromium download
npm test                   # run everything
npm run typecheck          # strict TypeScript check of the tests (tsc --noEmit)
npm run test:headed        # watch the browser while tests run
npm run test:report        # open the HTML report
```

| Spec | What it verifies |
|---|---|
| `language-switch.spec.ts` | The switcher is present, labelled and accessible. Czech is shown on load (headings, body text, dates, title, alt text, meta description). Switching to English shows the original text, and a round trip restores it exactly. Every `data-i18n` element is translated. Links and structure are preserved. The choice persists across reloads and `?lang=` works. Keyboard use works. The switcher is hidden in print. No horizontal overflow on a phone viewport. |
| `pdf-export.spec.ts` | The **Print or save as PDF** button triggers printing with the correct language and file title. Real PDFs rendered with `page.pdf()` contain only the selected language (Czech default, English, and CS → EN → CS). No switcher or print-button text leaks into the PDF. |
| `favicon.spec.ts` | Favicon and app-icon declarations, served files, transparency, ICO sizes, and the web manifest and its icons. |

Use the project-local `.cursor/skills/verify-michal-jor-cv/SKILL.md` for the launch/doctor/drive/evidence/cleanup workflow and feature map. Its language-switch helper captures desktop screenshots and a state record in `verification-artifacts/michal-jor-cv/`; keep these proof artifacts when cleaning up test processes.

**Projects:** `chromium` (desktop, all specs) and `mobile-chrome` (Pixel 7 viewport, language-switch spec only).

> The native print dialog cannot be automated, so the PDF journey is verified two ways: by spying on `window.print()`, and by rendering the page with the same print stylesheet via `page.pdf()` and checking the extracted PDF text. `page.pdf()` is Chromium-only, so the PDF spec is skipped in other browsers.

---

## 🎯 Future Roadmap
As stated in the resume, future goals include:
* Moving to automated testing using **Python** and **Playwright** (TypeScript).
* Developing into a front-end developer using **React**.

---

**Contact:** [michal.jor96@gmail.com](mailto:michal.jor96@gmail.com)  
**GitHub:** [@M1CH43LS0N](https://github.com/M1CH43LS0N)
