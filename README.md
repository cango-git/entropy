# エントロピーと意志 · Entropy & Will

> 成長とは、自然に抗う意志である。
> *Growth is the will that resists nature.*

An interactive meditation on the second law of thermodynamics, expressed as a particle field. Move, drag, or hold to restore order against entropy's drift.

![thumbnail](https://img.shields.io/badge/single--file-HTML-04060F?style=flat-square) ![no-deps](https://img.shields.io/badge/dependencies-none-7AEADC?style=flat-square)

---

## ▶ Try it

Open `index.html` directly in any modern browser, **or** deploy to GitHub Pages (see below).

- Desktop: move the cursor, click & hold to charge the will-field.
- Mobile: tap, drag, long-press.
- Toggle ambient sound from the top-center button.

---

## 🚀 Deploy on GitHub Pages

This repo is a single static file (`index.html`) with everything — fonts, styles, scripts, SVG — inlined. No build step.

1. **Create a new public repo** on GitHub and push these files:
   ```bash
   git init
   git add index.html README.md
   git commit -m "initial"
   git branch -M main
   git remote add origin https://github.com/<your-name>/<your-repo>.git
   git push -u origin main
   ```

2. **Enable Pages**
   - Repo → **Settings** → **Pages**
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` · **Folder**: `/ (root)` → **Save**

3. Your site will be live in ~1 min at:
   `https://<your-name>.github.io/<your-repo>/`

### Custom domain (optional)
Add a `CNAME` file at the repo root containing your domain, then configure DNS as per GitHub's [docs](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site).

---

## 📦 Structure

```
.
├─ index.html   ← the entire experience (self-contained, ~10 MB inc. fonts)
└─ README.md
```

No build, no package.json, no service worker needed.

---

## ✨ Concept

| Phase | Moment |
|-------|--------|
| **I · Drift** | The cosmos drifts. Particles loosen from their lattice. |
| **II · Intervene** | Your will pulls them back — warmth, order, coherence. |
| **III · Revelation** | Sustain order long enough; the truth surfaces. |

Built with vanilla JS + Canvas 2D. No frameworks.

---

## License

MIT. Make it yours.
