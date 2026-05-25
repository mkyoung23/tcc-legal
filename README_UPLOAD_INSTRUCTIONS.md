# Upload these to GitHub Pages — step-by-step

The files in this folder need to live on GitHub Pages so they serve as proper rendered HTML (App Store requirement). Right now Supabase Storage forcibly serves them as `text/plain`, which would cause App Review rejection under Guideline 5.1.1.

## What you'll do (~5 minutes total)

### Step 1 — Create the public repo (1 min)
1. Open https://github.com/new in your browser
2. Repository name: **`tcc-legal`**
3. Visibility: **Public** (required — Pages free tier needs public)
4. Leave everything else unchecked (no README, no .gitignore, no license — you'll upload them directly)
5. Click **Create repository**

### Step 2 — Upload the four files (2 min)
1. On the new empty repo page, click **"uploading an existing file"** (the link in the middle of the page)
2. Open Finder → `Cmd+Shift+G` → paste: `/Users/mkyoung23/TCC/tcc-legal/`
3. Drag **all four files** into the GitHub upload box:
   - `index.html`
   - `privacy.html`
   - `terms.html`
   - `support.html`
   - (Do NOT upload this `README_UPLOAD_INSTRUCTIONS.md` — it's just for you)
4. Scroll down. Commit message: `Initial legal pages`
5. Click **Commit changes**

### Step 3 — Enable GitHub Pages (1 min)
1. On the repo, click **Settings** (top tab)
2. In the left sidebar, click **Pages**
3. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** / `/(root)` → click **Save**
4. Wait 30–60 seconds. The page will refresh and show:
   > "Your site is live at https://mkyoung23.github.io/tcc-legal/"

### Step 4 — Verify the URLs render correctly (30 sec)
Open each in your browser. All four should show as styled, rendered HTML (NOT raw source code):

- https://mkyoung23.github.io/tcc-legal/ ← landing page
- https://mkyoung23.github.io/tcc-legal/privacy.html
- https://mkyoung23.github.io/tcc-legal/terms.html
- https://mkyoung23.github.io/tcc-legal/support.html

### Step 5 — Tell me when done
Just say "GitHub Pages is live" and I'll:
- Update the URLs in `AuthenticationView.swift` and `ProfileView.swift` (these change ship in Build 214 — Build 213 keeps pointing to the old Supabase URLs which is fine for current testers)
- Paste the URLs into your App Store Connect notes
- Confirm App Review will see properly-rendered legal docs

## Why we're not using `git push` from your Mac
This Mac doesn't have GitHub SSH keys set up. The web upload is faster than configuring SSH right now. If you want SSH set up later for ongoing edits, that's a separate 5-min task.

## If you'd rather use `timecapsulecamera.com` later
GitHub Pages now is the fastest path to unblock App Review. You can move to `timecapsulecamera.com/privacy` later by adding a CNAME — the URL change is one more Build (215) deploy, not a hard migration.
