# Pizza Domino De Shalit · פיצה דומינו דה שליט

Premium one-page website for **Pizza Domino De Shalit** — a kosher New York-style pizzeria in Herzliya Pituach, steps from the beach near Kikar De Shalit.

> Not affiliated with Domino's Pizza international chain.

## ✨ Features

- **Hebrew-first, RTL layout** with full language toggle: 🇮🇱 עברית · 🇺🇸 English · 🇫🇷 Français · 🇷🇺 Русский
- Persists chosen language in `localStorage`
- Mobile-first responsive design with sticky bottom action bar (Call · Wolt · Navigate)
- Schema.org `Restaurant` JSON-LD with kosher flag, opening hours, and aggregate rating
- Smooth scroll-reveal animations, brick-oven glow, animated steam, spinning pizza
- Live "open now" highlight on the current weekday
- SEO-optimized meta tags + Hebrew/English keywords

## 🍕 Business Details

| | |
|---|---|
| **Address** | חבצלת השרון 35, הרצליה פיתוח |
| **Phone** | [09-958-8337](tel:+97299588337) |
| **Wolt** | [Order online](https://wolt.com/en/isr/tel-aviv/restaurant/pizza-domino-herzliya) |
| **Instagram** | [@pizzeriadeshalit](https://www.instagram.com/pizzeriadeshalit/) |
| **Kosher** | L'mehadrin (Chief Rabbinate of Herzliya) |

## 🚀 Local Preview

It's a single static file — just open it:

```bash
open index.html
```

Or serve it on a local port:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🌐 Deploy

This site works on any static host. Easiest options:

- **GitHub Pages** — Settings → Pages → Deploy from branch → `main` / `/ (root)`
- **Netlify** — Drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel** — `vercel` in the project folder
- **Cloudflare Pages** — Connect this repo

## 🛠 Tech

Plain HTML + CSS + vanilla JS. No build step. No dependencies beyond Google Fonts (Heebo, Rubik, Assistant) and an embedded OpenStreetMap tile.

## 📝 License

© Pizza Domino De Shalit. All rights reserved.
