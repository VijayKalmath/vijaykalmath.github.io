# Vijay S. Kalmath

Personal research website at [vijaykalmath.github.io](https://vijaykalmath.github.io/).

The current website is in `site/`. Edit `site/index.html` to update the bio and publication list. Keep each paper's title, author order, and venue or preprint status consistent with its source. The original Jekyll sources are retained for reference outside the published directory.

## Preview locally

```sh
python3 -m http.server --bind 127.0.0.1 --directory site 8000
```

Open http://127.0.0.1:8000/. The site has no build dependencies.

## Publish

Enable **GitHub Actions** as the publishing source in **Settings → Pages**. Once the new site is approved and merged, a push to `main` deploys `site/` using the GitHub Pages workflow. The workflow can also be run manually from `main`. The previous `gh-pages` deployment can be selected in Pages settings if rollback is needed.
