# 🧶 Midnight Stitches

> *Where magic is made, one stitch at a time.*

A whimsical, fantasy-themed yarn shop website for the IT girls of fairies and mermaids. Built with vanilla HTML, CSS, and JavaScript.

---

## 📁 Project Structure

```
midnight-stitches/
├── index.html          # Main homepage
├── calculator.html     # Yarn calculator page
├── style.css           # Global stylesheet (shared across all pages)
└── sm_logo.png         # Shop logo (used in the header)
```

---

## 📄 Pages

### `index.html` — Homepage
The main landing page for the Midnight Stitches shop. Includes:
- **Header** with site name, logo, and navigation bar
- **Hero section** with the shop's tagline
- **Products section** — a 3-column grid showcasing yarns and supplies (with "Bestseller" and "New" badges)
- **Yarn Calculator banner** — a call-to-action linking to the calculator tool
- **Footer** with shop hours, address, and contact info

### `calculator.html` — Yarn Calculator
An interactive tool that helps customers estimate how much yarn they need for a project. Linked from the homepage nav and the calculator banner.

---

## 🎨 Styling

All styles live in `style.css` and use CSS custom properties (variables) for consistent theming across pages.

Key design choices:
- **Color palette** driven by `--secondary-color` and accent variables for a cohesive dark/mystical aesthetic
- **Shared header and footer** styles for a unified look across pages
- **Product grid** uses CSS Grid for a responsive 3-column layout
- **Badges** (`.product-badge`, `.new-badge`) for highlighting featured items

---

## ✨ Features

- 🛒 **Product grid** with "Add to Cart" buttons (6 items: 4 yarns + 2 supply sets)
- 🧮 **Yarn Calculator** for estimating yardage by project type, size, and weight
- 📍 **Footer** with store location, hours, email, and phone
- 🔗 **Multi-page navigation** linking homepage ↔ calculator

---

## 🚀 Getting Started

No build tools or dependencies required. This is a static site — just open it in a browser.

```bash
# Clone or download the project, then open the homepage:
open index.html
```

Or serve it locally with any static file server:

```bash
# Using Python
python3 -m http.server 8080

# Using Node (npx)
npx serve .
```

Then visit `http://localhost:8080` in your browser.

---

## 🔧 Customization

| What you want to change | Where to look |
|---|---|
| Colors / fonts / theme | `style.css` — CSS variables at the top |
| Product listings | `index.html` — `.product-grid` section |
| Shop info (hours, address) | `index.html` — `<footer>` |
| Calculator logic | `calculator.html` |
| Logo image | Replace `sm_logo.png` |

---

## 📬 Contact

**Midnight Stitches**  
13 Moonveil Lane, Studio 4  
hello@midnightstitches.com  
(407) 555-0192  
Open Tue–Sun, 10am–7pm

---

*© 2025 Midnight Stitches. Spun with love & a little magic. ✦*