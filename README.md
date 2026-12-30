# omarai-voice

One page, published by GitHub Pages: `index.html`, titled "OMARAI — عقل معرفي عربي حي".

- No build step. `index.html` is the whole thing: HTML, CSS and JavaScript in a single file.
- `.github/workflows/deploy-pages.yml` publishes the repository root to GitHub Pages on every push to `main`.
- That workflow uploads `path: '.'`, so anything added to the repository root is published with the page. Keep that in mind before dropping files here.
