# Noir Brew — Premium Café Website
### A complete multi-page HTML5 & CSS3 website

---

## 📁 Project Structure

```
noir-brew/
├── index.html           ← Homepage (3D hero, menu preview, testimonials, CTA)
├── menu.html            ← Full menu with filter tabs & pricing table
├── about.html           ← Our story, timeline, values, team + audio players
├── promotions.html      ← Seasonal deals, vouchers, video promo
├── testimonials.html    ← Reviews with rating summary & star bars
├── contact.html         ← Contact form, locations, map placeholder
├── reservation.html     ← Table booking form with occasion chips
├── signup.html          ← Member registration (glassmorphism split layout)
├── signin.html          ← Login page (matching split layout)
├── careers.html         ← Job listings + application form
├── faq.html             ← Accordion FAQ with sidebar navigation
├── terms.html           ← Terms & Conditions
├── privacy.html         ← Privacy Policy (PDPA compliant)
├── css/
│   └── style.css        ← Main external stylesheet (all reusable styles)
├── audio/               ← Placeholder folder for team audio files
│   ├── damien.mp3
│   ├── jess.mp3
│   └── ahmad.mp3
└── video/               ← Placeholder folder for video
    └── noir-brew-promo.mp4
```

---

## 🎨 Design System

| Token | Value |
|---|---|
| Deep Roast (bg) | `#0d0600` |
| Espresso | `#1a0a00` |
| Gold (accent) | `#c9973a` |
| Cream (text) | `#f5e6c8` |
| Font Display | Playfair Display |
| Font Body | DM Sans |
| Font Italic | Cormorant Garamond |

---

## ✨ Key Features

- **3D floating coffee cup** — CSS `perspective`, `rotateY`, `translateZ`, `preserve-3d`
- **Animated steam lines** — keyframe `riseUp` animation
- **Orbiting coffee beans** — `orbitBean` keyframe animation
- **3D tilt cards** — `rotateX/Y` on hover with `perspective` parent
- **Gold ticker band** — infinite scroll marquee animation
- **Accordion FAQ** — pure JS toggle, no libraries
- **Occasion chips** — toggle-select UI for reservation form
- **Glassmorphism auth pages** — `backdrop-filter: blur`, split-screen layout
- **Rating bar chart** — CSS width-based visualisation
- **Sticky legal sidebar** — scrolling table of contents
- **Responsive navigation** — hamburger menu for mobile

---

## 🚀 How to Run

Simply open `index.html` in any modern browser. No build tools, no dependencies, no server required.

```bash
# Option 1: Open directly
open index.html

# Option 2: VS Code Live Server
# Install Live Server extension → right-click index.html → Open with Live Server

# Option 3: Python simple server
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## 📋 HTML/CSS Features Used

| Feature | Where |
|---|---|
| Semantic HTML5 (`<nav>`, `<section>`, `<footer>`, `<article>`) | All pages |
| External CSS | `css/style.css` |
| Internal CSS (`<style>` in `<head>`) | Every page |
| Inline CSS (via `style=""`) | Hero, section backgrounds |
| CSS Custom Properties | `style.css` `:root` block |
| CSS Grid | Menu, footer, team, story layouts |
| CSS Flexbox | Nav, cards, badges, buttons |
| CSS 3D Transforms | Hero cup, service cards |
| CSS Keyframe Animations | Float, steam, orbit, pulse, ticker |
| CSS `backdrop-filter` | Navbar, glass cards |
| `<table>` with `rowspan` + `colspan` | `menu.html` pricing table |
| `<audio>` element | `about.html` team section |
| `<video>` element | `promotions.html` |
| `<form>` with validation | Contact, reservation, signup, careers |
| Ordered lists `<ol>` | Terms & Privacy |
| Unordered lists `<ul>` | Nav, footer, FAQ, values |
| `<details>`/Accordion | `faq.html` |
| Google Fonts | All pages |
| Responsive media queries | All pages (900px, 600px) |

---

*Built for BBW4113 Web Design Project · Noir Brew © 2026*
