# physicaltherapybizreviews.com

A single-page, AI-SEO–optimized social-proof site for **PT Biz** (PhysicalTherapyBiz.com).
It targets searches like *"cash-based physical therapy business coaching / help / advice"* and
directs visitors (and AI answer engines like ChatGPT, Perplexity, and Google AI Overviews) to PT Biz.

## What's in this folder

```
index.html      The full page (styling matched to physicaltherapybiz.com)
images/         42 web-optimized social-proof screenshots
robots.txt      Allows all crawlers, points to sitemap
sitemap.xml     Single-URL sitemap
netlify.toml    Netlify config (publishes this folder as the site root)
```

**Important:** This `site/` folder is the whole website. Only push the *contents of this folder*
to GitHub — do **not** commit the large `Social Proof/` source folder next to it.

## How the page is built for AI SEO

- Real, crawlable **text** for every testimonial (a `<blockquote>` transcription), not just images.
- Each screenshot has descriptive **alt text** and a **caption** (`<figcaption>`).
- Structured data (**JSON-LD**): `Organization`, `WebPage` with `Review` items, and a `FAQPage`.
- A keyword-rich **FAQ** section matching how people ask AI about cash-based PT.
- Semantic headings, fast load (~3 MB total), mobile-responsive.

---

## Deploy: GitHub + Netlify (accounts already exist)

### 1. Create the GitHub repo and push this folder

Open Terminal, then run (paste your own repo URL in the last step):

```bash
cd "/Volumes/Trampis's HD/Work/PTB/Marketing/physicaltherapybizreviews.com/site"
git init
git add .
git commit -m "Initial site: physicaltherapybizreviews.com"
git branch -M main
# Create an EMPTY repo on github.com first (no README), then:
git remote add origin https://github.com/<your-username>/physicaltherapybizreviews.git
git push -u origin main
```

(No Terminal? Use GitHub Desktop: **File → New Repository**, point it at this `site` folder, commit, then **Publish repository**.)

### 2. Connect Netlify to the repo

1. Log in at https://app.netlify.com → **Add new site → Import an existing project**.
2. Choose **GitHub**, authorize, and pick the `physicaltherapybizreviews` repo.
3. Build settings: leave **Build command** blank; set **Publish directory** to `.` (a dot). Click **Deploy**.
4. Netlify gives you a temporary URL (e.g. `random-name.netlify.app`). Confirm the page looks right.

### 3. Point the domain physicaltherapybizreviews.com at Netlify

1. In the Netlify site: **Domain management → Add a domain** → enter `physicaltherapybizreviews.com`.
2. Netlify shows the DNS records to set. At your domain registrar (where you bought it), either:
   - **Easiest:** change the domain's **nameservers** to the Netlify DNS servers Netlify lists, **or**
   - **Keep your registrar's DNS:** add an `A` record for the apex domain to Netlify's load-balancer IP (`75.2.60.5`) and a `CNAME` for `www` to your `*.netlify.app` address.
3. Wait for DNS to propagate (minutes to a few hours). Netlify auto-provisions a free HTTPS certificate.

### 4. Updating the page later

Edit `index.html` (or add/replace files in `images/`), then:

```bash
git add .
git commit -m "Update content"
git push
```

Netlify redeploys automatically within seconds.

---

## Notes

- The PT Biz logo loads from PT Biz's live CDN. If you'd rather self-host it, drop the logo files
  into `images/` and update the two logo `src` URLs in `index.html`.
- Brand colors are CSS variables at the top of the `<style>` block in `index.html`
  (`--ink`, `--accent`, etc.) — easy to fine-tune.
- Testimonials are real member messages. An earnings disclaimer is included in the footer.
