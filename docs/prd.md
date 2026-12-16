# Product Requirements Document: Ironcomb Barber and Grooming Club

- Repository: `w0016-barber-grooming-club`
- Concept: Traditional barbershop and grooming club
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Bold vintage letterpress with barber-pole stripes and oxblood accents

## 1. Product Summary
Ironcomb is a design stock traditional barber and grooming club site with a service price list, appointment tray, grooming journal, and visit guide.

## 2. Goals
- List every barbering service with time, price, and what is included.
- Make appointment requests and walk-in expectations clear.
- Offer practical grooming notes.
- Deliver a bold vintage letterpress design with barber-pole stripes.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Local clients who want classic cuts and shaves, plus gift buyers looking for grooming services.

## 5. Brand and Visual Direction
Bone paper and ink black canvas with oxblood accents, Big Shoulders Display condensed headlines, Libre Franklin body copy, barber-pole stripe bands, and letterpress borders. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/services.html` | Chair list catalog with search, filters, and chair |
| `pages/services/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/visit.html` | Visit |
| `pages/aftercare.html` | Aftercare |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Chair time, Best for, Included, Finish), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent appointment tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `barber-grooming-club` for favorites and appointment tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.IroncombApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-barber-grooming-club/VERIFICATION.md`.
