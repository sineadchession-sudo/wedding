# Sinéad & AJ — Wedding Website

Single-page wedding website for Sinéad & AJ, 4th June 2027, Monte do Serrinho Country House, Algarve, Portugal.

Built with vanilla HTML, CSS, and JavaScript — no build step, no dependencies.

---

## Before You Deploy

Two placeholders need filling in `index.html` before the site goes live:

1. **RSVP button URL** — find the `btn-rsvp` anchor tag and replace `href="#"` with the Google Form URL.
2. **OG image** — find `<meta property="og:image" content="">` and add a URL to a preview image (used when the site is shared on social media / WhatsApp).

---

## Deployment Options

### Option 1 — GitHub Pages (free, recommended)

1. Push the repo to GitHub (the `main` branch, or whichever branch you want to serve).
2. Go to **Settings → Pages** in the GitHub repository.
3. Under **Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/` within a minute or two.
5. To use a custom domain (`sineadandaj.com`):
   - Add a file called `CNAME` to the root of the repo containing just the domain name:
     ```
     sineadandaj.com
     ```
   - In your domain registrar's DNS settings, add a `CNAME` record pointing `www` → `<your-username>.github.io`, and an `A` record for the apex domain pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - Back in GitHub Pages settings, enter your custom domain and enable **Enforce HTTPS**.

---

### Option 2 — Netlify (free, drag-and-drop)

1. Go to [netlify.com](https://netlify.com) and log in.
2. From the dashboard, drag the project folder (the one containing `index.html`) onto the **"drag and drop your site folder here"** area.
3. Netlify will deploy instantly and give you a random URL like `https://random-name.netlify.app`.
4. To use a custom domain, go to **Site settings → Domain management → Add custom domain** and follow the DNS instructions provided.

---

### Option 3 — Cloudflare Pages (free, fast global CDN)

1. Push the repo to GitHub.
2. Go to [pages.cloudflare.com](https://pages.cloudflare.com) and log in.
3. Click **Create a project → Connect to Git**, select the repo.
4. Leave build settings blank (no build command, no output directory — the site is already static).
5. Click **Save and Deploy**.
6. Add a custom domain under **Custom Domains** in the project settings.

---

### Option 4 — Any static web host

The entire site is a single `index.html` file. Upload it to the root of any web host that serves static files (e.g. Vercel, AWS S3 + CloudFront, or a traditional cPanel host) and it will work immediately.

---

## Local Preview

No server needed — just open `index.html` in a browser:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve it locally with Python for a more accurate preview (avoids any browser file:// quirks):

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```
