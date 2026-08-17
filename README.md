# me

Personal portfolio / resume site — static HTML, no build step, no framework.

**Live:** https://me-delta-ebon.vercel.app

## Pages

| File | Purpose |
|---|---|
| `index.html` | Landing page |
| `projects.html` | Filterable project timeline |
| `resume.html` | Résumé |

## Stack

Plain HTML/CSS/JS (no framework, no dependencies). Custom dark-theme design
system defined via CSS custom properties directly in each page's `<style>`
block.

## Running locally

No build step — open any of the HTML files directly in a browser, or serve
the folder with any static file server:

```bash
npx serve .
```

## Deployment

Deployed on Vercel from this repo's default branch.
