# AGENTS.md

Static hosting of a single self-contained HTML prototype. No framework, no build step, no backend.

- `public/index.html` is the published page (publish dir set in `netlify.toml`). It is an exported prototype: multiple pages are embedded as strings in a `PAGES` object and swapped between two iframes via JavaScript.
- Treat the file as a generated artifact: to update, replace it wholesale with a new export rather than hand-editing.
- External dependency: Google Fonts (Inter, Mona Sans).
