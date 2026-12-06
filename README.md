# gideon-nakibinge.github.io

Personal academic website of Gideon Nakibinge, built with Jekyll and served by GitHub Pages.
Live at **https://gideonnakibinge.me** (custom domain set by the `CNAME` file; DNS is managed at Namecheap).

## Structure

| File | Page |
| --- | --- |
| `index.md` | About (biography, research interests, current work) |
| `research.md` | Research projects |
| `publications.md` | Publications and manuscripts |
| `cv.md` | Curriculum vitae |
| `_config.yml` | Site title, navigation, and contact details shown in the sidebar |
| `_layouts/default.html`, `_includes/` | Page template, header/footer, icons, project cards and SVG data visuals |
| `assets/css/style.css` | Styles |

Contact details and profile links (Google Scholar, ORCID, LinkedIn, Medium) live under `author:` in `_config.yml`; empty values are hidden.
Text marked with `class="todo"` renders as a yellow placeholder and should be replaced before publishing.

## Local preview

```bash
gem install bundler jekyll
jekyll serve
```
