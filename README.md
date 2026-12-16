# Racetrack Health website (preview)

Plain HTML site for GitHub Pages. No build step.

## Files
- `index.html` (home), `lift-off.html`, `resources.html`, `team.html`
- Images (logos, headshots, flywheel, ESCMID photo, favicon) sit in the same folder as the pages

Every page has `<meta name="robots" content="noindex, nofollow">` so search engines skip it while it's a preview. Remove that line from all four pages at launch.

## Put it on GitHub Pages
1. On github.com, click **New repository**. Name it `racetrack-site`. Public. Create.
2. On the empty repo page, click **uploading an existing file**.
3. Drag in everything from this folder (all the files: the four `.html` pages, the images, and `README.md`). Click **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment," set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**. Save.
5. Wait a minute or two. The site appears at `https://YOUR-USERNAME.github.io/racetrack-site/`.

## Update it later
Open the file on GitHub, click the pencil icon, edit, commit. Or drag in a new version of the file. Changes go live in a minute or two.

## At launch (racetrack.health)
1. Remove the `noindex` line from all four pages.
2. In **Settings > Pages > Custom domain**, enter `racetrack.health` and save. Check **Enforce HTTPS** once it's available.
3. At your domain registrar, replace the Google Sites records with:
   - Four `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A `CNAME` record for `www` pointing to `YOUR-USERNAME.github.io`
   - Leave any `MX` (email) records alone.
