# Nabeel Ahmad Khan — SEO Expert (Astro site)

Personal brand site with a blog. Built with [Astro](https://astro.build), static output, deployed on Vercel.
Live: https://nabeel-seo-expert-khannabeelahmad1-7467.vercel.app

## How to publish a blog post (3 ways)

### Way 1 — Tell Kai (easiest)
Just tell Kai the topic (or send the text/photo). Kai writes the post, adds it to
`src/content/blog/`, pushes to GitHub, and Vercel deploys it automatically.

### Way 2 — Edit on GitHub
1. Open the repo `khannabeelahmad1-commits/nabeel-seo-expert` on GitHub.
2. Go to `src/content/blog/` → **Add file → Create new file**.
3. Name it like `my-post-title.md` and paste this format:

```markdown
---
title: "Your Post Title"
description: "One or two sentences shown in Google and on the blog list."
date: 2026-12-11
image: /images/my-photo.jpg
tags: ["Local SEO", "Haripur"]
---

Write the post here. Use ## for headings, - for bullet lists,
**bold** for emphasis, and [link text](https://example.com) for links.
```

4. Click **Commit changes**. Vercel rebuilds and the post goes live in a minute or two.

### Way 3 — Decap admin panel (/admin)
The site has a Decap CMS admin at `/admin` with forms for blog posts and site
settings — no code needed. **One setup step is still needed before login works**
(see "Decap admin login" below).

## How to change homepage text

All editable homepage text (hero heading/subtext, services, about, FAQs,
phone, email, rating) lives in one file: **`src/data/site.json`**.
Edit it on GitHub (pencil icon), commit, and the site updates automatically.
Or just tell Kai what to change.

## How to change/add images

- Put image files in **`public/images/`** (on GitHub: open that folder →
  Add file → Upload files).
- Reference them as `/images/your-image.jpg` in a blog post's `image:` field
  or inside the post text: `![alt text](/images/your-image.jpg)`.

## Decap admin login (one-time setup)

Decap CMS on a static site cannot log in to GitHub by itself; it needs a small
OAuth proxy. To enable `/admin` login:

1. On GitHub: **Settings → Developer settings → OAuth Apps → New OAuth App**.
   - Homepage URL: `https://nabeel-seo-expert-khannabeelahmad1-7467.vercel.app`
   - Authorization callback URL: the callback URL of your OAuth proxy
     (for example `https://your-proxy.vercel.app/api/callback`).
2. Deploy a Decap OAuth proxy (free, e.g. the `decap-cms-oauth` /
   `netlify-cms-github-oauth-provider` style serverless function) on Vercel,
   with the OAuth App's Client ID and Client Secret as environment variables.
3. In `public/admin/config.yml`, uncomment `base_url` and `auth_endpoint`
   and point them at the proxy.
4. Commit. `/admin` login with GitHub will then work.

Until that is done, use Way 1 (tell Kai) or Way 2 (edit on GitHub) — both work today.

## Develop / build locally

```bash
npm install
npm run dev     # local preview
npm run build   # outputs dist/
```

## Deploy notes

- Vercel project: `nabeel-seo-expert`. Framework preset: Astro (build
  `npm run build`, output `dist/`).
- Best setup: connect the Vercel project to the GitHub repo so every commit
  auto-deploys. Until then, Kai deploys manually.
- Canonical domain is set in `astro.config.mjs` (`site:`). If a custom domain
  is added later, update that one line and `public/robots.txt`.
