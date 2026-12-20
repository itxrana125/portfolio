# Personal Portfolio — Rana Muhammad Ashja

Single-page static portfolio for **Rana Muhammad Ashja**, AI Automation Engineer and founder of
[TapSolve AI](https://tapsolve-ai.vercel.app).

**Live site:** [https://rana-portfolio-gamma.vercel.app](https://rana-portfolio-gamma.vercel.app)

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
├── vercel.json                    # Vercel config: clean URLs, cache and security headers
├── .vercelignore                  # Files excluded from Vercel uploads
├── robots.txt                     # Crawler rules + sitemap URL
├── sitemap.xml                    # Sitemap with the live Vercel URL
├── netlify.toml                   # Netlify publish config and headers
├── assets/
│   ├── site.css                   # Compiled Tailwind CSS
│   ├── og.png                     # Social share image (1200x630)
│   ├── favicon.svg, favicon-32.png, apple-touch-icon.png
│   ├── fonts/                     # Self-hosted Sora and Inter woff2 files
│   └── tapsolve/                  # TapSolve AI project screenshots
└── README.md
```

## Deployment (Vercel)

The site is a static site published from the repository root (`outputDirectory: "."`, no build
command). It is deployed as the Vercel project `rana-portfolio` at
[https://rana-portfolio-gamma.vercel.app](https://rana-portfolio-gamma.vercel.app).

```bash
npx vercel@latest deploy --prod --yes
```

`vercel.json` sets clean URLs, long cache lifetimes for `/assets/*`, `no-cache` for HTML, and
security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`,
`Permissions-Policy`). `.vercelignore` keeps `.git`, local folders, `.mp4` files, `README.md`,
`netlify.toml` and environment files out of uploads.

The old Netlify deployment and `netlify.toml` are kept as-is.

## Contact

- Email: itxrana125@gmail.com
- WhatsApp: [wa.me/923299275232](https://wa.me/923299275232)
- LinkedIn: [rana-muhummad-ashja](https://www.linkedin.com/in/rana-muhummad-ashja-b44717383)
- GitHub: [itxrana125](https://github.com/itxrana125)
- TapSolve AI: [tapsolve-ai.vercel.app](https://tapsolve-ai.vercel.app)
