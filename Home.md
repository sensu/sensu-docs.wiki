# Sensu Docs Wiki

Welcome! This wiki is a resource for maintainers of the Sensu docs.

[toc]

## Overview

Sensu docs live primarily at docs.sensu.io, but they also include information stored elsewhere in various forms:

* Core feature docs  at docs.sensu.io
* Enterprise and supported asset docs  bonsai.sensu.io
* Associated project docs like https://github.com/sensu/grafana-sensu-go-datasource
* Docs for writing Sensu plugins
* Community plugin docs
* sensu/examples: 
* sensu/sandbox
* sensu/katacoda-scenarios

## Organization

The docs site is organized by product, version, and section.

```
# URL structure
https://docs.sensu.io/{ product name }/{ version number }/{ section name }/{ page name }

# Example
https://docs.sensu.io/sensu-go/5.11/api/overview
```

### Home page
- URL: https://docs.sensu.io/
- Layout: https://github.com/sensu/sensu-docs/blob/master/layouts/index.html
- Styles: https://github.com/sensu/sensu-docs/blob/master/static/stylesheets/scss/_product-grid.scss
- Content: https://github.com/sensu/sensu-docs/blob/master/config.toml

### Products

- [Sensu Go](): Documentation for and . This is our most important content.
- [Plugins: Originally created as a companion to the [Sensu Plugins organization](), these docs were ported over from http://sensu-plugins.io/ in mid-2018 and haven't been updated much since. They need to be updated to include Sensu Go and re-organized to be a helpful guide for people creating and maintaining Sensu plugins overall (in the Sensu Plugins org, through Bonsai, and otherwise).
- [Sensu Core](): Documentation for . This project is reaching EOL on December 31, 2018. See the EOL milestone for specifics.
- [Uchiwa](): Documentation for . This project is reaching EOL on December 31, 2018. See the EOL milestone for specifics.
- [Sensu Enterprise](): Documentation for . This project is reaching EOL on March 31, 2020. See the EOL milestone for specifics.
- [Sensu Enterprise Dashboard](): Documentation for . This project is reaching EOL on March 31, 2020. See the EOL milestone for specifics.

Product names are defined in a few key locations: config.toml, static/stylesheets/homepage.css, static.json, footer.js. See [this PR](https://github.com/sensu/sensu-docs/pull/875) as a reference for creating new products or changing product names.

### Sensu product dimensions

```
service
	agent
	backend
	sensuctl
platform
	generic linux
	specific linux
	windows
	macOS
artifact
	binary
	package
	Docker image
	Build from source
use case
	containers
	bare metal
	VM
	config management
support level
	supported
	available
	not supported
tier
	OSS (engine)
	free
	licensed
```

## Versioning

Within each product, docs are versioned through 100% duplication, which means that for every version of each product, we have a folder containing all the docs. Version numbers are included in the url.

When making updates to multiple versions of the docs, find and replace is your friend!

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

## User personas

- [Google doc](https://docs.google.com/document/d/1bsELqsuywLmeGIvKEVe8aYemzMTrlmGto-2v9r8rpF4/edit)
- [Company strategy docs with personas](https://docs.google.com/document/d/1RR6KTO8KiQ8HkYovHsgaQXdm8qP_j-rxENsNp-ioIcY/edit?ts=5cedaca1#heading=h.wx5kozb9r3bs)
- Model-based thinkers


## User research

- Google Analytics
- [Qualitative feedback spreadsheet](https://docs.google.com/spreadsheets/d/1fhTYke_fkesU7Ks_i8-jUnhbBu7ubqFtVnUyEZAsIpU/edit#gid=0)
- Discourse
- Community Slack
- Helpscout tickets

## Sensu Go source code

See the [Sensupedia](https://github.com/sensu/sensu-docs/wiki/Sensupedia) for source code references for future automation.

## Search

The Sensu docs use Algolia DocSearch. Log in at algolia.com with the Reliability team credentials stored in 1Password.

## Diagrams

The Sensu diagram template lives in [Lucidchart](https://www.lucidchart.com/invitations/accept/627f2b8d-0db6-4fc0-9c1a-ac8c76caf97d). Diagrams are clearest and smallest when uploaded as SVGs with transparent backgrounds; screenshots and diagrams using non-SVG logos are best uploaded as PNGs.

## Sandbox

The sandbox currently includes a basic monitoring-event-pipline style workflow that can be summarized as follows:

- Create events using the events API
- Handle API-created events
- Add an agent and create a check to collect metrics

## History

The Sensu docs were originally part of the sensu/website project. They moved to a standalone Hugo site in March 2018.

## Future design ideas

* Sensuctl docs design: A slot-machine style command builder that produces docs for different combinations 
* Reference docs design: An expandable, contractable config template with built in docs using the data used for the dashboard form generator. See Nest API explorer: https://developers.nest.com/documentation/api-reference

### Changelogs

### Branding