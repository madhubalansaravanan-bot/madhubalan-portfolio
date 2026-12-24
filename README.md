# Madhubalan S — Portfolio website

A responsive, multi-page static portfolio built with semantic HTML5, CSS, and vanilla JavaScript.

## Pages
- `index.html` — Home
- `about.html` — About
- `projects.html` — Selected projects
- `skills.html` — Skills and interests
- `contact.html` — Accessible contact form
- `accessibility.html` — Accessibility statement

## Run locally
Open `index.html` in a browser, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before publishing
1. Replace `https://example.com` in canonical tags, Open Graph metadata, `robots.txt`, and `sitemap.xml` with your real domain.
2. In `script.js`, replace `YOUR_EMAIL_ADDRESS@example.com` with the email address you want visitors to use.
3. Add your real profile links and project repositories only after confirming the URLs.
4. Review project descriptions and add your own photographs/screenshots with meaningful alt text.
5. Test every page with keyboard-only navigation and an accessibility checker.

## Accessibility notes
The site includes a skip link, semantic landmarks, page-specific titles and descriptions, labelled native form controls, visible focus indicators, responsive navigation with an expanded state, and reduced-motion support. The contact form uses native validation and launches the visitor's email application; it does not transmit or store data itself.

A Lighthouse score of 100 cannot be guaranteed by source code alone. Scores depend on deployment, assets, network conditions, browser, and audit version. Run Lighthouse after replacing placeholders and publishing.
