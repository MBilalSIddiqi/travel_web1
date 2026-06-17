# travel_web1 — Solis Escapes

## Overview
A static, multi-page **luxury tropical travel / holiday booking website** for a fictional agency called **Solis Escapes** ("Your Tropical Paradise Awaits"). Bright, sunny, vacation-marketing tone — promoting premium island resorts and curated getaways. Front-end demo only (each page notes *"This is a demo website created for example purposes only."*).

## Tech Stack
- **Plain static HTML/CSS/JS** — no framework or build step.
- Shared `styles.css` (CSS variables) and `script.js`.
- **Font:** Poppins (Google Fonts) — friendly rounded sans-serif.
- Photographic hero from Unsplash; forms simulated client-side (no backend).

## Design System
- **Palette (`:root`):** sunset orange `#FF7E5F` (primary), peach `#FEB47B` (secondary), warm cream `#FFF2E6` background, teal `#2A9D8F` accent.
- Large rounded corners (15px "tropical" radius), full-bleed photo hero with dark overlay, soft warm shadows.
- Container width 1100px; responsive `auto-fit` card grids.

## Pages
| File | Title | Purpose |
|------|-------|---------|
| `index.html` | Home | Photographic hero ("Escape to the Island of your dreams"), "Popular Getaways" cards (Bora Bora Bliss, Bali Serenity, Maldives Magic), a perks list (24/7 concierge, exclusive beach access, sustainable travel) and a video placeholder. |
| `destinations.html` | Destinations | Destination grid with per-night pricing and category tags: Bora Bora $1,200/night (Luxury/Couples), Bali $450 (Nature/Wellness), Maldives $890 (Private/Family), Maui $650 (Adventure/Groups) — each with a "Check Dates" button. |
| `contact.html` | Contact | "Plan your dream escape" — HQ (Miami, FL), booking lines, office hours, and an inquiry form with a "Preferred Destination" dropdown (Bora Bora, Bali, Maldives, Maui, Something Else). |

Nav on every page: **Home · Destinations · Contact**, plus a persistent **Book Now** button. Footer carries Company / Destinations / Support link columns.

## JavaScript Behavior (`script.js`, ~67 lines)
- **Mobile hamburger menu** toggle.
- **Smooth scroll** for anchor links.
- **IntersectionObserver reveal effects** for scroll-in animations.
- **Form handling** — submit intercepted with a simulated confirmation (no real booking).

## Notes
- Destinations, prices, and contact info are placeholder content; there is no real availability check, cart, or payment.
- A bright, reusable template for a travel/resort marketing site.
