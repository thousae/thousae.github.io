# Personal GitHub Pages Site

This is a Jekyll site prepared for GitHub Pages.

## Site structure

- `index.md`: shared research identity and a short introduction.
- `_layouts/home.html`: profile photo, research-focus line (Agentic AI · Efficient Inference Systems · Embodied AI), profile icons, and compact international publications.
- `_data/research.yml`: Agentic AI, Efficient Inference Systems, and Embodied AI; bullet points for the Research page.
- `_data/projects.yml`: five projects from the academic CV, with periods, roles, organizations, and contribution bullets.
- `_data/publications.yml`: complete author lists, venues, and verified links.
- `_includes/publications.html`: shared compact/full publication renderer; titles are plain text.
- `research.md`: bullet lists of research areas and CV projects, with section headings distinct from individual project titles.
- `publications.md`: all five publications, grouped and numbered by international/domestic venue.
- `about.md`: research trajectory and a link to the full academic CV.
- `assets/pdf/Saehun_Chun_CV.pdf`: public academic CV, copied from `../CV/sep_update/` after rebuilding.
- `_config.yml`: metadata, external profiles, and navigation.
- `assets/css/main.css`: responsive single-column layout.

Home shows full author lists beneath publication titles and omits selected-project descriptions, domestic papers, GPA, and teaching details. Full
publication records remain under Publications; teaching records remain
in the academic CV. No unverified metrics, skills, profile links, or demo assets
are published. Paper links are separate from non-clickable titles.

## Local setup

```bash
bundle install
bundle exec jekyll serve
```

## Deploy

1. Rename this repository to `YOUR_GITHUB_USERNAME.github.io` for a user site, or keep any repository name and enable GitHub Pages for a project site.
2. Replace the placeholder profile values in `_config.yml`.
3. Push the repository to GitHub.

## Search visibility

- `/robots.txt` permits crawling, including AI search crawlers, and points to `/sitemap.xml`. It also permits training crawlers; search access and training preferences can be configured separately if needed.
- `jekyll-sitemap` generates the sitemap during the build. When changing the domain, update `url` and `baseurl` in `_config.yml`.
- `jekyll-seo-tag` generates descriptions, canonical URLs, social metadata, and its default structured data. Set a unique `description` in each page's front matter.
- The homepage includes a `Person` JSON-LD record generated from existing profile and research data in `_includes/person-schema.html`.
- After deployment, verify that `/robots.txt` and `/sitemap.xml` return successfully. Verify ownership in Google Search Console, submit the sitemap, and inspect the main page URLs for indexing. These account steps are separate from committing the site files.

Crawler access and structured data help discovery and interpretation; they do not guarantee indexing or citations in AI answers.
