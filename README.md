# Habiba Akter — Portfolio

A minimal, dark, project-forward single-page portfolio: a fixed intro panel on the left
(name, role, nav, socials) and scrolling content on the right (Projects, Thesis, Skills,
Contact). No build step — plain HTML, CSS, and JS.

## Before you deploy — fill in these placeholders

Search each file for `TODO` / `href="#"` and replace with your real info:

- **`index.html` → `#contact` section**: your email, GitHub, LinkedIn, Codeforces links.
- **`index.html` → `#projects` section**: real GitHub repo links (and live demo links, if any) for each project.
- **`index.html` → hero `#resumeLink`**: add your resume as `resume.pdf` in this folder, then point the link to `"resume.pdf"`.

Also double check the skill "confidence tiers" in `skills.json` reflect how you'd actually rate yourself — they're my best guess from what I know about your stack.

## Deploy on GitHub Pages (free, ~3 minutes)

1. **Create a new repo** on GitHub. Name it either:
   - `your-username.github.io` (deploys at `https://your-username.github.io`), or
   - anything else, e.g. `portfolio` (deploys at `https://your-username.github.io/portfolio`).

2. **Push these three files** (`index.html`, `style.css`, `script.js`) plus this `README.md` to the repo:

   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/your-username/your-repo.git
   git push -u origin main
   ```

3. **Turn on GitHub Pages**:
   - Go to your repo → **Settings** → **Pages**.
   - Under "Build and deployment", set **Source** to `Deploy from a branch`.
   - Set **Branch** to `main` and folder to `/ (root)`. Save.

4. Wait 1–2 minutes, then visit the URL GitHub shows you on that same Pages settings screen.

5. **Every future update**: just edit the files and `git push` — Pages redeploys automatically within a minute or so.

## Local preview

No install needed. Either just double-click `index.html`, or run a tiny local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
portfolio/
├── index.html   # all page content/sections
├── style.css    # theme, layout, responsive rules
├── script.js    # sidebar nav, scroll-spy, mobile menu, reveal animations
└── README.md    # this file
```
