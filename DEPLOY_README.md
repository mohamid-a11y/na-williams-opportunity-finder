# NA Williams · Amazon Opportunity Finder

A self-contained web app that ranks Amazon categories and brands by how much
recoverable revenue is sitting in poorly optimized listings, so NA Williams
knows who to pursue and why.

Everything is bundled into a single `index.html`. No build step, no server,
no external requests. Drop it on GitHub Pages and share the link.

## Publish to GitHub Pages (about 2 minutes)

### Option A — no command line
1. Go to https://github.com/new and create a repo, e.g. `na-williams-opportunity-finder`. Public is simplest for Pages.
2. On the new repo page, click **uploading an existing file**.
3. Drag in `index.html` and `.nojekyll` from this folder. Commit.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = main**, folder **/ (root)**. Save.
5. Wait about a minute. Your live link appears at the top of that same Pages screen:
   `https://YOUR-USERNAME.github.io/na-williams-opportunity-finder/`

### Option B — git command line
```bash
git init
git add index.html .nojekyll
git commit -m "NA Williams opportunity finder"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/na-williams-opportunity-finder.git
git push -u origin main
```
Then do step 4 above (Settings → Pages).

### Option C — GitHub CLI
```bash
gh repo create na-williams-opportunity-finder --public --source . --push
gh api -X POST repos/YOUR-USERNAME/na-williams-opportunity-finder/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

## About the "Draft cold email" button

On this shared version the email is generated in the browser from each lead's
own gap data. There is no API key in the page, so nothing is exposed and it
works for anyone you send the link to.

If you later want live model-written drafts, stand up a small proxy that holds
your Anthropic key (a Cloudflare Worker or Vercel function is enough), then
point the draft function at that URL. Keep the key on the server, never in the
page.

## Data

This runs on realistic sample data with credible distributions. The scoring
engine is production logic. To analyze real listings, replace the
`generateData()` function with a feed from Keepa, the Rainforest API, Jungle
Scout, or Amazon SP-API. Nothing else in the analysis changes.
