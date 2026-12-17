# Amber Group U.S. Website Concept

A responsive, static multi-page website starter inspired by the public information architecture and restrained editorial style of Amber Group's public website.

## Pages
- `index.html` — home
- `about.html` — company overview
- `services.html` — solution areas
- `careers.html` — sample careers layout
- `contact.html` — contact placeholder

## Run locally
No build step or dependencies are required. Open `index.html` in a browser, or run a local server:

```bash
python -m http.server 8080
```

Then visit http://localhost:8080.

## Deploy
Upload the project contents to any static hosting provider (for example, Cloudflare Pages, Netlify, Vercel static hosting, or an S3-compatible website host).

## Before publishing
This is an independent website concept, not an official Amber Group website or an authorized representation. The header/footer now references an Amber wordmark image hosted by a third-party publisher. Verify the asset against the current official brand kit and replace the remote URL with the approved company-supplied SVG/PNG before production deployment. The project does not copy Amber Group's proprietary website source code.

Before production use:
1. Obtain written authorization to use the Amber Group name, marks and brand assets.
2. Confirm the exact U.S. employing/operating legal entity and its relationship to Amber Group.
3. Have legal and compliance teams approve every service, regulatory, licensing and performance statement.
4. Replace sample job roles with approved live vacancies.
5. Add verified contact details, privacy notice, cookie controls and applicable terms.
6. Connect contact and careers forms to approved, secure backend services. No forms or data collection are implemented in this static starter.

## Customization
- Global design tokens and responsive layout: `assets/styles.css`
- Mobile navigation and footer year: `assets/site.js`
- Page content: individual HTML files

## Reference
Public-facing content structure was informed by the Amber Group website: https://www.ambergroup.io/ and its careers page: https://www.ambergroup.io/careers. This project is not affiliated with or endorsed by Amber Group.
