# Seller Photo QC: internship report

Source of the FCAJ internship report of Hoàng Đức Tuấn (First Cloud AI Journey, 22/09/2026 to 30/11/2026), in English and Vietnamese. The site is built with Hugo from the FCJ workshop template.

- Published site: https://hoangtuan1-max.github.io/fcaj-report/
- Project source code: https://github.com/HoangTuan1-max/seller-photo-qc
- Live demo: https://d3fe1ykemmnhkq.cloudfront.net/

## Contents

| Section | Folder |
| --- | --- |
| 1. Worklog (weeks 1 to 11) | `content/1-Worklog/` |
| 2. Proposal | `content/2-Proposal/` |
| 3. Blogs posted | `content/3-BlogsPosted/` |
| 4. Events participated | `content/4-EventParticipated/` |
| 5. Workshop | `content/5-Workshop/` |
| 6. Self-evaluation | `content/6-Self-evaluation/` |
| 7. Sharing and feedback | `content/7-Feedback/` |

Each page has an English file (`_index.md`) and a Vietnamese file (`_index.vi.md`). Images are in `static/images/`.

## Build

Every push to `main` runs `.github/workflows/hugo.yml`, which builds the site with Hugo 0.134.3 (extended) and publishes it to the `gh-pages` branch. To preview locally:

```bash
hugo server
```

## Author

Hoàng Đức Tuấn ([HoangTuan1-max](https://github.com/HoangTuan1-max)), FCAJ 2026.
