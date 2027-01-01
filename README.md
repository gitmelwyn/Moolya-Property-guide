# Moolya — India Property Price Guide (Bengaluru)

**Live website:** https://moolya-sepia.vercel.app  
**Static build (GitHub Pages):** https://gitmelwyn.github.io/moolya-property-guide/

Moolya is an interactive web app that helps buyers and sellers in Bengaluru explore indicative **House** and **Land** price ranges on a map, compare localities, and get a quick sell-price range — with Karnataka Kaveri guidance values shown beside market estimates.

> This repository is a public showcase (project overview, screenshots, and live links). The application source code is kept in a separate private development repository. The `gh-pages` branch of this repo contains only the compiled website build/output.

## What it does

- **Buy (House / Land):** Explore locality-level fair price bands on an interactive OpenStreetMap, with filters (BHK, status, plot type, budget), nearby amenities (metro, schools, hospitals, parks, IT hubs), and a locality detail view.
- **Sell estimator:** Drop a pin and enter property details to get a quick-sale / fair / stretch price range, with market estimate shown alongside Kaveri guidance context.
- **Compare:** Compare localities side by side on key price and livability signals.
- **Safety checklist:** A built-in property safety checklist for buyers.
- **Sign-in:** Lightweight name/email/phone sign-in backed by Firebase (lead capture) before entering the map.
- **Mobile-friendly:** Responsive layout with touch-sized controls, a sticky map on Buy, a scrollable sell form on phones, and safe-area support.

## Screenshots

### Desktop

| Sign-in | Buy — map & localities |
|---|---|
| ![Desktop sign-in](screenshots/desktop-login.png) | ![Desktop buy view](screenshots/desktop-buy.png) |

| Sell estimator | Compare localities |
|---|---|
| ![Desktop sell estimator](screenshots/desktop-sell.png) | ![Desktop compare modal](screenshots/desktop-compare.png) |

### Mobile

| Buy (mobile) | Safety checklist (mobile) |
|---|---|
| ![Mobile buy view](screenshots/mobile-buy.png) | ![Mobile checklist](screenshots/mobile-checklist.png) |

## Built with

- React 19 + TypeScript + Vite
- Tailwind CSS
- Leaflet / OpenStreetMap
- Recharts
- Firebase (Auth/Firestore for sign-in capture)
- Vercel (production deployment)

## Scope

- **Version 1 (active):** House — Buy & Sell, Bengaluru
- **Version 2 (preview):** Land — Buy & Sell, Bengaluru *(indicative sample data)*
- **Roadmap:** Mumbai, Delhi, Chennai, Hyderabad, Kolkata

## Notes

- Every price shown is an **indicative estimate, not a formal valuation**.
- The map displays **no exact street addresses**.
- Source code is private by design; this public repo intentionally contains only this README, screenshots, and the published build output.
