# AARDAK ENTERPRISES — GitHub Pages Static Website

Static HTML/CSS corporate website for **AARDAK ENTERPRISES**, ready for GitHub Pages with a custom domain.

## Key Files
- `index.html` — Main static landing page
- `site.css` — Responsive stylesheet (`#092D65`, `#0875D1`, `#168FE5`, `#F5A623`)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `CNAME.example` — Rename to `CNAME` with your actual domain when deploying

## Before Publishing
1. Replace the bracketed contact placeholders (`[Technology Park...]`, `[+91 ...]`, `[contact@aardakenterprises.com]`, `[www.aardakenterprises.com]`) in `index.html` (and the `mailto:` address in the inline script).
2. Rename `CNAME.example` to `CNAME` and set your exact custom domain (e.g., `aardakenterprises.com` or `www.aardakenterprises.com`).

## Deploying to GitHub Pages with a Custom Domain
1. Push this repository to GitHub.
2. Go to **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
3. Under **Custom domain**, enter your domain (or commit your `CNAME` file) and enable **Enforce HTTPS**.
4. Configure DNS at your domain registrar:
   - For an apex domain (`aardakenterprises.com`): create `A` records pointing to GitHub Pages IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`).
   - For `www` subdomain (`www.aardakenterprises.com`): create a `CNAME` record pointing to `<your-github-username>.github.io`.
