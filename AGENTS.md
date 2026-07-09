# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

This repository is primarily a **MkDocs documentation site** for the Japanese-language
"AIパーソナル秘書 (AI Personal Assistant)" product, plus a small standalone
`tools/doc_converter.py` MarkItDown CLI. The `web/` and `admin/` folders contain only a
few Next.js source fragments with **no `package.json`, config, or `lib/`**, so they cannot
be installed, built, or run from this repo — do not attempt `npm install`/`npm run build`
there.

### Environment

- Python is used (repo pins `3.11` in `runtime.txt`; the VM's Python 3.12 also works fine).
- Dependencies are installed into a virtualenv at `.venv/` by the startup update script.
  Use `.venv/bin/mkdocs`, `.venv/bin/python`, etc., or `source .venv/bin/activate` first.
- `requirements.txt` is the full dev/CI dependency set (MkDocs + Material + MarkItDown and
  other listed libs); `requirements-docs.txt` is the minimal docs-only subset.

### Services & commands

The only long-running service is the docs site:

- Build (matches CI in `.github/workflows/gh-pages.yml`): `.venv/bin/mkdocs build --strict --site-dir site`
- Dev server: `.venv/bin/mkdocs serve -a 0.0.0.0:8000` → http://127.0.0.1:8000
  - The root path `/` returns a 302 redirect to `/ai-assistant-app/` because of the
    `site_url` base path in `mkdocs.yml`; this is expected, not an error.
- Doc converter CLI: `.venv/bin/python tools/doc_converter.py <input> -o <output.md>`
  (supports `.pdf/.docx/.pptx/.xlsx/.html/.txt`).

### Notes / gotchas

- The `site/` directory is a **committed pre-built artifact**. Running `mkdocs build`
  regenerates it (with different asset hashes from the newer mkdocs-material). Do not commit
  those regenerated files unless intentionally updating the built site.
- There are no automated tests, linters, or Makefile configured in this repo. The closest
  thing to a "test" is `mkdocs build --strict` (fails on broken links/warnings) and running
  the doc converter.
