# savcisens.com

Source for [savcisens.com](https://savcisens.com), the personal academic site and blog of Germans Savcisens. Built with [Hugo](https://gohugo.io) (extended) and [Tailwind CSS](https://tailwindcss.com) v4.

## Run it locally

```bash
npm install
npm run dev:css   # Tailwind watcher (keep running)
npm run dev       # Hugo server at http://localhost:1313
```

## Build

```bash
npm run build     # minified CSS + hugo --gc --minify -> public/
npm run build:cv  # also compiles the CV to static/docs/Resume.pdf (needs lualatex)
```

Pushing to `main` builds and deploys the site to GitHub Pages (`.github/workflows/hugo-page.yml`).

## Adding content

Each section keeps one Markdown file per entry in `content/<section>/items/`. Start new talks and teaching entries from their templates:

```bash
hugo new talks/items/202701_short-name.md
hugo new teaching/items/202701_short-name.md
```

- Publications: `content/publications/items/`; a `mixtape:` list adds the cassette.
- Blog posts: `content/blog/`; `cv: true` also lists the post in the CV.
- Co-author ORCID iDs: `data/authors.yaml`.
- Display labels for talk, service and supervision types: `data/labels.yaml`.

## License

Content © Germans Savcisens, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
