# Jia Jia Math

This repository holds the source for [Jia Jia Math](https://mathjiajia.github.io/).

## Preview locally

With Hugo 0.170.0 and Dart Sass 1.108.2 on your `PATH`, clone the site with its DoIt theme and start the preview.

```sh
git clone --recurse-submodules https://github.com/mathjiajia/mathjiajia.github.io.git MySite
cd MySite
hugo serve
```

## Publish

Commit your source edits and push to `master`. GitHub Actions runs Hugo and publishes the generated `public/` directory to GitHub Pages. Running `hugo` locally produces the same directory for inspection.
