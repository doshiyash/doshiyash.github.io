# Yash Doshi — Personal Portfolio

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript. The design uses a white background, dark text, standard system typography, and minimal visual effects. No build step or package installation is required.

## Preview locally

Run a local server from this directory:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy to GitHub Pages

1. Review the content and links in `index.html`.
2. Copy the contents of this folder into the root of your `main` branch (keep `.git` from your local clone; do not replace it).
3. Commit and push to GitHub.
4. In repository Settings → Pages, select the `main` branch and `/ (root)` if it is not already configured.

The résumé link expects the PDF at `assets/Yash-Doshi-Resume.pdf`. Keep that file in place or update the two résumé links in `index.html` to match your filename and location.

## Updating content

- Edit `index.html` for your introduction, experience (including the course assignment video link), skills, education, and links.
- Edit `styles.css` for layout, typography, colors, and spacing.
- `script.js` only handles the mobile navigation and current year.

## Before publishing

Check role dates, titles, locations, metrics, public-facing details, and the résumé PDF path.
