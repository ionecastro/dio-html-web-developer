# Copilot instructions for this repo

This is a small static HTML site (no build system, frameworks, or server-side code). The guidance below focuses on patterns and concrete examples discovered in the repository so an AI coding agent can be immediately productive.

**Big Picture**
- **Repo type:** Static site with three HTML pages: `index.html`, `listas.html`, `textos.html`.
- **No build step:** There are no package manifests, task runners, or test frameworks present.

**Key files & examples**
- `index.html`: Uses inline styles and form inputs; contains an external image URL (hotlink). Example elements: `<strong style="color: blue;">`, `<input type="number">`, `<img src="https://...">`.
- `listas.html`: Demonstrates nested ordered (`<ol>`) and unordered (`<ul>`) lists.
- `textos.html`: Uses semantic headings, `<p>`, `<strong>`, `<blockquote>`, `<sup>`, and `<mark>`.

**Project-specific patterns**
- Inline styling appears in `index.html` while a class `titulo-principal` is present but there is no accompanying CSS file—expect styling to be inline or missing stylesheets.
- The root HTML files set `pt="br"` on the `<html>` tag (non-standard): prefer reading/writing `lang="pt-BR"` if making language changes.
- External resources are hotlinked (images). Changes that modify or replace assets should consider bundling them into an `assets/` or `images/` folder.

**Developer workflows (what works here)**
- Preview locally with any static file server. Examples:
  - VS Code: use Live Server extension to serve at `http://127.0.0.1:5500`.
  - Python (cross-platform): run `python -m http.server 8000` from the repo root and open `http://localhost:8000`.
- No tests to run; no build commands to invoke.

**When editing files — practical rules for the agent**
- Preserve DOCTYPE and existing structure of simple HTML files; keep the Portuguese content intact unless explicitly asked to translate.
- If adding styles, prefer creating a `styles/` or `css/` folder and linking a stylesheet from the HTML head. If only small tweaks are needed, inline styles are acceptable to match current project practice.
- If adding new pages, follow existing filename patterns (lowercase, no spaces) and keep encoding `utf-8` meta tag.

**Integration & external dependencies**
- No external build/dependency management detected.
- Images and other assets may be remote — check network availability when previewing.

**Examples of safe modifications the agent can perform automatically**
- Replace `pt="br"` with `lang="pt-BR"` across files (search-and-replace).
- Consolidate inline styles into a new `css/styles.css` and add `<link rel="stylesheet" href="css/styles.css">` to heads.
- Add a small README with preview instructions if requested.

**What not to assume**
- Do not assume a particular JavaScript framework or package manager exists.
- Do not add CI, tests, or linting unless the user asks.

If anything in these instructions is unclear or you'd like the agent to follow stricter conventions (add CSS folder, import images, or scaffold a README), tell me which options to apply and I will update this file.
