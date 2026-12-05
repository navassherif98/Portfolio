# Navas Sherif — Personal Portfolio v6

A responsive static portfolio for a Senior AI/ML Engineer, based on the approved v5 design and updated professional context. Built with HTML, CSS and vanilla JavaScript; no npm/build step.

## Run locally

Open this directory in VS Code and use **Live Server** on `index.html`, or run `python -m http.server 8000` and visit `http://localhost:8000/`.

## Deploy to GitHub Pages

If your existing GitHub Pages repository publishes from the repository root, copy the **contents** of this folder (including `assets/`) to the published branch. Commit and push. If publishing from `/docs`, place the contents there. Don't change the folder structure relative to `index.html`.

## Key files

- `index.html` — content and metadata
- `styles.css` — retained approved v5 base design
- `v6.css` — cleaned v6 skills, credentials, branding, accessibility, and contact refinements
- `script.js` — mobile navigation and optional reveal animations
- `assets/navas-portrait.webp` — approved portfolio portrait
- `assets/Navas_Sherif_Resume.pdf` — downloadable draft one-page resume
- `assets/Navas_Sherif_Resume.docx` — editable resume source for your future updates
- `assets/social-preview.jpg` — 1200×630 Open Graph preview

## Employer brand marks

The previous *imitations* are replaced by references to published company logo imagery and plain-text fallbacks. The third-party remote image URLs are not controlled by this project; external hosts might change or block them. **Best for publication:** obtain appropriately licensed/authorized official logo files for both employers, store locally in `assets/`, and replace the two `company-logo-image` URLs in `index.html`. Do not misrepresent custom text treatments as official logos.

## Credential verification note

Credentials and dates have been transcribed from the information supplied in conversation, not independently issuer-verified. Most are linked to an issuer/Credly page. The Google Professional Data Engineer link supplied uses a Credly `/earner/earned/` URL, which may require authentication. Open Credly → badge → **Share** and paste the public badge URL before deployment.

## Resume disclaimer

This is a first resume draft based on supplied work history, not an employer-verified document. Review content and public contact details before sharing. No invented metrics or confidential client information are included.


## v6.3 (design refinements only)

- Home mark and favicon: same minimal navy N, without extra line or dot.
- Certification cards: issuer logos and compact credential badge previews beside their existing verification links. Logo and badge previews are fetched from public HTTPS sources, with fallbacks for failed loads; the verification links remain the source of credential proof. Badge images represent credential designs, not embedded proof of issuance.
- Contact details: repeated email, phone and location lines reduced to a single row. Footer reduced to copyright and Back to top.
- No changes to professional claims, experience, skills, contact numbers, or resume files.

To make the certification imagery work fully offline, replace the remote image URLs with your downloaded, issuer-provided badge/logo files.
