# EuroPass ADI

Private travel document application portal — static single-page site, no build step.

## Local preview

Open `index.html` in a browser, or run:

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repo to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Leave **Framework Preset** as **Other** (no build command).
4. **Root Directory**: `EUROPASS` (or repo root if `index.html` is at root).
5. Deploy.

### Use a clear project name (important)

Avoid vague or misleading Vercel URLs (for example names that look like generic “application” spam).

In Vercel → **Project Settings** → **Domains**, add a readable name such as:

- `europass-adi-portal.vercel.app`

Or connect your own domain (for example `apply.yourcompany.com`).

## If browsers show “Deceptive Website Warning”

Google Safe Browsing flags sites that look like government impersonation, collect sensitive data without clear disclaimers, or use misleading “official” wording.

This project includes:

- A top-of-page disclaimer (not EU / not government)
- Honest private-service wording on the generated document
- Security headers in `vercel.json`

After you deploy the updated site:

1. Confirm the live site shows the disclaimer and updated document text.
2. Request a review: [Google Safe Browsing — Report a detection problem](https://safebrowsing.google.com/safebrowsing/report_error/) → **I am the owner of this web site** → enter your URL → request review.
3. Reviews often take 1–3 days. The warning may remain until Google clears the domain.

### Prevent re-flagging

- Do not claim EU or government affiliation.
- Keep the disclaimer visible on every deploy.
- Use a professional domain name, not a random default subdomain.
- Share the real support email; avoid “agent” language that sounds like phishing.
- Do not embed unexpected third-party scripts or redirects.

## Deploy to GitHub Pages

1. Push to GitHub.
2. Repo **Settings** → **Pages** → **Source**: Deploy from branch.
3. Branch: `main`, folder: `/EUROPASS` (or root as appropriate).
4. Save.

## Project layout

```
EUROPASS/
├── index.html    # entire app (HTML, CSS, JS inline)
├── vercel.json   # Vercel static site + security headers
└── README.md
```
