# Mona Sobhi — personal site

A single-page academic site: research interests, selected projects, background, and contact. Plain HTML and CSS, no build step, no dependencies, no tracking. The only external requests are the two font stylesheets.

Live structure:

| File | What it is |
| --- | --- |
| `index.html` | The whole site. Markup, styles and nothing else in one file. |
| `cv.pdf` | The CV, served as a download from the Contact section. |
| `README.md` | This file. Not linked from the site. |

Keep `index.html` and `cv.pdf` at the top level of the repo and keep the filename `cv.pdf`. The download link in the page points to `cv.pdf` as a relative path, so moving either file into a subfolder will break the link.

---

## Publishing on GitHub Pages

### Option A, from a browser (no git needed)

1. Create a new repository on GitHub. Public, so Pages works on a free account.
2. Name it one of two ways, and the choice matters:
   - `mona-sobhi.github.io` gives you `https://mona-sobhi.github.io/` with no path suffix. Use your actual GitHub username in place of `mona-sobhi`.
   - Any other name, for example `personal-site`, gives you `https://<username>.github.io/personal-site/`. Fine, just longer.
3. Upload `index.html`, `cv.pdf` and `README.md` to the root of the repository. Drag and drop works, or use **Add file → Upload files**.
4. Go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**. Set the branch to `main` and the folder to `/ (root)`. Save.
5. Wait a minute or two, then reload that settings page. The live address appears at the top.

### Option B, from a terminal

```bash
cd site
git init
git add index.html cv.pdf README.md
git commit -m "Personal site"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Then enable Pages the same way as steps 4 and 5 above.

### Checking it worked

Open the live address and confirm three things: the page loads with the heading "Mona Sobhi", the fonts look like the preview rather than a default serif, and the CV link downloads a two-page PDF. If the layout looks unstyled, the file is probably named something other than `index.html`.

---

## Updating the CV later

Replace `cv.pdf` with the new file, keeping the same name. Nothing in the page needs to change. On GitHub you can delete the old file and upload the new one, or use **Add file → Upload files** and let it overwrite.

---

## Editing the page

Everything is in `index.html`, in reading order. A few places you are likely to touch:

- **Colours and spacing** are CSS variables at the top, in `:root`. The accent colour is `--accent`, the page background is `--paper`.
- **Navigation labels** are in the `.topnav` block near the top of the body.
- **Section text** sits inside `<section>` elements with matching `id` attributes (`research`, `work`, `background`, `contact`) so the nav links resolve. If you rename an `id`, update the matching link.
- **Contact links** are in the `.links` list at the bottom, including the mailto addresses and the LinkedIn URL.

There is no template engine and no JavaScript, so any text you change is the text that appears. Save, refresh, done.

---

## Notes

- The fonts, Cabinet Grotesk and Satoshi, load from Fontshare, and JetBrains Mono from Google Fonts. The page needs an internet connection for them to appear as designed; offline it falls back to a system sans-serif and stays readable.
- No analytics, no cookies, no forms, so there is nothing to disclose and nothing to maintain.
- The page is responsive down to small phone widths. If you add long text, check it at about 375px wide before you publish.
