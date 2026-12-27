# jeongseopsong.github.io

Personal academic homepage, built by GitHub Pages with Jekyll. There is no local build step: push to `main` and GitHub rebuilds the site.

## Updating content

All content lives in data files. Edit them directly on github.com or locally.

| What | File |
|---|---|
| Name, title, email, photo, CV, Scholar/SSRN/ORCID links, home-page introduction (`bio`) | `_config.yml` |
| Appointments, education, research interests | `_data/cv.yml` |
| Journal articles (newest first) | `_data/publications.yml` |
| Working papers | `_data/working_papers.yml` |
| Journal articles in Korean | `_data/publications_ko.yml` |
| Policy research & commentary | `_data/projects.yml` |
| Invited talks (home page) | `_data/presentations.yml` |
| Teaching | `_data/teaching.yml` |
| Committee and evaluation roles (`roles`), editorial boards (`editorial`), referee journals (`referee`) | `_data/service.yml` |

Adding a paper: copy an existing entry at the top of `_data/publications.yml` and change the fields. Put `*` after the corresponding author's name. Use `doi` when there is one; otherwise `url`. For accepted papers without an issue yet, write `status: Forthcoming` instead of volume and pages.

Photo and CV: put the files under `assets/` (e.g. `assets/img/profile.jpg`, `assets/cv.pdf`) and set `photo` and `cv` in `_config.yml`.

## Search engines

`/sitemap.xml` and `/robots.txt` are generated on every build. To register the site with Google Search Console or Naver Search Advisor, choose the HTML tag method, copy the `content` value of the tag they show, and paste it into `google_site_verification` or `naver_site_verification` in `_config.yml`.

## Layout

- `index.html`: Home: profile column (photo, email, links) beside the introduction, then sections (academic positions, education, research interests, policy research & commentary, professional activities: appointments, talks, editorial & peer review)
- `research/index.html`: Research (working papers, publications, then publications in Korean)
- `talks/index.html`: redirect from the old Talks page to the Invited Talks section of Home
- `teaching/index.html`: Teaching
- `_layouts/default.html`: shared head, search engine metadata, top bar and footer. The CV link appears in the bar once `cv` is set.
- `assets/css/site.css`: styles. Colors and the font (Source Sans 3, with Pretendard for Korean) are CSS variables at the top, with a dark set below them.
- `assets/js/site.js`: dark mode toggle and the Abstract buttons on the Research page. Without JavaScript, abstracts are shown open.
- `404.html`: page shown for broken links (not indexed by search engines)
- `favicon.ico`, `assets/apple-touch-icon.png`: site icons (Konkuk KU initial wordmark)
