# Flo. / DarkSlayer995 — Cyber Defense Edition

A fully static personal portfolio for Flo, known online as DarkSlayer995. Built with semantic HTML, CSS, JavaScript, and local SVG assets. Compatible with GitHub Pages; no packages, build step, backend, database, external fonts, analytics, or API keys are required.

## Preview

Open index.html in a modern browser. For an HTTP preview, use an existing local static server or, if Python is installed, run python -m http.server 8000 from this directory and open http://localhost:8000. Stop the server with Ctrl+C.

## Source

- index.html: portfolio content, navigation, metadata, native expandable Astra details.
- styles.css: reusable design tokens, red/blue visual system, responsive layouts, focus states, reduced-motion rules.
- script.js: mobile navigation, active sections, header glass state, brief reveal animations, footer year.
- assets/favicon.svg: custom F/ branding.
- assets/defense-visual.svg: decorative dual-color shield with lightweight SVG animation.
- assets/astra-infrastructure.svg: conceptual network protection diagram.
- assets/icons/: organization and technical icons, including Undefined SS.

All professional descriptions, Astra information, contact details, recommendation statements, destination links, and GTM.Network's November 29, 2026 departure date are preserved. Undefined SS is the newly added current role. Security graphics are conceptual illustrations, not live monitoring or performance claims.

## Maintain the design

Change shared colors, spacing, borders, and transitions in the :root properties in styles.css. Red identifies detection and analysis; blue identifies engineering and protection. Add experience entries to the existing experience-grid. GTM uses the past-experience modifier for its separate horizontal layout. Keep the source SVGs local and retain accessible labels.

The stylesheet and script references include a version parameter. Bump that parameter when publishing future asset updates so browsers request the matching files.

## Accessibility and privacy

Content remains available without JavaScript. The mobile navigation expands as plain HTML when scripting is unavailable. Keyboard focus, Escape-to-close navigation, semantic headings, descriptive links, and native details/summary are supported. CSS and animated SVGs honor prefers-reduced-motion. Reveal animations do not leave content hidden while waiting for JavaScript.

No tracking, cookies, client-side storage, advertising resources, or embedded third-party services are used. Astra is a private project: keep its public description high-level and never publish internal detection methods, credentials, or private source code.

## Review and publish

The redesign is prepared on feature/portfolio-v2. Review it before merging into main. GitHub Pages is already configured for main and the repository root, so publication requires no hosting configuration changes. This work does not automatically commit, push, merge, or deploy.

Validation includes the six requested widths (1920, 1440, 1024, 768, 390, and 320px), keyboard/mobile navigation, JavaScript-free content and native details, local assets, external destinations, reduced-motion styles, console errors, original-content comparison, and Git diff checks.
