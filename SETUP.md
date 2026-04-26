# Conrad Harrow author site — setup

Static one-page author site, hosted free on GitHub Pages, served on `conradharrow.com`.

## Files in this folder

- `index.html` — the page itself. Single file. No build step.
- `images/` — the three book covers (Books I, II, III).
- `CNAME` — tells GitHub Pages which custom domain to serve. Already set to `conradharrow.com`.

## Before you ship

In `index.html`:

1. **Replace ASIN placeholders.** Each book card has an Amazon link with `REPLACE_ASIN_X`. Get the ASIN from each book's KDP product page URL (or from the Amazon product URL itself — it's the `B0...` segment after `/dp/`) and paste in. Three books, three ASINs:
   - `REPLACE_ASIN_1` → *What Remains of Them*
   - `REPLACE_ASIN_2` → *What Was Never Said*
   - `REPLACE_ASIN_3` → *What Came After*

2. **Paste in the Mailchimp embed code.** The Newsletter section currently has a simple `mailto:` fallback form. To wire up real subscriber capture:
   - In your Mailchimp dashboard: **Audience → Signup forms → Embedded forms → Copy/paste onto your site**.
   - Replace the fallback `<form>...</form>` block in the `newsletter` section with the Mailchimp embed.
   - Look for the comment block beginning `MAILCHIMP FORM EMBED` to find the right place.

3. **(Optional) GLAD Goods logo in the footer.** If you have a small `glad-goods-logo.jpg` (round, ~28x28 minimum), drop it into `images/` and uncomment the `<img>` tag in the footer.

That's it for the code.

## Setup — Part A: GitHub Pages

The repo `gladgoods/conradharrow-site` is already created.

### 1. Push the files

From this folder (`Conrad Harrow Website/`):

```bash
cd "/path/to/Conrad Harrow Website"
git init
git add index.html images/ CNAME SETUP.md
git commit -m "Initial author site"
git branch -M main
git remote add origin git@github.com:gladgoods/conradharrow-site.git
git push -u origin main
```

If you don't have SSH keys set up, use the HTTPS URL:

```bash
git remote add origin https://github.com/gladgoods/conradharrow-site.git
```

…and authenticate via your GitHub credential manager.

### 2. Turn on GitHub Pages

- Go to the repo on github.com → **Settings** → **Pages** (left sidebar).
- Under **Build and deployment**:
  - Source: **Deploy from a branch**
  - Branch: `main` / `/ (root)`
  - Click **Save**.
- Wait 1–2 minutes. GitHub will publish to `https://gladgoods.github.io/conradharrow-site/`.
- Confirm it loads at that URL.

### 3. Add the custom domain in GitHub

- Same Settings → Pages page.
- Under **Custom domain**, enter `conradharrow.com` and click **Save**.
- The CNAME file in the repo will be picked up automatically.
- **Don't** check "Enforce HTTPS" yet. Wait until after step B.4 below; HTTPS provisioning needs DNS to be pointed first or it'll fail.

## Setup — Part B: Namecheap DNS (or whichever registrar holds conradharrow.com)

This points `conradharrow.com` to GitHub Pages.

### 1. Log in to your registrar → manage `conradharrow.com` → DNS / Advanced DNS

If the domain currently points anywhere (Carrd, a parking page, etc.), you'll see those records. **Take a screenshot of the existing records first** in case you need to roll back.

### 2. Delete any existing website records

- Find any A records and CNAME records currently pointed at the website.
- Delete those. (Leave email-related records — MX, TXT for SPF/DKIM — untouched.)

### 3. Add the GitHub Pages records

For the apex domain (`conradharrow.com`), add **four A records**, all using `@` as the host:

| Type | Host | Value           | TTL       |
|------|------|-----------------|-----------|
| A    | @    | 185.199.108.153 | Automatic |
| A    | @    | 185.199.109.153 | Automatic |
| A    | @    | 185.199.110.153 | Automatic |
| A    | @    | 185.199.111.153 | Automatic |

For the `www` subdomain, add **one CNAME record**:

| Type  | Host | Value                | TTL       |
|-------|------|----------------------|-----------|
| CNAME | www  | gladgoods.github.io  | Automatic |

(No `https://`, no trailing slash on the CNAME value.)

### 4. Save and wait

- Save the records.
- DNS propagation usually takes 10–60 minutes, occasionally up to a few hours. Check progress at `https://www.whatsmydns.net/#A/conradharrow.com`.
- Once `conradharrow.com` resolves to one of the GitHub IPs, your site is live on the domain.

### 5. Enforce HTTPS on GitHub

Back in GitHub repo → Settings → Pages:
- Wait for the "DNS check successful" green message under Custom domain. This usually comes within an hour after DNS propagates.
- Then check **Enforce HTTPS**. GitHub will provision a Let's Encrypt cert automatically. Takes another 5–15 minutes.

## Updating the site later

Any change — new book card, updated bio, swapped Mailchimp account — is a code edit + git push:

```bash
# edit index.html locally
git add index.html
git commit -m "Add Book IV - The Ones Who Stayed"
git push
```

GitHub Pages picks up the change within ~30 seconds.

## When Book 4 (*The Ones Who Stayed*) lands

1. Drop the cover into `images/` as `04-the-ones-who-stayed.jpg`.
2. Add a fourth `<div class="book">` block in the Books grid, following the pattern of the other three.
3. Update the bio paragraph to reflect that the series now has four volumes (the current language says "A fourth volume, *The Ones Who Stayed*, is in progress" — change that to past tense once it's published).
4. Change Book III's `meta` from "Book III — new" to plain "Book III"; mark the new one as "Book IV — new".
5. Push.

## Troubleshooting

- **"Domain doesn't resolve"** — DNS hasn't propagated yet. Wait. If it's been more than 4 hours, double-check the records match exactly what's listed above.
- **"GitHub says DNS check failed"** — Usually means an old A record is still in the DNS pointing somewhere else. Delete it.
- **HTTPS won't enable** — Custom domain has to verify before HTTPS provisioning works. Make sure the green DNS check has fired in repo settings before enabling Enforce HTTPS.
- **Site shows up at `conradharrow.com` but not `www.conradharrow.com`** — The CNAME record for `www` is missing or wrong. Add it per step B.3 above.
- **`mailto:` form does nothing** — That's the fallback behavior — the form just opens the user's mail client. Once you paste in the Mailchimp embed code (see "Before you ship" step 2), real subscriber capture works.

## Notes

- **Author photo:** intentionally none. Conrad Harrow is a pen name; an austere no-photo author page fits the work and protects pen-name integrity.
- **Color palette:** charcoal on warm cream, slate-blue accent, muted ochre rule. Derived from the In the Minor Key book covers (Book III's typography color = the slate; Book I's lit window = the ochre; Book III's paper-feel = the cream). If you want to tune, the values live in `:root` at the top of the `<style>` block in `index.html`.
- **Typography:** EB Garamond (Google Fonts), matching the typography on the books themselves.
- **One-page architecture:** all sections (About, Books, Newsletter, Footer) on a single scroll. Add anchor links to header nav later if you want — they'll already work because each section has an `id`.
