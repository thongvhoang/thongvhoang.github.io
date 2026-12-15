# thongvhoang.github.io

Source of my personal website, **<https://thongvhoang.github.io>**, built with **Jekyll** on top of the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (a fork of the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme). It hosts my biography, CV, a short publications overview and selected projects.

![Jekyll](https://img.shields.io/badge/Jekyll-static%20site-CC0000?logo=jekyll&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-222222?logo=githubpages&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

## Site sections

| Menu item | Source | Content |
|-----------|--------|---------|
| About (home page) | `_pages/about.md` | Biography and what I work on |
| Publications | `_pages/publications.md` | Short overview, links to Google Scholar |
| Portfolio | `_portfolio/` | One Markdown file per project |
| CV | `_pages/cv.md` | Education, experience, research, skills |

The menu is defined in `_data/navigation.yml`; site-wide settings and the sidebar profile are in `_config.yml`.

## To do

- [ ] Replace the generic `images/profile.png` with my own photo
- [ ] Optionally add blog posts (`_posts/YYYY-MM-DD-title.md`) and re-add "Blog Posts" to the menu

## Publishing

GitHub Pages builds the site from branch `master`, folder `/`. Because the repository is named `thongvhoang.github.io`, it is served at the root address with `url: https://thongvhoang.github.io` and an empty `baseurl`. Every push to `master` rebuilds the site.

## Run locally

Requires Ruby (with development headers), Bundler and Node.js.

```bash
git clone https://github.com/thongvhoang/thongvhoang.github.io.git
cd thongvhoang.github.io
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
├── _pages/              # Standalone pages (about, cv, publications, portfolio, …)
├── _portfolio/          # Portfolio entries
├── _includes/, _layouts/, _sass/, assets/   # Theme templates and styles
├── images/              # Images, including the profile picture
├── markdown_generator/  # TSV → Markdown generators for publications and talks
└── talkmap.ipynb, talkmap.py, talkmap/      # Map of talk locations
```

## Credits

- [Academic Pages](https://github.com/academicpages/academicpages.github.io) template by Stuart Geiger and contributors
- [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme, © 2016 Michael Rose

Released under the [MIT License](LICENSE).

## Author

**Hoang-Thong Vo** – [@thongvhoang](https://github.com/thongvhoang) · [LinkedIn](https://www.linkedin.com/in/thongvhoang2161)
