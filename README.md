# Kyeong Sun Kim — Research Profile

Academic profile of **Kyeong Sun Kim (김경선)**: PhD in Civil & Environmental Engineering, Seoul National University
(2026; advisor Prof. Sung-Ryul Kim); KAIST InnoCORE PRISM-AI Center.

**Live site:** [ksk5429.github.io/research](https://ksk5429.github.io/research/) ·
**Detailed research notes:** [ksk5429.github.io/research-notes](https://ksk5429.github.io/research-notes/)

## Status

|              |                                                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stage        | In use. GitHub Actions publishes the site when a site file changes on `main`                                                                            |
| Works today  | The published page and its internal links work, and the site builds with the current gems; the nine papers with a DOI agree with their Crossref records |
| Not used     | The theme's blog, project, CV and publication pages                                                                                                     |
| Last checked | 25 Dec 2026, by an AI agent (full build, link check, Crossref comparison, formatting, accessibility test); no person has checked this                   |

---

## Research

Offshore wind turbine foundations and how to monitor them: scour and natural frequency of tripod suction-bucket
foundations, structural health monitoring, uplift of foundations studied by centrifuge tests and particle image
velocimetry, finite element limit analysis, and digital twins.

---

## About this repository

This repository hosts the source for [ksk5429.github.io/research](https://ksk5429.github.io/research/), built with the
[al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (MIT).

- The text of the site is in `_pages/about.md`. `_bibliography/papers.bib` and `_data/cv.yml` hold publications and a CV as
  data, but no page shows them at the moment.
- Theme and layout files (`_layouts/`, `_sass/`, `_includes/`, `assets/`) are al-folio upstream, modified minimally.
- `.github/workflows/deploy.yml` builds the site, checks its internal links and publishes it to the `gh-pages` branch when
  a site file changes on `main`. Pull requests are built and checked, but not published.
- The other workflows check the formatting (`prettier.yml`), scan the code (`codeql.yml`) and, when started by hand, test
  the accessibility of a page (`axe.yml`).
- `CUSTOMIZE.md`, `INSTALL.md`, `FAQ.md` and the other guides come from al-folio. They describe the theme in general,
  including workflows and pages that this repository does not have.

### Local preview

```bash
pip install nbconvert
bundle install
bundle exec jekyll serve
```

Requires Ruby 3.3 (the series the site is built with), Bundler, Python and ImageMagick. The build stops without `nbconvert`,
because it converts the theme's sample notebook in `assets/jupyter/`. Then open `http://localhost:4000/research/`.

On 25 Dec 2026 these commands were run on Windows, with image conversion switched off and with empty stand-ins for three
gems that need a C compiler (`eventmachine`, `http_parser.rb`, `fast-stemmer`).

---

## Contact

- GitHub: [@ksk5429](https://github.com/ksk5429)
- ResearchGate: [Kyeong-Sun-Kim-2](https://www.researchgate.net/profile/Kyeong-Sun-Kim-2)

---

## License

Site source: MIT License (inherited from [al-folio](https://github.com/alshedivat/al-folio)).
Content (text, figures, publications): © 2026 Kyeong Sun Kim — all rights reserved unless otherwise noted.
