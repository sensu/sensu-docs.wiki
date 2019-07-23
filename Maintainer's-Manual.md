## Overview

Sensu docs live primarily at docs.sensu.io, but they also include docs surfaced via bonsai.sensu.io.

Zone 1:

    * Core feature docs  at docs.sensu.io
    * Enterprise and supported asset docs  bonsai.sensu.io

Zone 2 :

    * Associated project docs like https://github.com/sensu/grafana-sensu-go-datasource
    * Docs for writing Sensu plugins
    * Community plugin docs

## Products

The top level of organization in the docs are the six products. Product names are included in the url and cannot partially match another product name. The current six-product limitation is imposed by the design of the homepage, but the site itself is capable of supporting more products.

Product names are defined in a few key locations: config.toml, static/stylesheets/homepage.css, static.json. See [this PR](https://github.com/sensu/sensu-docs/pull/875) as a reference for creating new products or changing product names.

## Versioning

Within each product, docs are versioned through 100% duplication, which means that for every version of each product, we have a folder containing all the docs. Version numbers are included in the url.

### Sensu Go versioning

The following content within the Sensu Go docs is expected to be the same across versions. Other content is likely to have differences between versions.

- Index page
- Get started with Sensu
- Glossary
- FAQs
- Media
- Sample app
- Sandbox
- Install plugins

## Helpful variables

- `.Section` --> `sensu-go`, `plugins`, etc.