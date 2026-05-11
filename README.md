# Santa Fe Cigar Shop — Website

A complete, professional-grade multi-page website for Santa Fe Cigar Shop. Designed in a **mid-century rugged** aesthetic — warm parchment palette, oxblood and brass accents, serif typography (Playfair Display + Lora).

## File Structure

```
cigar-site/
├── styles.css                 ← Shared design system (CSS variables, nav, footer, components)
├── index.html                 ← Main landing page
├── cigars.html                ← Full humidor / cigars overview
├── accessories.html           ← Cutters, lighters, humidors, pipes
├── lounge.html                ← Clubhouse membership / lounge
├── visit.html                 ← Hours, address, contact, FAQ
└── brands/
    ├── padron.html
    ├── arturo-fuente.html
    ├── oliva.html
    ├── rocky-patel.html
    ├── my-father.html
    ├── drew-estate.html
    ├── davidoff.html
    ├── ashton.html
    └── montecristo.html
```

**Total: 15 files. ~7,700 lines of code.** Self-contained — no external dependencies except Google Fonts.

## Brands Covered (all US-legal — no Cuban cigars)

| Brand | Origin | Founded |
|---|---|---|
| Padrón | Nicaragua | 1964 |
| Arturo Fuente | Dominican Republic | 1912 |
| Oliva | Nicaragua | 1886 |
| Rocky Patel | Honduras / Nicaragua | 1996 |
| My Father | Nicaragua | 2008 |
| Drew Estate | Nicaragua | 1996 |
| Davidoff | Dominican / Geneva | 1911 |
| Ashton | Dominican Republic | 1985 |
| Montecristo (US) | Dominican Republic | US trademark by Altadis USA |

Each brand has a dedicated page with: hero emblem, heritage story (4 paragraphs), historical timeline, 4 cigar lines with specs & descriptions, accolades quote, cross-links to other brands.

## Design System

- **Typography**: Playfair Display (display serif) + Lora (body serif)
- **Palette**: Warm parchment cream backgrounds, oxblood (#5a1e1a) and burgundy (#6b2722) for emphasis, brass (#a87f3a) accents
- **Mid-century rugged**: warm library, gentleman's club, leather-and-cedar — not modern luxury, not cold minimalism

## Features Included

- Age gate (21+, cookie-based)
- Responsive mobile menu
- Full navigation with active states
- Animated brand marquee
- Reviews/ratings section with platform breakdown
- Newsletter signup
- Hours table with current-day highlighting
- Google Maps integration on Visit page
- FAQ section
- Two-tier membership presentation
- Custom SVG brand emblems and cigar illustrations
- Smooth scroll and scroll-triggered nav transitions

## To Deploy

Upload all files to any web host (Netlify, Vercel, GitHub Pages, or traditional shared hosting). No build step required. Works as-is.

## To Swap In Real Photos

The site uses **custom SVG illustrations** rather than external photos, making it fully self-contained. To add real photography:

1. Brand emblem zones (each brand's `.brand-emblem` div on `index.html` and `cigars.html`) — currently SVG, can be replaced with `<img>` tags
2. Hero sections — can have CSS `background-image` added behind the existing gradient
3. Cigar line cards (`.line-visual`) — currently SVG, swap with product photos

Search HTML for `<svg viewBox="0 0 200 140"` to find the main brand emblems on the index/cigars pages.

## Real Business Details Included

- Address: 112 W San Francisco St, Suite 126, Santa Fe, NM 87501
- Phone: (505) 988-5663
- Hours: Mon-Thu 10-6, Fri-Sat 10-7, Sun 10:30-6
- Est. 2008
- Real review excerpts from TripAdvisor & Google
