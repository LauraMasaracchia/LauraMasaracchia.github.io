# Your personal site

Built with [Astro](https://astro.build). Two distinct sections, one site:

- **`/` — CV / About** ("dossier" theme): your experience, skills, background.
- **`/blog` — Field notes** ("field" theme): travel, beach volleyball, side
  projects, AI ethics writing — filterable by category.

## Editing your CV

Edit `src/pages/index.astro` directly. It's plain HTML-ish markup — replace
the placeholder job titles, dates, and skill lists with your own.

## Writing a new blog post

Add a new markdown file to `src/content/blog/`, e.g.:

```
src/content/blog/my-new-post.md
```

with frontmatter like:

```md
---
title: "My new post"
date: 2026-09-01
category: travel   # one of: ai-ethics, travel, beach-volleyball, projects, notes
summary: "One-line summary shown on the blog index."
---

Your post content in markdown goes here.
```

Save it, commit, push — that's it. It'll appear on `/blog` automatically,
filed under the right category filter, with no code changes needed.

To add a new category, edit the `category` enum in `src/content.config.ts`
and add a matching label in `src/pages/blog/index.astro` and
`src/pages/blog/[...slug].astro`.

## Local development

```sh
npm install
npm run dev       # http://localhost:4321
npm run build     # outputs static site to ./dist
npm run preview   # preview the production build locally
```

## Publishing with GitHub Pages (free)

The file `.github/workflows/deploy.yml` makes GitHub build and publish the
site automatically on every push to `main`. Nothing needs to run on your own
computer.

1. Create a new repository on GitHub. Easiest: name it `<your-username>.github.io`.
   (Any other name works too if you use a custom domain, see step 5.)
2. Upload all files of this project (drag and drop in the web interface).
   Make sure the hidden `.github` folder is included.
3. In the repository: **Settings → Pages → Build and deployment → Source:
   GitHub Actions**.
4. Open the **Actions** tab and wait for "Deploy site to GitHub Pages" to turn
   green (about a minute). Your site is live at
   `https://<your-username>.github.io`.
5. **Custom domain (optional):** create a file `public/CNAME` containing only
   your domain (e.g. `yourname.com`), then in your domain provider add the DNS
   records listed in GitHub's "Custom domains" docs, and set the domain under
   Settings → Pages. Tick "Enforce HTTPS" once available.

Note: links in this site start with `/`, so it must be served from the root of
a domain (either `<username>.github.io` or a custom domain), not from
`<username>.github.io/some-repo`.

Every time you add or edit a file on GitHub, the site rebuilds and updates.

## Structure

```
src/
  content/blog/        markdown blog posts (edit these to add content)
  content.config.ts     blog post schema (title, date, category, summary)
  layouts/
    DossierLayout.astro  CV/about page shell
    FieldLayout.astro    blog page shell
  pages/
    index.astro           CV / about page
    blog/index.astro       blog listing + category filter
    blog/[...slug].astro   individual post template
  styles/global.css       design tokens for both themes
```
