# ION Orchard Food Directory (Doraemon Edition)

A single-page, Doraemon-themed food directory for ION Orchard — cuisine and price
filters, indicative Google ratings with live Maps links, reservation buttons, and
a "Random" picker. Built by Dean Chong.

This is a **static site** — just one `index.html` file, no build step required.

---

## 1. Push to GitHub

From this folder:

```bash
git init
git add .
git commit -m "Initial commit — ION Orchard food directory"
```

Create a new empty repo on GitHub (via the website: **New repository**, don't
initialize with a README), then:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## 2. Deploy on Vercel

**Option A — Vercel dashboard (easiest)**
1. Go to https://vercel.com/new
2. Click **Import Git Repository** and select the repo you just pushed.
3. Framework Preset: choose **Other** (it's a static site — no build command needed).
4. Leave Build Command blank and Output Directory as `.`
5. Click **Deploy**.

Vercel will pick up `vercel.json` automatically, which is already configured for
a static deployment (`outputDirectory: "."`, no build command).

**Option B — Vercel CLI**
```bash
npm i -g vercel
vercel login
vercel        # deploy a preview
vercel --prod # deploy to production
```

Either way, you'll get a live URL like `https://ion-orchard-food-directory.vercel.app`
within a minute or two. Every future push to `main` will auto-redeploy.

## 3. Custom domain (optional)

In the Vercel project → **Settings → Domains**, add your own domain and follow
the DNS instructions shown there.

---

## Project structure

```
.
├── index.html      # the entire app (HTML + CSS + JS, no dependencies)
├── vercel.json      # static-site config for Vercel
├── package.json     # metadata only — no build step required
└── .gitignore
```

## Updating store data

The store list lives in a `const stores = [...]` array near the bottom of
`index.html`. Edit names, cuisine, level, price (1–5), rating, and description
directly there, then commit and push — Vercel redeploys automatically.
