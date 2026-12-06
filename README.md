# John J. Aryai — Web Developer Portfolio (`portfolio-site`)

Clean, accessible, single-file portfolio website built with **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript** — designed with a Swiss-grid "Google × Supreme" aesthetic, full light/dark theme support, and live interactive engineering labs.

## Highlights

- **Filterable Case Studies:** YoungLA, BLVD Frames, GoPure, and Enough Soap Co. — each opening an accessible `role="dialog"` modal with focus trapping, `Escape` dismissal, and focus restoration.
- **Live JS & WCAG Lab:**
  - **Defensive `fetch()` Simulator:** Demonstrates `200 OK`, `404 Not Found`, `503 Traffic Spike`, and `Network Failure` handling with explicit `if (!response.ok)` guards, `try/catch`, and `aria-live="polite"` fallback UI.
  - **WCAG 2.1 Level AA Before/After Toggle:** Interactive comparison contrasting common accessibility failures (low contrast, placeholder-only inputs, non-semantic `<div onclick>`) against compliant fixes (dark CSS scrim for >4.5:1 contrast, explicit `<label for>`, native `<button type="submit">`).
- **Accessible Contact Form & Copy Email:** Inline validation with `aria-invalid`, `aria-describedby`, and `aria-live` status updates (no `alert()` popups).
- **Responsive & Zero-Dependency Build:** Tested down to `375px` mobile viewports with zero horizontal overflow and ready for instant **GitHub Pages** deployment.

## Local Preview

Open `index.html` directly in a browser, or run any static server from the repo root:

```bash
npx serve .
# or
python -m http.server 8080
```

## Deploying to GitHub Pages

1. Push this repository (`main` branch) to GitHub.
2. Go to **Settings → Pages** in the GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## License

[MIT](./LICENSE) — Copyright (c) 2026 John J. Aryai
