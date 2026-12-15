<h1 align="center">nuraddinov.uz — portfolio</h1>

<p align="center">
  My personal portfolio: who I am, what I have built and how to reach me.<br>
  <sub>web · Next.js 15 · TypeScript · Tailwind CSS · Framer Motion</sub>
</p>

<p align="center"><a href="https://nuraddinov-uz.vercel.app"><b>Live demo</b></a> · <a href="#part-2-for-engineers">For engineers</a></p>

---

# Part 1: the product

## One link instead of a long message

When a client or an employer asks "what have you built?", a list of GitHub repositories does not show
the live products, my role or the stack. This site does, in four languages: Uzbek, Russian, English
and Chinese.

## Projects with live links

<img src="docs/readme/home.jpg" alt="Portfolio home page" width="100%">

The home page shows how I work and the featured projects. The Projects page has filters by category,
and each card links to the live demo or the repository.

## About, experience and contact

A timeline of experience, a skills section and a contact page with a ready mail form.

---

# Part 2: for engineers

## How it fits together

The app lives in `portfolio/` (Next.js App Router, every page statically prerendered).

- **Pages** (`portfolio/app/`): `/`, `/about`, `/projects`, `/contact`; shared `Navbar` and `Footer` in `layout.tsx`.
- **i18n without a library:** all UI strings in `lib/translations.ts` (`uz`, `ru`, `en`, `zh`),
  served by `context/LanguageContext.tsx`; the choice is saved in `localStorage`.
- **Data:** projects in `lib/projects.ts`, experience in `lib/experience.ts`, screenshots in `public/projects/`.
- **Page transitions:** `components/TransitionLink.tsx` + `components/PageTransition.tsx`
  (skipped when the user prefers reduced motion).
- **SEO:** metadata and Person JSON-LD in `app/layout.tsx`; Open Graph image, icon, sitemap and robots
  are generated at build time.

## Run it locally

```bash
git clone https://github.com/nuraddinov477/nuraddinov.uz.git
cd nuraddinov.uz/portfolio
cp .env.example .env.local   # optional: GOOGLE_SITE_VERIFICATION
npm install
npm run dev                  # http://localhost:3000
```

## Deploy

Deployed on Vercel with `portfolio/` as the root directory.
