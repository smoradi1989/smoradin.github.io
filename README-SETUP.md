# Sajjad Moradi Academic Website + CMS

This package turns the static portfolio into a Jekyll-powered GitHub Pages site with Decap CMS.

## Important authentication requirement

The CMS is configured for **Decap Turbo's hosted GitHub backend** (`turbo-github`). A static GitHub Pages site cannot safely complete GitHub OAuth by itself: an OAuth client secret must never be placed in browser JavaScript. Decap Turbo provides the hosted authentication/API proxy. You must create a Decap Turbo account, connect the GitHub account that owns `smoradi1989/smoradi1989.github.io`, create a site for that repository, and copy its Site ID into `admin/config.yml`.

Documentation:
- https://decapcms.org/docs/turbo-getting-started/
- https://decapcms.org/docs/backends-overview/
- https://decapcms.org/docs/add-to-your-site/

## Deploy

1. Back up your current GitHub repository.
2. Upload the contents of this package to the repository root, preserving folders.
3. Ensure GitHub Pages is configured to deploy from `main` / root.
4. In Decap Turbo, connect GitHub and install/authorize its GitHub App for the repository `smoradi1989/smoradi1989.github.io`.
5. Create a Turbo site. Copy its Site ID into `admin/config.yml`, replacing `REPLACE_WITH_DECAP_TURBO_SITE_ID`.
6. Commit that config change.
7. Open `https://smoradi1989.github.io/admin/` and sign in through the configured GitHub connection.

## What you can edit

- Profile, title, summary, photograph, profile links and homepage highlights
- About, research introduction, beyond-research and contact details
- Research projects and images
- Research innovation entries, images and external/article links
- Academic experience
- Publications
- Technical skills
- News posts with featured images and Markdown body

Uploads are stored in `assets/uploads/`. The CMS editorial workflow lets you draft/review/publish content. Published changes are committed to the configured GitHub branch; GitHub Pages then rebuilds the site.

## Before publishing

Replace `YOUR_EMAIL@example.com`, placeholder social links, and any generic biography or experience content with verified details. Check all publication metadata and current publication status before presenting it.
