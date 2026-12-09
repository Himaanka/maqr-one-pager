# Maqr — Phase 1 one-pager

A static site: one `index.html` plus the scroll film in `film/`. There's no build step and nothing to install.

```
index.html                  the whole page (HTML, CSS and JS inlined)
film/maqr-1080.mp4          scroll film, wide screens      (18.8 MB)
film/maqr-720.mp4           scroll film, smaller screens   (10.6 MB)
film/maqr-portrait-720.mp4  scroll film, phones            (7.2 MB)
film/poster-*.webp          still frames shown before the film loads
favicon.svg                 tab icon (turns white on dark tab bars)
favicon.ico                 tab icon for older browsers and search results
apple-touch-icon.png        home-screen icon on iPhone and iPad
```

The page loads two fonts from Google Fonts (Be Vietnam Pro, IBM Plex Mono). Everything else is in this folder.

## Preview it on your computer

From this folder:

```powershell
python -m http.server 8080
```

Then open http://localhost:8080. Double-clicking `index.html` won't work, because browsers block the film when a page is opened as a file.

## Put it on GitHub

1. On github.com, click **+** (top right), then **New repository**.
2. Name it, e.g. `maqr-one-pager`. Choose Private or Public. Don't add a README, .gitignore or licence, because this folder already has them.
3. Click **Create repository** and copy the URL it shows, e.g. `https://github.com/<you>/maqr-one-pager.git`.
4. In PowerShell, from this folder:

```powershell
git init -b main
```

```powershell
git add .
```

```powershell
git commit -m "Maqr Phase 1 one-pager"
```

```powershell
git remote add origin https://github.com/<you>/maqr-one-pager.git
```

```powershell
git push -u origin main
```

The first push opens a GitHub sign-in window. The largest file is 18.8 MB, under GitHub's 100 MB limit, so you don't need Git LFS.

If you'd rather not use git: on the new empty repository page, click **uploading an existing file**. Drag in `index.html`, `README.md`, `.gitignore` and the `film` folder, then click **Commit changes**. Each file is under the 25 MB browser-upload limit.

## Deploy on Vercel

1. Go to vercel.com and sign in with the Vercel account you want to use.
2. Click **Add New…**, then **Project**.
3. Under **Import Git Repository**, connect GitHub if Vercel asks. Give it access to the `maqr-one-pager` repo, then click **Import** next to it.
4. On the configure screen:
   - **Framework Preset:** Other
   - **Root Directory:** `./` (leave as is)
   - **Build Command:** leave empty (override to empty if it fills one in)
   - **Output Directory:** leave empty (it serves the repo root)
   - **Install Command:** leave empty
   - **Environment Variables:** none
5. Click **Deploy**. In about a minute you get a `https://<project>.vercel.app` URL.

From then on, every push to `main` redeploys automatically. Pushes to other branches get their own preview URLs.

## Add your own domain (optional)

1. In the Vercel project, go to **Settings**, then **Domains**, then **Add**, and enter the domain (e.g. `maqrpower.com`).
2. Vercel shows the DNS records to add at your domain registrar. That's usually an `A` record for the bare domain and a `CNAME` for `www`.
3. Once DNS propagates, Vercel issues the HTTPS certificate automatically.

## Check after deploying

- The hero film plays as you scroll, on desktop and on a phone.
- The tour cards (Data, Power, Continuity) appear and **Skip to site ↓** works.
- **Contact us** scrolls to the contact section, and **Copy address** copies the email address.
- The tab icon cycles through the three Maqr symbols while the page is open, and rests on the bolt in a background tab.
