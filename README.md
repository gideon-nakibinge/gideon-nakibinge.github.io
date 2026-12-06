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
| `blog.md`, `_posts/` | Blog index and posts |
| `404.html` | "Page not found" page |
| `_config.yml` | Site title, navigation, and contact details shown in the sidebar |
| `_layouts/default.html`, `_includes/` | Page template, header/footer, icons, project cards and SVG data visuals |
| `assets/css/style.css` | Styles |

Contact details and profile links (Google Scholar, ORCID, LinkedIn, Medium) live under `author:` in `_config.yml`; empty values are hidden.
## Writing a blog post

1. Add a Markdown file to `_posts/` named `YYYY-MM-DD-short-title.md`, for example `_posts/2027-01-15-encrypted-inference.md`.
2. Start it with front matter, then write the post in Markdown:

   ```markdown
   ---
   title: "Running XGBoost on encrypted data"
   description: "One or two sentences shown on the blog list and in search results."
   tags: [privacy, machine learning]
   ---
   Your text here. Use ## for section headings.
   ```

3. Commit to `main` (on GitHub you can use **Add file → Create new file**). The post appears at `/blog/YYYY/MM/short-title/`, on the home page, and in the RSS feed at `/feed.xml`.

Images go in `assets/images/` and are added with `![Alt text](/assets/images/name.png)`.
To cross-post to Medium, use Medium's **Import a story** with the post's URL: Medium then credits this site as the original (canonical) source.
The `_posts/2026-12-06-welcome.md` starter post can be edited or deleted.

## Local preview

```bash
gem install bundler jekyll
jekyll serve
```
