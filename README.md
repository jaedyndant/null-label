# NULL — Record Label Site

Marketing/portfolio site for **NULL**, a dark techno and electronic record
label. Static site showcasing the label's roster, releases, and contact info.

Live: https://null-label.vercel.app/

## Tech Stack

- Plain HTML, CSS, and vanilla JavaScript (no build step, no framework)
- Google Fonts (JetBrains Mono)
- Deployed on [Vercel](https://vercel.com/) as a static site

## Local Development

No build tooling or dependencies are required. To preview the site locally:

```bash
# Option 1: just open it directly
open index.html

# Option 2: serve it with any static file server (recommended, avoids
# file:// path issues with relative links/fetch)
npx serve .
# or
python3 -m http.server 8000
```

Then visit the printed local URL (e.g. http://localhost:8000).

Deployment is handled by Vercel's static site detection — pushing to the
default branch is enough; no build command or output directory config is
needed.

## File Structure

```
.
├── index.html          # Home page
├── about.html          # About page
├── contact.html        # Contact page
├── releases.html       # Releases listing
├── roster.html         # Artist roster
├── style.css           # Top-level stylesheet (legacy/shared styles)
├── css/
│   └── style.css       # Main site stylesheet
├── js/
│   └── main.js          # Main site script
├── app.js              # Page-level interactivity
├── lace.js              # Decorative/visual effect script
├── favicon.ico
└── apple-touch-icon.png
```

## Notes

- Each HTML page is self-contained with its own `<head>` metadata (title,
  description, Open Graph / Twitter tags) for SEO/sharing.
- There is no package.json / npm dependency tree — this is intentionally a
  dependency-free static site.
