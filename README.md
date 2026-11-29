# Chanyuan (Abigail) Parker — personal website

A plain HTML/CSS site. There's no build step and nothing to install.

| File | What's in it |
|---|---|
| `index.html` | Profile, research (publications, working papers), teaching, talks & media, service |
| `style.css` | Colors, fonts, layout (rarely needs touching). If you edit it, bump `style.css?v=3` to `?v=4` in both HTML files so browsers pick up the change. |
| `assets/headshot.jpg` | Your photo (square works best) |
| `home/`, `cv/`, `resources/`, … | Redirects so old Google Sites links still work |
| `CNAME` | Tells GitHub Pages to serve the site at www.abigailzhang.com |

## Common edits

- **Add a talk or a paper:** copy an existing `<li>…</li>` block and edit the text. Comments in
  the HTML (`<!-- … -->`) mark where things go.
- **Change the photo:** replace `assets/headshot.jpg`.

To preview locally, double-click `index.html`.

To edit online, open the file on github.com, click the pencil icon, and click **Commit changes**.
The live site updates in about a minute.

## One-time setup on GitHub Pages

1. Create a free account at github.com.
2. Create a new **public** repository (e.g. `website`) and upload every file in this folder
   (*Add file → Upload files*; drag the whole folder contents in).
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` and `/ (root)`, then **Save**.
4. The site appears at `https://<username>.github.io/website/` within a minute or two.

### Pointing www.abigailzhang.com at it

The domain was registered through Google Domains, which moved to **Squarespace Domains**. Sign in
at domains.squarespace.com with the same Google account and open **DNS settings**:

- Change the `www` **CNAME** record to `<username>.github.io`. It currently points to Google
  Sites (`ghs.googlehosted.com`).
- Optional, so `abigailzhang.com` without "www" works too: add **A** records for `@` pointing to
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.

Then in **Settings → Pages**, enter `www.abigailzhang.com` as the custom domain and tick
**Enforce HTTPS** once it's available. GitHub renews the certificate automatically.
