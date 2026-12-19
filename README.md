# BEE-L lab website

Website of the Brain Electrophysiology and Epilepsy Lab (BEE-L), Neurological Institute,
Tel Aviv Sourasky Medical Center and Tel Aviv University.

It is a static site served by GitHub Pages. There is no build step: every file in this
repository is published as is.

| File | What it is |
|---|---|
| `index.html` | The whole site: home page and the "Join us" view, in English and Hebrew |
| `accessibility.html` | Accessibility statement (Israeli Standard 5568 / WCAG AA) |
| `404.html` | "Page not found" page |
| `assets/` | Logo, favicon and the image shown when the link is shared |
| `robots.txt`, `sitemap.xml` | Help search engines find the site |
| `CNAME` | Only once a custom domain exists: one line with the domain |

**How to edit:** see [EDITING.he.md](EDITING.he.md) (Hebrew).

## Publishing (one time)

1. Create a GitHub organization for the lab, `BEE-L` (github.com/BEE-L).
2. In it, create a **public** repository named exactly `bee-l.github.io`
   (organization name + `.github.io`).
3. Upload every file in this folder, including `.nojekyll`
   ("Add file" → "Upload files", or `git push`).
4. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. After about a minute the site is live at `https://bee-l.github.io`.

If the organization gets another name, the address changes with it. Update the
address in `index.html` (canonical and `og:` tags), `accessibility.html`,
`robots.txt` and `sitemap.xml`.

## Custom domain (later)

1. Ask the domain's owner (for a university subdomain, TAU computing) for a DNS
   `CNAME` record from the new name, e.g. `beelab.tau.ac.il`, to `bee-l.github.io`.
2. Settings → Pages → Custom domain: enter the name, save, then tick "Enforce HTTPS".
   GitHub adds the `CNAME` file for you.
3. Update the site address in the files listed above.
