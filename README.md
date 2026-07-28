# Abdulaziz Nour Eddin — Portfolio

Astro static site. Dark default + theme toggle. Bilingual EN/AR (RTL handled).

## Run
```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/  (fully static)
```

## Deploy (free)
- **Vercel** or **Netlify**: connect the repo, framework auto-detected as Astro. Build `npm run build`, output `dist`.
- **GitHub Pages**: push `dist/` or use the Astro GitHub Pages action.
Point a custom domain at it (e.g. `abdalazeze.dev`).

## Edit
Everything lives in `src/pages/index.astro`:
- **English copy** — the visible text in the HTML.
- **Arabic copy** — the `S = {…}` dictionary inside the inline `<script>`. Keys match `data-i18n`.
- **Colors / fonts** — CSS variables in `:root` (dark) and `[data-theme="light"]`.
- **CV file** — replace `public/AbdulAziz-Nour-Eddin-CV.pdf`.
- **GitHub link** — top of the frontmatter, `const github`. Replace with your real handle (currently a placeholder).

## Notes
- Fonts load from Google Fonts. For offline/self-hosting, download and swap the `<link>`.
- Numbers count up once on load; respects `prefers-reduced-motion`.
