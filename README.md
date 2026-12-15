# R-ArcGIS Bridge Documentation

This repository contains the public facing source of https://developers.arcgis.com/r-bridge.

We use this repository to build out the internal docs infrastructure. This way, you, the community can contribute. 

## Building docs

```bash
# update api reference
just doc-ref

# update articles
just doc-pages
```

To build **API Reference** run `dev/generate-api-ref.R`. This will clone all of the repositories and build the documentation using pkgdown and some other magic. 

To build all other documentation run `dev/generate-docs.R`. This will render `.qmd` files to GitHub-flavored Markdown using R Markdown.
