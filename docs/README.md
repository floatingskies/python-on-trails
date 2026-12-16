# Python on Trails documentation

This folder is the documentation site for Python on Trails. The site is built
with Python on Trails itself, so the guide runs on the framework it documents.

```bash
# from the repository root, after installing the CLI (or building it there)
cd docs
trails serve --base-url /            # preview on http://127.0.0.1:4000
trails build --base-url /python-on-trails    # static files in docs/dist
```

Edit the Markdown pages in `content/guide/` and the views in `app/views/`.
`.github/workflows/pages.yml` builds this folder and publishes `docs/dist` to
GitHub Pages.
