# miketyau.com — new site (static + Decap CMS)

Brett Adcock–style personal brand site for Mike "Bam" Tyau.
Pages: Home / Bio / Portfolio / Contact. Footer: LinkedIn + Instagram.

## Preview locally
Double-click `index.html`. (Portfolio page shows a small built-in sample locally;
the full list in `data/portfolio.json` loads when served from Netlify.)

## How it works
- Plain HTML/CSS — no build step. Netlify serves the files as-is.
- `portfolio.html` renders `data/portfolio.json` in the browser.
- `/admin` is the Decap CMS panel. It edits `data/portfolio.json` and uploads
  photos to `images/uploads/` by committing to the GitHub repo via Netlify
  Git Gateway. Netlify redeploys automatically (~1 min).
- Contact form uses Netlify Forms (enable notifications in Netlify dashboard).

## One-time setup (do in order)
1. Create free GitHub account → new repo `miketyau-site` → upload these files.
2. Create free Netlify account (sign in with GitHub) → "Import from Git" → pick the repo.
   No build command; publish directory = root.
3. Netlify → Site settings → Identity → Enable Identity.
   - Registration: Invite only.
   - Services → Enable Git Gateway.
   - Identity → Invite user → miketyau@gmail.com → accept invite, set password.
4. Visit `<your-site>.netlify.app/admin` → log in → you can now add artwork + photos.
5. When happy with the preview URL: point miketyau.com DNS at Netlify
   (after the domain is transferred out of OtherPeoplesPixels to GoDaddy).

## Still to fill in
- Final hero headline + hero photo (set in `index.html`; hero image via
  `style="--hero-img:url('images/hero.jpg')"` on the `<header>`).
- Showcase card background photos on the homepage.
- Real LinkedIn URL (currently a placeholder) — Instagram assumed @miketyau.
- Full 80-artwork import with images (from the "2026 WEBSITE" Drive archive).
