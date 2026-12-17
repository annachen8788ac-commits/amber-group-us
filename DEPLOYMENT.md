# Deployment Guide — Amber Group U.S. Website Concept

This is a static website. No Node.js, database, or build command is required.

## 1. Test locally
From this folder run:

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

## 2. Upload with Netlify (quickest)
1. Sign in to Netlify.
2. Choose **Add new site** → **Deploy manually** (or drag-and-drop deploy).
3. Unzip this package on your computer.
4. Drag the unzipped `amber-group-us-site` folder (the folder containing `index.html`) into the deploy area.
5. Netlify will provide a temporary `*.netlify.app` address.
6. In **Domain management**, add `ambergroup-us.io`.
7. Follow Netlify's DNS instructions at your domain registrar and enable HTTPS after DNS verification.

## 3. Upload with Cloudflare Pages
1. Sign in to Cloudflare and open **Workers & Pages** → **Create** → **Pages**.
2. Choose **Upload assets** / direct upload.
3. Upload the unzipped project folder contents (the files `index.html`, `about.html`, `services.html`, `careers.html`, `contact.html`, and the `assets` folder).
4. Deploy. No build command is needed; the output directory is the uploaded project root.
5. Add `ambergroup-us.io` under the Pages project’s **Custom domains** and follow the DNS setup.

## 4. Upload to traditional hosting (cPanel / FTP)
1. Unzip the package locally.
2. Open your hosting control panel's **File Manager** or connect with an FTP client.
3. Open the domain's document root, commonly `public_html/` or `public_html/ambergroup-us.io/`.
4. Upload the *contents* of `amber-group-us-site` into that document root, not the ZIP itself.
5. Confirm `index.html` is directly inside the document root.
6. Visit the domain and enable/verify SSL (HTTPS) in your hosting panel.

## 5. Important pre-launch checklist
- Confirm the exact U.S. operating/employing legal entity and its relationship to Amber Group.
- Obtain approval for all brand marks and official imagery. The current logo image is referenced from a third-party-hosted public image URL; replace it with the approved company-provided SVG/PNG asset for production.
- Have legal/compliance approve service descriptions, regulatory statements and disclosures.
- Replace sample career roles and contact placeholders with approved information.
- Add a privacy notice, terms, cookie controls as applicable, and secure backend integration before collecting applicant or visitor data.
- Test mobile navigation, all links, and HTTPS after deployment.

## 6. File structure

```text
amber-group-us-site/
├── index.html
├── about.html
├── services.html
├── careers.html
├── contact.html
├── README.md
├── DEPLOYMENT.md
└── assets/
    ├── styles.css
    └── site.js
```

This project is a static front-end starter. Contact forms, application submission, admin login, and database storage are not implemented.
