# Blush Rush — Beauty Salon Website

A single-page website for **Blush Rush**, a beauty salon based in Karachi, Pakistan. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no dependencies, no build tools.

---

## Live Demo

> Coming soon — deploy via GitHub Pages and paste the link here.

---

## Features

- Animated floating petal canvas (pure Canvas API)
- Scroll-triggered reveal animations on every section
- Fully responsive layout with a hamburger menu for mobile
- Booking / appointment request form
- Real-time client review system (stored in localStorage)
- Embedded Google Map showing Karachi location
- SVG accessories illustrations — no stock photos
- Zero fake reviews, zero inflated numbers

---

## Sections

| Section | Description |
|---|---|
| Hero | Headline, tagline, and call-to-action buttons |
| About | Salon story and four core pillars |
| Services | Six service cards (facials, hair, colour, nails, threading, bridal) |
| Why Us | Dark-themed section explaining the Blush Rush difference |
| Book Appointment | Contact info + booking form |
| Find Us | Embedded Google Map of Karachi |
| Reviews | Clients can post real reviews; stored and displayed live |

---

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox, keyframe animations)
- Vanilla JavaScript (Canvas API, IntersectionObserver, localStorage)
- Google Fonts — Playfair Display + Inter

---

## Getting Started

No installation or build step needed. Just open the file in a browser.

```bash
git clone https://github.com/yourname/blush-rush-website.git
cd blush-rush-website
```

Then open `blush-rush.html` in any browser.

---

## Deploying to GitHub Pages

1. Push the repo to GitHub
2. Go to **Settings → Pages**
3. Set source to the `main` branch
4. Save — your site will be live at `https://yourname.github.io/blush-rush-website`

---

## Project Structure

```
blush-rush-website/
└── blush-rush.html      # entire site — HTML, CSS, and JS in one file
└── README.md
```

---

## Customisation

Everything you'll want to change is clearly labelled in the HTML:

- **Salon name / logo** — search for `.logo` in the CSS and the nav HTML
- **Phone number** — search for `+92 300 000 0000`
- **Email** — search for `hello@blushrush.pk`
- **Address / map** — replace the Google Maps `src` URL in the `#map-section`
- **Opening hours** — find the `🕐` info item in the contact section
- **Services** — edit the `.service-card` blocks in `#services`
- **Color palette** — all colors are CSS variables at the top of the `<style>` block

```css
:root {
  --rose:     #C1607A;
  --blush:    #F2C4CE;
  --ivory:    #FDF8F5;
  --charcoal: #2C2C2C;
  --gold:     #D4A96A;
}
```

---

## License

This project is open source and free to use for personal and commercial projects.

---

*Built for Blush Rush Beauty Salon · Karachi, Pakistan*
