# Sensu docs wiki

Welcome! This wiki is a resource for maintainers of the Sensu docs.

- [Contributing](https://github.com/sensu/sensu-docs/blob/master/CONTRIBUTING.md)

## Overview

Sensu docs live primarily at docs.sensu.io, but they also include information stored elsewhere:

* **[docs.sensu.io](https://docs.sensu.io)**: Sensu docs
* **[bonsai.sensu.io](https://bonsai.sensu.io)**: Docs  for individual assets and Bonsai instructions
* **[grafana-sensu-go-datasource](https://github.com/sensu/grafana-sensu-go-datasource)** README
* **[sensu-go-plugin](https://github.com/sensu/sensu-go-plugin)**: Sensu Go plugin skeleton
* **[sensu/examples](https://github.com/sensu/examples)**: Repo of config examples and usage patterns for Sensu Go
* **[sensu/sandbox](https://github.com/sensu/sandbox)**: Source code for the [Vagrant-based sandbox](https://github.com/sensu/sandbox/tree/master/sensu-go) and the [Katacoda+Docker sandbox](https://github.com/sensu/sandbox/blob/master/sensu-go-docker)
* **[sensu-k8s-quick-start](https://github.com/sensu/sensu-k8s-quick-start)**: Source code for a Kubernetes tutorial
* **[sensu/katacoda-scenarios](https://github.com/sensu/katacoda-scenarios)**: Scenario content for the Katacoda+Docker sandbox (sunsetted at the end of March 2021) -- the three published scenarios (up-and-running, sandbox, and sensu-pagerduty) have been reproduced in the docs as guides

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

- **[Sensu Go](https://docs.sensu.io/sensu-go)**: Documentation for https://github.com/sensu/sensu-go and https://github.com/sensu/sensu-enterprise-go. This is our highest priority and most active content.
- [removed] **[Plugins](https://docs.sensu.io/plugins)**: Originally created as a companion to the [Sensu Plugins organization](https://github.com/sensu-plugins), these docs were ported over from http://sensu-plugins.io/ in mid-2018. The plugins docs were updated for Sensu Go in early 2021 and moved into the [plugins category](https://docs.sensu.io/sensu-go/latest/plugins/) in the Sensu Go docs.
- **[Sensu Core](https://docs.sensu.io/sensu-core)**: Documentation for https://github.com/sensu/sensu and related projects like https://github.com/sensu/sensu-omnibus. This project reached [EOL on December 31, 2019](https://github.com/sensu/sensu-docs/milestone/34).
- **[Uchiwa](https://docs.sensu.io/uchiwa)**: Documentation for https://github.com/sensu/uchiwa. This project reached [EOL on December 31, 2019](https://github.com/sensu/sensu-docs/milestone/34).
- **[Sensu Enterprise](https://docs.sensu.io/sensu-enterprise)**: Documentation for https://github.com/sensu/sensu-enterprise. This project reached [EOL on March 31, 2020](https://github.com/sensu/sensu-docs/milestone/34).
- **[Sensu Enterprise Dashboard](https://docs.sensu.io/sensu-enterprise-dashboard)**: Documentation for https://github.com/sensu/sensu-enterprise-dashboard. This project reached [EOL on March 31, 2020](https://github.com/sensu/sensu-docs/milestone/34).

Product names are defined in a few key locations: config.toml, static/stylesheets/homepage.css, static.json, footer.js. See [this PR](https://github.com/sensu/sensu-docs/pull/875) as a reference for creating new products or changing product names.

The [Platforms and distributions](https://docs.sensu.io/sensu-go/latest/platforms/) page lists the versions of RHEL/CentOS, Debian, Ubuntu, and Windows with supported commercial distributions. We add a note explaining that users can search [packagecloud](https://packagecloud.io/sensu/stable/) for supported commercial distributions for other platforms.

### Versions

Within each product, docs are versioned through 100% duplication, which means that for every version of each product, we have a folder containing all the docs.

Versioned products:

- Sensu Go (starts at 5.0)
- Sensu Core
- Sensu Enteprise (starts at 2.6)
- Sensu Enteprise Dashboard (starts at 2.9)

Non-versioned products:

- Uchiwa: Although the Uchiwa project is versioned, historically the docs have always lived at /uchiwa/1.0. 

The system of 100% duplication was designed for a release system with a relatively slow progression of minor versions. With the higher rate of minor version releases in Sensu Go, docs are published for only supported versions (current version + three previous minor versions.

#### Updates

Update the current version and all versions supported under the Sensu License (current version + three previous minor versions), plus any pre-release versions currently published on the docs site.

#### Add a version

Read [Add a docs version](https://github.com/sensu/sensu-docs/wiki/Release-related-docs-updates#add-a-docs-version) in this wiki for more information.

#### Latest

The docs project include a feature to serve the latest version of a given doc by substituting `latest` for the version number in the URL. For example docs.sensu.io/sensu-go/latest/guides always takes you to the latest version of that page. The version alert bar also works using this feature.

The latest redirect feature is configured in [static.json](https://github.com/sensu/sensu-docs/blob/master/static.json), which must be manually updated to list the latest version of each product to use in the redirect.

#### Version alert

The version alert bar appears if you're viewing a version other than the latest; selecting it takes you to the latest version of the page. It can be dismissed, but the dismissed state does not persist when navigating to other pages.

- Layout: https://github.com/sensu/sensu-docs/blob/master/layouts/partials/alertSection.html
- Javascript: https://github.com/sensu/sensu-docs/blob/master/layouts/partials/alert.html

#### Version dropdown

Users can switch versions using the dropdown. Because the version dropdown is available on every page, it can create broken links for pages that don't exist in previous versions.

- Layout: https://github.com/sensu/sensu-docs/blob/master/layouts/partials/productVersionDropdown.html

### Sections

Within a product and version, individual docs can live at the root level or within a section. Sections are surfaced in the sidebar. Sections require an `_index.md` file within the section directory.

Sensu Go sections:

- Sensu Go (top level)
- Release notes (top level)
- Get Started with Sensu (top level)
- Platforms and Distributions (top level)
- Commercial Features (top level)
- Supported Versions (top level)
- Observability Pipeline 
- Operations 
- Guides Index
- Sensuctl CLI 
- Web UI 
- API 
- Reference Index
- Plugins 
- Learn Sensu 

### Pages

Docs are written as markdown files with extension `.md`. See the [style guide](https://github.com/sensu/sensu-docs/wiki/Sensu-docs-style-guide).

## Redirects

To redirect a URL, use [static.json](https://github.com/sensu/sensu-docs/blob/master/static.json) to apply redirects using URL matching.

## Images and diagrams

Images are not versioned within the docs project. Images are stored at [`/static/images`](https://github.com/sensu/sensu-docs/tree/master/static/images).

If you need to create a versioned image, add the image file to a `/files` directory within the version directory ([example](https://github.com/sensu/sensu-docs/tree/master/content/sensu-go/5.12/files)).

### Image file naming

Use image names that briefly describe what the image shows. Use underscores (not hyphens) in file names.

For example:

```
namespace_switcher.png
```

### Image optimization and compression

To conserve space in the [Heroku slug](https://devcenter.heroku.com/articles/slug-compiler), use [ImageMagick](https://imagemagick.org/) to optimize and compress every GIF and PNG before you reference it in the docs.

Use these ImageMagick commands:

- For every still png image:
     `magick mogrify -layers 'optimize' <PNG_NAME>.png`
- For every animated gif image:
     `magick mogrify -layers 'optimize' -fuzz 3% <GIF_NAME>.gif`

In addition, when images appear only in archived docs version, move the images in that version to the `archived_version_images` directory, which is listed in the .slugignore file and therefore does not count toward the slug size.

### Image directory naming

Inside the `/static/images` director, store images within subdirectories for the product name and page name.

The product names are:
- `core`
- `enterprise`
- `enterprise_dashboard`
- `go`
- `uchiwa`

Name the page subdirectory after the page name in the URL.

For example, the subdirectory name for [View and manage resources in the web UI](https://docs.sensu.io/sensu-go/latest/web-ui/view-manage-resources/), whose page name in the URL is `view-manage-resources`, is `view_manage_resources`. The correct subdirectory structure for an image in [View and manage resources in the web UI](https://docs.sensu.io/sensu-go/latest/web-ui/view-manage-resources/) is `/static/images/go/view_manage_resources`.

### Reference images in text

To display an image in the text, add an image reference where you want the image to appear on the page.

If the image is saved in /static/images, use the following reference format:

```
{{< figure src="/images/go/bsm_module/create_service_670.gif" alt="Add a new business service with the web UI module" link="/images/go/bsm_module/create_service_670.gif" target="_blank" >}}
```

If the image is saved in a versioned /files directory, use the following reference format:

```
See the [example config file][1] for flags and defaults.

[1]: ../../files/agent.yml
```

If the image was created in Lucidchart, add the source link on the line immediately following the image reference:

```
<!-- Diagram source: https://www.lucidchart.com/documents/edit/475f950e-2770-4bf7-af73-57bc834cebdd -->
```

### Diagrams

The Sensu diagram template is available in [Lucidchart](https://www.lucidchart.com/invitations/accept/627f2b8d-0db6-4fc0-9c1a-ac8c76caf97d). Diagrams are clearest and smallest when uploaded as SVGs with transparent backgrounds, but images must be saved as PNGs so that docs can be converted to PDF for offline access (PDF does not display SVGs).

## Template

Refer to the [Sensu docs template](https://github.com/sensu/sensu-docs/blob/master/static/files/sensu-doc-template.md) and the [Templates section](https://github.com/sensu/sensu-docs/wiki/Sensu-docs-style-guide#templates) in the Sensu docs style guide for template guidelines and requirements.

## Audience

- [Docs user personas](https://docs.google.com/document/d/1bsELqsuywLmeGIvKEVe8aYemzMTrlmGto-2v9r8rpF4/edit)
- [Company strategy docs with personas](https://docs.google.com/document/d/1RR6KTO8KiQ8HkYovHsgaQXdm8qP_j-rxENsNp-ioIcY/edit?ts=5cedaca1#heading=h.wx5kozb9r3bs)
- "Model-based thinkers" (Reference: [YouTube](https://youtu.be/7iWUSetbaos))

### User research

- Google Analytics
- [Qualitative feedback spreadsheet](https://docs.google.com/spreadsheets/d/1fhTYke_fkesU7Ks_i8-jUnhbBu7ubqFtVnUyEZAsIpU/edit#gid=0)

## Search

The Sensu docs use [Algolia DocSearch](https://community.algolia.com/docsearch/) configured in the [footer_js partial](https://github.com/sensu/sensu-docs/blob/master/layouts/partials/footer_js.html). Log in at algolia.com with the Reliability team credentials stored in 1Password to see search analytics.

Search results should be scoped to the currently viewed product and version. Searches from the docs home page should be scoped to the latest version of all products.

## Sensu Go get started content

- **Katacoda+Docker monitoring event pipeline tutorial** (sunsetted)
  - Content: https://github.com/sensu/katacoda-scenarios/tree/master/sandbox
  - Content milestone: https://github.com/sensu/katacoda-scenarios/milestone/1
  - Source: https://github.com/sensu/sandbox/tree/master/sensu-go-docker
  - Source enhancement ideas: https://github.com/sensu/sandbox/issues/58
- **Vagrant monitoring event pipeline**
  - Content: https://docs.sensu.io/sensu-go/latest/learn/sandbox/
  - Source: https://github.com/sensu/sandbox/tree/master/sensu-go
- **Kubernetes+Sample app container and application monitoring**
  - Source: https://github.com/sensu/sensu-kube-demo
- **Sensu+Prometheus metrics**
  - Content: https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/prometheus-metrics/#install-and-configure-prometheus
  - Source: https://docs.sensu.io/sensu-go/latest/files/up_or_down_dashboard.json
- **Live demo**
  - Content: https://docs.sensu.io/sensu-go/latest/learn/demo/
  - Source: https://github.com/sensu/monitoring-caviar

## About Sensu

### Sensu Go source code

See the [Sensupedia](https://github.com/sensu/sensu-docs/wiki/Sensu-Go-source-code-map) for source code references for future automation.

### Sensu Go product dimensions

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

## Design ideas

### Tabs
Include tabs along the bottom of the header. When selected, the tabs should cause a unique sidebar to display.
Individual pages should be assigned to a tab using a frontmatter attribute. Implementation of tabs should not require changes to page URLs.

Design reference: https://developers.nest.com/guides/get-started (Get Started, API Guides, Account Management, Samples tabs)

### Sensuctl docs design
A slot-machine style command builder that produces docs for different combinations.

### Reference docs design:
An expandable, contractable config template with built in docs, possibly using the data used for the dashboard form generator.

Design references:

- https://developers.nest.com/documentation/api-reference
- https://fuschia-stretch.glitch.me/

### API docs
API docs should be re-organized by task, expanded to include attribute details, expanded to include guides to get started and accomplish common tasks, and integrated with automated testing.

References:

- https://themes.gohugo.io/docuapi/

## Branding

- [Sensu <3s docs sticker files](https://drive.google.com/drive/folders/17rTlBNQu4uj2po1Bo5kxzIPp35EVnb_A)

## History

The Sensu docs were originally part of the sensu/website project. They moved to a standalone Hugo site and launched in March 2018.
