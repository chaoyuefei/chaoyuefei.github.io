# Chaoyue Fei’s research homepage

A single-page research profile with publications and links to papers. The two research workflow articles have permanent URLs under `/posts/`.

## Preview locally

Use Hugo 0.128.0, the version pinned in the Pages workflow. From the repository root, run:

```sh
hugo server --disableFastRender --noHTTPCache
```

Open [the local preview](http://localhost:1313/).

## Add a paper

Add the paper image to `static/images/`. In `content/_index.md`, copy an existing `work-card` block to its intended position. Update the image path and alt text, linked title, DOI, authors, journal and year. See [the homepage conventions](AGENTS.md) for author formatting and layout.

For an article that needs rendered equations, set `math: true` in that page’s YAML front matter.

## Deploy

Pushing to `main` triggers GitHub Pages deployment. The same workflow can also be started manually from the Actions tab. It builds with Hugo in a fresh temporary directory and uploads that directory to Pages. See [the deployment workflow](.github/workflows/hugo.yml).

Built on Pascal Michaillat’s [academic website template](https://github.com/pmichaillat/hugo-website) and PaperMod. See [the template license](LICENSE.md).
