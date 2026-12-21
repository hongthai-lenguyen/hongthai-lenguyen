# Deployment guide (GitHub Pages)

Saving to Google Drive does **not** publish the site. The site goes live only after the `hongthai-lenguyen.github.io/` folder is pushed to GitHub.

On Drive the site folder is `04_Project_Workspace/hongthai-lenguyen/hongthai-lenguyen.github.io/` (previously `Website/`). The surrounding `hongthai-lenguyen` folder is your GitHub **profile** repository; the site itself must go to a separate repository named `hongthai-lenguyen.github.io`.

## The web address

The site is set up for **`https://hongthai-lenguyen.github.io/`**, the user site of the GitHub account `hongthai-lenguyen`. The repository must therefore be named exactly `hongthai-lenguyen.github.io`. Canonical and `og:` tags, `sitemap.xml` and `robots.txt` already use this address.

To move to a custom domain later (e.g. `hongthai.science`), add a `CNAME` file containing the domain, follow GitHub's custom-domain guide, and replace `https://hongthai-lenguyen.github.io` across the folder with the new address. Relative links mean the pages themselves need no other change.

## Steps (web browser only)

1. Sign in to GitHub and create a new **public** repository named `<username>.github.io` (no README).
2. On the empty repository page choose **uploading an existing file**.
3. Drag in **the contents** of `hongthai-lenguyen.github.io/` (not the folder itself): `index.html`, `404.html`, `assets/`, `blog/`, `projects/`, `publications/`, `robots.txt`, `sitemap.xml`, `README.md`, `.nojekyll`. If the browser hides `.nojekyll`, create it in GitHub with **Add file → Create new file**, name `.nojekyll`, leave it empty.
4. Commit to `main`.
5. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)`** → Save.
6. Wait about a minute, then open `https://<username>.github.io/`.

## Steps (command line)

```bash
cd "Portfolio/Website"
git init -b main
git add .
git commit -m "Portfolio website v2"
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

Then enable Pages as in step 5.

## Updating later

Edit files locally (or in Drive), then upload the changed files to GitHub (or `git add`, `git commit`, `git push`). Keep the Drive `hongthai-lenguyen.github.io/` folder and the repository identical; treat the repository as the live copy and Drive as the backup. Before a large redesign, copy the current `hongthai-lenguyen.github.io/` into `Archive/previous_versions/<date>/`.

## Content verification checklist (before going live)

- [ ] BSc dates and GPA confirmed (site shows 2019 – 2023, 8.5/10; CVs disagree)
- [ ] Author lists and your positions match each published article
- [ ] Each DOI opens the right article (they match the CV but could not be opened from the build environment)
- [ ] Preprint still labelled as preprint, or updated if accepted
- [ ] Ongoing project descriptions approved by supervisors and collaborators (OUCRU, University of Newcastle, QCIF) for public display
- [ ] All three blog articles read, edited and approved; references checked
- [ ] Skills list complete; add any tools you use that are not in the CV
- [ ] No phone number, institutional email, referee details or ID documents anywhere
- [ ] Optional: a public CV without private details added as `hongthai-lenguyen.github.io/cv/CV.pdf` and linked from the hero

## Deployment checklist

- [ ] Repository is public and named `<username>.github.io`
- [ ] `.nojekyll` present at the root
- [ ] Pages source set to `main` / root
- [ ] Home, `/blog/`, each article, `/projects/`, `/publications/` open directly by URL
- [ ] A wrong URL shows the custom 404 page
- [ ] Tested on phone, tablet and desktop; light and dark mode; keyboard only (Tab, Enter, arrows in the workflow diagram)
- [ ] Browser console shows no errors (F12 → Console)
- [ ] Social preview checked (paste the URL into a LinkedIn post draft and look at the card)
