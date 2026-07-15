# Deploying to Hostinger

This site is plain static files — no build step, no Node. Two ways to get it live:

## Option A — hPanel file manager (fastest)

1. In hPanel, open **Websites → Manage → File Manager** for the domain you want (e.g. a subdomain like `portfolio.soarsedesign.com`, created under **Domains → Subdomains**).
2. Upload `soarse-portfolio-hostinger.zip` into that domain's `public_html/`.
3. Right-click the zip → **Extract**, then delete the zip.
4. Done — `index.html` and `demos/` should sit directly inside `public_html/`.

## Option B — Git deploy (auto-updates from GitHub)

hPanel → **Websites → Manage → Git**:

- Repository: `https://github.com/julianclamas-gif/soarse-portfolio-.git`
- Branch: `main`
- Directory: leave blank (deploys to `public_html`)

Then click **Deploy**. Re-deploy (or enable the webhook) after each push and Hostinger pulls the latest.

## Notes

- Everything is self-contained: screenshots are embedded in `index.html`, and the `demos/` pages carry their own assets. No database, no PHP.
- The Vercel copy at https://soarse-portfolio.vercel.app stays live independently — Hostinger is just another host for the same files.
- If the portfolio lands on a subdomain, no link changes are needed; all internal links are relative.
