# 🌊 Deep-Sea Portfolio — Rijuta Kundu

A single-file developer portfolio built around a **deep-ocean descent** theme. As you scroll, you dive deeper — from the sunlit surface all the way to the abyss — with each zone revealing a different section of the site.

---

## 🎨 Theme

The site simulates an ocean descent across five depth zones:

| Zone | Depth | Section |
|---|---|---|
| **Sunlight Zone** | 0 – 200 m | Hero / Introduction |
| **Twilight Zone** | 200 – 1,000 m | About Me + Skills Tracker |
| **Midnight Zone** | 1,000 – 3,000 m | Projects |
| **Zone 3B** | 3,000 – 4,000 m | S&AI Open-Source Contributions |
| **Abyssal Zone** | 4,000 m+ | Contact |

A live **depth HUD** in the corner tracks your current depth as you scroll, and depth-appropriate sea creatures (sunfish, moon jellies, anglerfish, dumbo octopus, tube worms) animate on a `<canvas>` layer behind the content.

---

## 🛠️ Tech Stack

- **Pure HTML, CSS, JavaScript** — no frameworks, no build step, single file (`index.html`)
- **Canvas API** — procedural sea-creature animations and bioluminescent particle effects
- **CSS custom properties + keyframe animations** — god rays, caustic light shimmer, sonar pulse
- **localStorage** — skills tracker persists across sessions
- **Google Fonts CDN** — Space Grotesk (display) + JetBrains Mono (code)

---

## 📂 What's Inside

### About Me
Concise bio: B.Tech AI & ML student at Newton School of Technology (Ajeenkya DY Patil University, Class of 2030), targeting Software Engineer / Web Developer internships.

### Skills Tracker
Interactive flat-grid tracker with per-skill progress sliders, priority badges (high / medium / low), and status tags (To Learn / Learning / Learned). Data is saved to `localStorage` and new concepts can be added via a modal.

### Projects
Two solo-built, fully deployed web apps:
- **GroqType ⚡** — A Groq-powered browser chat playground (HTML/CSS/JS, SSE streaming)
- **🌿 Perplexity Explorer** — An educational visualiser for LLM token probability and perplexity (Canvas, Web Audio, SVG)

### S&AI Open-Source Contributions
Ten pull requests submitted to the [S-AI-Projects / 30-Days-Of-Python](https://github.com/rijutak200/30-Days-Of-Python) repository — each card shows the Task ID, code changes, technical rationale, and a direct PR link.

### Contact
Email · GitHub (`@rijutak200`) · LinkedIn — with an animated sonar-ping effect that surfaces the links.

---

## 🚀 Running Locally

```bash
# No install needed — just open the file
open index.html
```

Or drop `index.html` on any static host (Vercel, Netlify, GitHub Pages).
