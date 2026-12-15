# Academic Personal Website

Source for my academic personal website, built with **Jekyll** on top of the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (a fork of the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme). The site is meant to host my biography, publications, talks, teaching, portfolio, blog posts and CV.

![Jekyll](https://img.shields.io/badge/Jekyll-static%20site-CC0000?logo=jekyll&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-hosting-222222?logo=githubpages&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

> **Live at <https://thongvhoang.github.io/hoangthongvo.github.io/>** (work in progress). The site still shows the template's sample content; the checklist below lists what remains to personalise.

## Site sections

| Menu item | Source | Content |
|-----------|--------|---------|
| About (home page) | `_pages/about.md` | Biography |
| Publications | `_publications/` | One Markdown file per paper |
| Talks | `_talks/` | One Markdown file per talk (optional talk map) |
| Teaching | `_teaching/` | Courses and teaching experience |
| Portfolio | `_portfolio/` | Projects |
| Blog Posts | `_posts/` | Dated posts (`YYYY-MM-DD-title.md`) |
| CV | `_pages/cv.md` | Curriculum vitae |

The menu itself is defined in `_data/navigation.yml`.

## Personalisation checklist

- [x] `_config.yml` – `url`, `baseurl` and `repository` set for GitHub Pages
- [ ] `_config.yml` – set `title`, `name`, `description` and the `author` block (avatar, bio, location, employer, Google Scholar, LinkedIn, GitHub, …)
- [ ] `images/` – replace `profile.png` with my own photo
- [ ] `_pages/about.md` and `_pages/cv.md` – write the biography and CV
- [ ] Replace the sample files in `_publications/`, `_talks/`, `_teaching/`, `_portfolio/` and `_posts/`
- [ ] `files/` – upload PDFs (papers, slides, CV); they are served at `/files/<name>.pdf`
- [ ] `_data/navigation.yml` – remove menu items I do not use (for example the template's "Guide")
- [x] Publish on GitHub Pages (enabled from branch `master`, folder `/`)

Tip: the scripts and notebooks in `markdown_generator/` can generate publication and talk pages from a TSV file.

## Publishing on GitHub Pages

GitHub serves a site at the root address `https://<username>.github.io` only when the repository is named `<username>.github.io`. This repository belongs to the account `thongvhoang`, so:

- **Project site (current setup):** Pages deploys from branch `master`, folder `/`, to `https://thongvhoang.github.io/hoangthongvo.github.io/`, with `url: https://thongvhoang.github.io` and `baseurl: "/hoangthongvo.github.io"` in `_config.yml`. Every push to `master` rebuilds the site.
- **Root site:** alternatively, move this content into the `thongvhoang.github.io` repository and set `url: "https://thongvhoang.github.io"` with an empty `baseurl`.

## Run locally

Requires Ruby (with development headers), Bundler and Node.js.

```bash
git clone https://github.com/thongvhoang/hoangthongvo.github.io.git
cd hoangthongvo.github.io
bundle install            # if it fails, delete Gemfile.lock and retry
bundle exec jekyll serve -l -H localhost --config _config.yml,_config.dev.yml
```

Then open <http://localhost:4000>. The page rebuilds automatically when files change (`_config.yml` changes need a restart).

## Repository structure

```
.
├── _config.yml          # Site-wide settings
├── _config.dev.yml      # Overrides for local development
├── _data/               # Navigation menu, UI text, author data
├── _pages/              # Standalone pages (about, cv, publications, talks, …)
├── _publications/       # Publication entries
├── _talks/              # Talk entries
├── _teaching/           # Teaching entries
├── _portfolio/          # Portfolio entries
├── _posts/              # Blog posts
├── _includes/, _layouts/, _sass/, assets/   # Theme templates and styles
├── files/               # Downloadable files (PDFs, slides, …)
├── images/              # Images, including the profile picture
├── markdown_generator/  # TSV → Markdown generators for publications and talks
└── talkmap.ipynb, talkmap.py, talkmap/      # Map of talk locations
```

## Credits

- [Academic Pages](https://github.com/academicpages/academicpages.github.io) template by Stuart Geiger and contributors
- [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme, © 2016 Michael Rose

Released under the [MIT License](LICENSE).

## Author

**Thong Vo Hoang** – [@thongvhoang](https://github.com/thongvhoang)
