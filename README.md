# Sehat Family Clinic
### Front-End Web Development Internship — Variant C

A responsive, lightweight one-page clinic website for Sehat Family Clinic, Gujranwala, designed for mobile users and older visitors.

## Features

- Responsive, mobile-first design.
- Hero section with WhatsApp appointment booking.
- 9 medical services with fees.
- Interactive service filter: General, Dental, Skin.
- Clinic information, timings and location.
- Doctor information section.
- Direct WhatsApp booking links.

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript

## Accessibility & Performance

- Minimum 18px body text.
- Minimum 48px touch targets.
- Semantic HTML and descriptive image alt text.
- Visible keyboard focus states.
- No essential information hidden behind hover.
- Lightweight JavaScript without unnecessary libraries.
- Optimized images and system fonts.

## Decision Note

I deliberately kept the website lightweight so patients can use it easily on slow 3G connections. I avoided heavy frameworks, icon libraries, autoplay videos, and image carousels to reduce loading overhead. All icons are hand-written inline SVGs, and system fonts are used instead of external font requests. The service filter is written in plain JavaScript with zero dependencies, so the page stays interactive even on slow connections.

Instead of a backend booking form, I used direct WhatsApp links so patients can contact the clinic in one tap. Service names, descriptions, fees, and timings remain visible at all times without requiring hover interactions — this is important for older visitors. The mobile-first layout uses 18px body text, 48px+ touch targets, and clear navigation to keep the site comfortable for them. I also focused on semantic HTML, descriptive image alt text, visible keyboard focus states, and sufficient colour contrast throughout.

The goal was to balance visual quality, accessibility, and loading performance on low-end phones.

## Project Structure

```
sehat-family-clinic/
├── index.html
├── style.css
├── script.js
├── README.md
├── screenshots/
│ ├── mobile-360.webp
│ └── desktop-1280.webp
└── images/
├── clinic.webp
└── doctorr.webp
```

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in your browser.

To test mobile responsiveness, use Chrome DevTools Device Toolbar and set the viewport width to 360px.