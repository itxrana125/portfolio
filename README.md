# Personal Portfolio — Rana Muhammad Ashja

Single-page static portfolio for **Rana Muhammad Ashja**, AI Automation Engineer and founder of
[TapSolve AI](https://tapsolve-ai.vercel.app).

## Sections

- Hero with "Open to work" badge, CV download, contact and TapSolve AI buttons
- About with highlight stats
- Experience timeline (newest first)
- Projects: featured TapSolve AI case study with screenshots, plus four project case studies
- Skills grouped by category
- Education
- Work with TapSolve AI (freelance and client work) with LinkedIn, GitHub and email links
- Contact section and footer

## Tech Stack

- **HTML5** — everything lives in `index.html`
- **Tailwind CSS** — compiled to `assets/site.css` (no CDN, no build step needed to host)
- **Vanilla JavaScript** — mobile menu, reveal-on-scroll, sticky navbar state
- **Self-hosted fonts** — Sora (headings) and Inter (body) in `assets/fonts/`

## How to Run

Open `index.html` in any modern browser, or serve the folder locally:

```bash
# Python
python -m http.server 8000
# then open http://localhost:8000
```

## Project Structure

```
portfolio/
├── index.html                     # The whole website
├── Rana_Muhammad_Ashja_CV.pdf     # CV, linked from the "Download CV" button
├── netlify.toml                   # Netlify publish config and headers
├── assets/
│   ├── site.css                   # Compiled Tailwind CSS
│   ├── og.png                     # Social share image (1200x630)
│   ├── favicon.svg, favicon-32.png, apple-touch-icon.png
│   ├── fonts/                     # Self-hosted Sora and Inter woff2 files
│   └── tapsolve/                  # TapSolve AI project screenshots
└── README.md
```

## Deployment (Netlify)

The site is plain static files published from the repository root (`publish = "."`).
There is no build command. Pushing to the GitHub repository
[itxrana125/portfolio](https://github.com/itxrana125/portfolio) deploys automatically if the
Netlify site is linked to that repository; otherwise deploy manually with the Netlify CLI
after logging in:

```bash
npx netlify-cli login
npx netlify-cli deploy --prod --dir .
```

## Contact

- Email: itxrana125@gmail.com
- WhatsApp: [wa.me/923299275232](https://wa.me/923299275232)
- LinkedIn: [rana-muhummad-ashja](https://www.linkedin.com/in/rana-muhummad-ashja-b44717383)
- GitHub: [itxrana125](https://github.com/itxrana125)
- TapSolve AI: [tapsolve-ai.vercel.app](https://tapsolve-ai.vercel.app)
