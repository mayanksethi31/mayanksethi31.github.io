# Mayank Sethi

[Home](https://mayanksethi31.github.io/) · [Journey](https://mayanksethi31.github.io/journey.html) · [Notes](https://mayanksethi31.github.io/notes.html) · [Reads](https://mayanksethi31.github.io/books.html) · [Photo Diary](https://mayanksethi31.github.io/photos.html) · [Now](https://mayanksethi31.github.io/now.html)

My personal notebook for observations, photos, and predictions that future me may regret putting in writing.

[![Homepage preview](homepage.png)](https://mayanksethi31.github.io/)

## Editing the site

The site uses Jekyll, Markdown, and a custom layout with light and dark themes. All source files live in [docs](docs/). The [writing guide](docs/README.md) includes templates for photos, notes, and books.

| To change | Edit |
| --- | --- |
| Headline and introduction | [index.html](docs/index.html) |
| Work and projects | [journey.md](docs/journey.md) |
| Current focus | [now.md](docs/now.md) |
| Observations and reflections | [\_posts](docs/_posts/) |
| Reading list | [books.yml](docs/_data/books.yml) |
| Photo diary | [\_photos](docs/_photos/) and [assets](docs/assets/) |
| Navigation and footer | [default.html](docs/_layouts/default.html) |
| Colours, type and spacing | [site.css](docs/assets/site.css) |

## Local preview

With Ruby and Jekyll installed, run these commands from the repository root.

```sh
jekyll serve --source docs
```

Visit [localhost on port 4000](http://localhost:4000/). To check the build without running a server, use `jekyll build --source docs`.

## Publishing

GitHub Pages publishes the `docs/` folder on `gh-pages`. Make changes on `main`, preview them, and commit the intended files. From an up-to-date local `main`, publish the same commit to both branches with the following command.

```sh
git push origin main main:gh-pages
```

If a branch has diverged, review and merge the changes before retrying. A commit on `main` alone does not update the live site.

## Credits

Built with [Jekyll](https://jekyllrb.com/) using [OpenAI Codex](https://openai.com/codex/). Inspiration from [Derek Sivers](https://sive.rs/now) and [Simon Willison](https://simonwillison.net/).
