<div align="center">

<a href="https://basvandriel.nl"><img src=".github/banner.png" alt="Bas van Driel: I fix what gets stuck between teams, so what you build gets used." width="100%" /></a>

# basvandriel.nl

**Your teams aren’t the problem. The gap between them is.**

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fbasvandriel.nl&style=flat-square&label=basvandriel.nl&up_message=online&color=a0451d)](https://basvandriel.nl)
[![IT Delivery Check](https://img.shields.io/badge/IT%20Delivery%20Check-5%20min-1e1c19?style=flat-square)](https://basvandriel.nl/it-delivery-check)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bas%20van%20Driel-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/basvandriel/)

</div>

---

## About

I help organizations connect business ambitions with technology execution, so IT
delivers the improvements that actually matter. 15+ years in software,
independent since 2019, working with teams at organizations such as ABN AMRO,
NS and the Dutch Ministry of Health, Welfare and Sport.

- 🌐 **Website:** [basvandriel.nl](https://basvandriel.nl) (English) · [basvandriel.nl/nl](https://basvandriel.nl/nl) (Nederlands)
- ⏱️ **Free IT Delivery Check:** [5 minutes, result straight away](https://basvandriel.nl/it-delivery-check)
- ☕ **Talk to me:** [book a 30-minute intro](https://calendly.com/contact-basvandriel/30min) or email [contact@basvandriel.nl](mailto:contact@basvandriel.nl)

## What this repository is

This repository **hosts** basvandriel.nl. The source code lives in a private
repository; every release is built there, tested, and pushed here as static
files.

| Branch / tag | What it holds |
|---|---|
| `main` | This README |
| `gh-pages` | The live site: prerendered HTML in English and Dutch, published by GitHub Pages. Generated on every release, so don’t edit it by hand |
| `portfolio-archive-2026` (tag) | The previous portfolio site (React + Vite), as it was when the new site went live |
| `gh-pages-backup-2024` | An older static build, kept for reference |

## Under the hood

- **React 19 + TypeScript**, built with **Vite** and styled with **Tailwind CSS 4**
- **Prerendered** pages per language, with hreflang, Open Graph and a sitemap, so it works without JavaScript and loads fast
- **Supabase** (Postgres + edge functions) behind the IT Delivery Check: scoring happens on the server, results are emailed through **Resend**
- Tested with **Vitest** and **Playwright** (desktop and mobile, both languages) before every deploy

## Looking for the old portfolio?

```sh
git clone https://github.com/basvandriel/portfolio-website.git
cd portfolio-website
git checkout portfolio-archive-2026
```

<div align="center">
<sub>© Bas van Driel · Pixelsquare B.V.</sub>
</div>
