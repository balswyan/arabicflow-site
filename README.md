# ArabicFlow — landing site

Static landing page for ArabicFlow (clean Arabic text out of any PDF, priced per page).

Single file: [`index.html`](index.html). No build step, no dependencies.

## Local preview
```bash
python -m http.server 8131
# open http://localhost:8131
```

## Deploy (GitHub Pages)
Push this folder's contents to a repo and enable Pages — see `../DEPLOY.md`.

Before going live: set a real product name and point the waitlist form's `action`
at a form backend (Formspree / Tally / Google Form).

Powered by the open-source [`arabic-rt`](https://github.com/balswyan/arabic-rt) engine.
