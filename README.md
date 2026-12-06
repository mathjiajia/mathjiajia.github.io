# Jia Jia Math

This repository holds the source for [Jia Jia Math](https://mathjiajia.github.io/).

## Preview locally

With Hugo 0.170.0 on your `PATH`, clone the site with its DoIt theme and start the preview.

```sh
git clone --recurse-submodules https://github.com/mathjiajia/mathjiajia.github.io.git MySite
cd MySite
hugo serve
```

To update DoIt to the latest commit on its `main` branch, run `git submodule update --remote --merge themes/DoIt`. Preview the site, then commit the updated `themes/DoIt` in this repository.

## Publish

Commit your source edits and push to `master`. GitHub Actions runs Hugo and publishes the generated `public/` directory to GitHub Pages. Running `hugo` locally produces the same directory for inspection.
