# Avian Eco-Evolutionary Physiology Lab

Website of Bin-Yan Hsu's lab, Department of Life Science, Tunghai University (Taichung, Taiwan).
It replaces the old Weebly site at binyannhsu.weebly.com.

The site is plain HTML and CSS with no build step, so it can be hosted on GitHub Pages as is.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home: research overview, highlights, news |
| `research.html` | Six research themes |
| `publications.html` | Journal papers (with search box) and conference presentations |
| `people.html` | PI, current members, alumni |
| `achievements.html` | Student achievements, in English and Traditional Chinese |
| `join.html` | Join us: for prospective students and postdocs |
| `profile.html` | PI CV: positions, education, grants, peer review |

Shared styles are in `assets/css/style.css`, the menu and publication search in `assets/js/main.js`.
The typeface is Archivo (SIL Open Font License), served from `assets/fonts/` so the site does not depend on Google Fonts.

## Design

Swiss / national-park-brochure style: an eggshell title band, one full-width photo, thick black rules, one typeface, square corners and no shadows.
The colours come from the lab logo: the eggshell, and the great tit's dark blue cap and yellow belly. All colours, type sizes and spacing are variables at the top of `style.css`; change them there.

The design skill used for this style is saved in `.claude/skills/web-design-engineer/`, so Claude can follow the same rules in later design work. It does not change the website itself.
It is an unmodified copy of `skills/web-design-engineer` (version 1.3.1, commit `bd5d426`) from <https://github.com/ConardLi/web-design-skill>, used under the MIT License; keep the `LICENSE` file with it.

## Common edits

- **Add a news item:** in `index.html`, copy a `<li>` inside `<ul class="timeline">` and put it at the top. Add `class="highlight"` to show it in bold.
- **Add a paper:** in `publications.html`, copy a `<li class="pub">` block into the right year (for a new year, copy a whole `<section class="pub-group ruled split">` block). Wrap your own name in `<b>…</b>`.
- **Add a person:** in `people.html`, copy a `<div class="person">` block. To add a photo, put it in `assets/img/people/` and write `<span class="avatar" style="background-image:url('assets/img/people/name.jpg')"></span>`.
- **Edit the Join us text:** in `join.html`, each group has its own `<section>`. If you add or rename one, also update the `<ul class="jump">` links near the top. The visa paragraph appears once, for MSc students, PhD students and postdocs together. The Chinese is in `<div class="zh-text">`. Bin-Yan wrote it separately, so it is not a translation of the English.
- **Add a student achievement:** in `achievements.html`, each year has up to three parts: Grants awarded, Prizes won, Thesis completed. Copy an `<li>` inside the right part and fill in the name, then the English then `<br>` and the Chinese inside `<span lang="zh-Hant-TW">…</span>`. The grey `<li class="context">` row says which grant or meeting the names below belong to. For a new year, copy a whole `<section class="feat-group ruled split">` block. For a photo, add `<figure><img src="assets/img/people/name.jpg" alt="..."><figcaption>...</figcaption></figure>` as the last thing in the `<li>`. Ask the student before adding a name or photo.
- **Add an awarded poster:** show a thumbnail only, not the full PDF, unless Bin-Yan has cleared that PDF. Put a 336 px wide `.webp` picture in `assets/img/posters/` and copy a `<figure class="poster">` into the winner's `<li>` in `achievements.html`. Blur any photo that may not be shared online. If the poster has results that are not ready to share, make the picture 168 px wide so the text cannot be read. This repository is public, so do not commit the PDF either.
- **Photos:** all images from the old Weebly site are in `assets/img/photos/` (page banners and captioned photos) and `assets/img/logos/` (institution, funder and conference logos). The lab logo is `assets/img/logo.png`. Files such as PDFs live in `assets/files/`.
- **Add a photo to a research theme:** resize it to 1408 px wide, save it in `assets/img/photos/`, and copy a `<figure class="wide">` into the theme in `research.html`, just above the collaborators. Credit the photographer in the caption.
- **Photo credits:** `tit-eggs-2019.jpg` is © Pierre-Lou Chapot, who allows Bin-Yan to use it for non-commercial purposes only. Keep the credit next to it, and ask the photographer before any other use.
- **Swap a banner:** replace the file in `assets/img/photos/` with one of the same name, or change the `<img src=...>` inside `<figure class="photo">`. `--focus` sets which part of the photo stays visible when it is cropped (left-right, then top-bottom).
- **After changing `style.css`:** change the number in `style.css?v=...` in the head of all seven pages (use today's date, or add a letter for a second change that day). Otherwise returning visitors can see the new page with the old styles for a while.
- **Header and footer** are repeated in each page; change all seven files when you edit them.

## Publishing with GitHub Pages

The site is at <https://binyannhsu.github.io/ornithology-lab/>.
Settings → Pages → Build and deployment → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`.
Every change to `main` goes live within a few minutes.

- The address comes from the repository name. If you rename the repository, update the full addresses in the head of each page and in `sitemap.xml`.
- Search engines only read `robots.txt` at the main address, so it lives in the `binyannhsu.github.io` repository, together with a `sitemap.xml` that points to the one here.
- That repository also forwards the lab's old page addresses to this site.

To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
