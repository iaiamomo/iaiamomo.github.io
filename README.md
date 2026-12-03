# Flavia Monti: personal website

Static site (HTML + CSS, no build step) published with GitHub Pages.

## Structure

| File | Page |
|---|---|
| `index.html` | Home: bio, available thesis, contacts |
| `publications.html` | Links to Google Scholar, Scopus, ORCID, dblp |
| `service.html` | Organizing committees, PC memberships, reviewing |
| `projects.html` | Ongoing and finished projects |
| `teaching.html` | Courses by academic year |
| `assets/css/style.css` | All styles (colors are the variables at the top) |
| `assets/img/` | Profile photo and favicon |

The header (menu) and footer (social icons) are repeated in each of the five
HTML files: when you change one, change it in all five.

## Editing

- **New PC membership / review:** copy a `<li>…</li>` line in `service.html`.
- **New project:** copy an `<article class="project">…</article>` block in `projects.html`.
- **New academic year:** copy a `<section class="year">…</section>` block in `teaching.html`.
- **Theme color:** change `--accent` in `assets/css/style.css`.

## Local preview

Open `index.html` in a browser, or run:

```sh
python -m http.server 8000
```

and go to <http://localhost:8000>.

## Publishing

Every push to the `main` branch updates the site at
<https://iaiamomo.github.io> within a minute or two.

```sh
git add -A
git commit -m "Update site"
git push
```
