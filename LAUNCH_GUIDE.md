# Noai Health & Wellness — Launch Guide
**Domain:** www.noaihealth.com · **Host:** Render (Static Site)

---

## 1. Files to deploy
Put all of these at the **root** of one GitHub repo (same folder, no subfolders):

| File | Purpose |
|------|---------|
| `index.html` | The website itself |
| `noai-share.png` | 1200×630 social-share image (referenced by the page's meta tags) |
| `noai-logo.png` | Square logo used by the SEO structured data |
| `robots.txt` | Allows search engines + points to the sitemap |
| `sitemap.xml` | Helps Google index the site |

> The site is one self-contained file — no build step, no dependencies.

---

## 2. Create the GitHub repo
1. Go to github.com → **New repository** → name it (e.g. `noai-website`) → Create.
2. Upload the 5 files (drag-and-drop into the repo, or push with git) so they sit at the repo root.

---

## 3. Create the Static Site on Render
1. Sign in at **render.com** → **New +** → **Static Site**.
2. Connect your GitHub account and select the `noai-website` repo.
3. Settings:
   - **Build Command:** *(leave blank)*
   - **Publish Directory:** `.`  (a single dot = repo root)
4. Click **Create Static Site**. Render deploys it to a temporary address like
   `noai-website.onrender.com` — open it to preview the live site.

Every time you push a change to GitHub, Render redeploys automatically.

---

## 4. Add your custom domains
In Render: your site → **Settings → Custom Domains → + Add Custom Domain**.
Add **both**:
- `www.noaihealth.com`
- `noaihealth.com`

Render automatically creates the redirect between the two and then shows you the
**exact DNS records** to enter. (Render's free plan includes 2 custom domains — exactly enough.)

---

## 5. Configure DNS at your registrar
Log in wherever the domain is registered (GoDaddy, Namecheap, Cloudflare, etc.),
open the **DNS** settings for noaihealth.com, and add the records **exactly as Render displays them**:

- **www** → **CNAME** record → value = the `…onrender.com` hostname Render gives you.
- **root / `noaihealth.com`** →
  - If your provider supports **ALIAS / ANAME / CNAME flattening** (Cloudflare, Namecheap): point the root at the same `…onrender.com` hostname.
  - Otherwise: add the **A record** to the IP address Render shows.

> Always copy the values straight from Render's dashboard — don't use values from anywhere else, since they can change.

DNS changes usually take a few minutes, occasionally up to 48 hours.

---

## 6. Verify + SSL
1. Back in Render's **Custom Domains** section, click **Verify** next to each domain.
2. Once verified, Render automatically issues a **free SSL certificate** and forces
   **HTTPS** (http → https). No extra steps.
3. Visit https://www.noaihealth.com — you're live. 🎉

---

## 7. After launch
- **Google Search Console** (search.google.com/search-console): add the property,
  verify ownership, and submit `https://www.noaihealth.com/sitemap.xml`.
- **Google Business Profile**: claim/verify the Palmetto Bay listing using the same
  address, phone, and hours below — this is what gets you into the local map pack.
- **Test the booking widget** on the live domain (it won't render inside previews,
  but loads once hosted).
- **Test a social share**: paste your URL into Facebook's Sharing Debugger and an
  iMessage/WhatsApp chat to confirm the share card image appears.

---

## Pre-launch checklist
- [ ] **Replace the contact email** — still the placeholder `hello@noaihealth.com`.
- [ ] Confirm phone **(786) 912-7044**.
- [ ] (Optional) Change the Practice Better booking widget accent from red to brand green.
- [ ] (Optional) Add exact map **coordinates** to the SEO data (Google Maps → right-click pin → copy lat/long).
- [x] Logo, brand palette, EN/ES toggle
- [x] Team (Dr. Tony Rodriguez, Laura Ruiz RN, Elizabeth Noriega RN)
- [x] Full IV Therapy menu
- [x] Booking widget + all CTAs linked
- [x] SEO meta, Open Graph, structured data, address

---

## Site reference (already in the site)
- **Business:** Noai Health and Wellness, LLC
- **Address:** 17571 SW 175 Terrace, Suite 219, Palmetto Bay, FL 33157
- **Phone:** (786) 912-7044
- **Hours:** Mon–Fri · 9am–6pm ET
- **NPI:** 1750210860
- **Social:** instagram.com/noaihealth · facebook.com/noaihealth
- **Booking:** Practice Better (embedded)
