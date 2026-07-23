# Nusrat Jahan Sadia — Portfolio

A single-page personal portfolio website for **Nusrat Jahan Sadia**, a Computer Science & Engineering student at Green University of Bangladesh with a focus on Artificial Intelligence.

Built as one self-contained `Index.html` file — no build step, no dependencies, no framework.

## ✨ Features

- **Single file** — everything (HTML, CSS, animations) lives in `Index.html`
- **Dark neon theme** — purple/pink/mint accent palette on a deep violet grid background
- **Responsive layout** — CSS Grid + Flexbox, `clamp()` fluid typography
- **Smooth scroll** navigation between sections
- **Entrance animations** — `fadeUp` keyframes on the hero
- **Google Fonts** — Oswald (display) + JetBrains Mono (body)

## 🗂 Sections

| # | Section | Content |
|---|---------|---------|
| 01 | About | Intro, AI focus, stat cards |
| 02 | Objective | Career mission statement |
| 03 | Skills | Canva, MS Word, Excel, PowerPoint (with skill bars) |
| 04 | Education | B.Sc. CSE — Green University of Bangladesh |
| 05 | Interests | AI, Cyber Security, Robotics, Gardening, Music |
| 06 | Contact | Email, LinkedIn, GitHub, Location |

## 🚀 Usage

Clone or download, then open in a browser:

```bash
open Index.html      # macOS
# or double-click the file
```

Or serve locally:

```bash
python3 -m http.server 8000
# visit http://localhost:8000/Index.html
```

## 🛠 Tech Stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, keyframe animations)
- Google Fonts (Oswald, JetBrains Mono)

No JavaScript. No libraries. No build tools.

## 🎨 Customization

Edit CSS variables in the `:root` block at the top of `Index.html`:

```css
:root {
  --c0: #0a0614;      /* background */
  --accent: #b388ff;  /* primary accent */
  --accent2: #ff6bd6; /* secondary accent */
  --accent3: #78ffd6; /* tertiary accent */
  --text: #f2ecfa;
  --muted: #b3a3cc;
}
```

---

© 2026 Nusrat Jahan Sadia · All rights reserved
