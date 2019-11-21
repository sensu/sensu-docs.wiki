# Sensu docs wiki

Welcome! This wiki is a resource for maintainers of the Sensu docs.

- [Contributing](https://github.com/sensu/sensu-docs/blob/master/CONTRIBUTING.md)
- [Style guide](https://github.com/sensu/sensu-docs/wiki/Sensu-docs-style-guide)
- [Organization](#organization)
- [Redirects](#redirects)
- [Images](#images)
- [Template](#template)
- [Audience](#audience)
- [Search](#search)
- [Images and diagrams](#images-and-diagrams)
- [Create an offline PDF copy of docs](#create-an-offline-pdf-copy-of-docs)
- [Update the Supported Versions page](#update-the-supported-versions-page)
- [Archive docs versions](#archive-docs-versions)
- [Issue cleanup](#issue-cleanup)
- [Sensu Go getting started content](#sensu-go-getting-started-content)
- [About Sensu](#about-sensu)
- [Design ideas](#design-ideas)
- [Branding](#branding)
- [History](#history)

## Overview

Sensu docs live primarily at docs.sensu.io, but they also include information stored elsewhere:

* **docs.sensu.io**: Sensu docs
* **[bonsai.sensu.io](http://bonsai.sensu.io)**: Asset docs  and Bonsai instructions
* **[grafana-sensu-go-datasource](https://github.com/sensu/grafana-sensu-go-datasource)** README
* **[sensu-go-plugin](https://github.com/sensu/sensu-go-plugin)**: Sensu Go plugin skeleton
* **[sensu/examples](https://github.com/sensu/examples)**: Repo of config examples and usage patterns for Sensu Go
* **[sensu/sandbox](https://github.com/sensu/sandbox)**: Source code for the [Vagrant-based sandbox](https://github.com/sensu/sandbox/tree/master/sensu-go) and the [Katacoda+Docker sandbox](https://github.com/sensu/sandbox/blob/master/sensu-go-docker)
* **[sensu-kube-demo](https://github.com/sensu/sensu-kube-demo)**: Source code for the [K8s tutorial](https://docs.sensu.io/sensu-go/latest/getting-started/sample-app/)
* **[sensu/katacoda-scenarios](https://github.com/sensu/katacoda-scenarios)**: Scenario content for the [Katacoda+Docker sandbox](https://docs.sensu.io/sensu-go/latest/getting-started/tutorial/)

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
- **[Plugins](https://docs.sensu.io/plugins)**: Originally created as a companion to the [Sensu Plugins organization](https://github.com/sensu-plugins), these docs were ported over from http://sensu-plugins.io/ in mid-2018 and haven't been updated much since. They need to be updated to include Sensu Go and re-organized to be a helpful guide for people creating and maintaining Sensu plugins overall (in the Sensu Plugins org, through Bonsai, and otherwise).
- **[Sensu Core](https://docs.sensu.io/sensu-core)**: Documentation for https://github.com/sensu/sensu and related projects like https://github.com/sensu/sensu-omnibus. This project is reaching [EOL on December 31, 2019](https://github.com/sensu/sensu-docs/milestone/34).
- **[Uchiwa](https://docs.sensu.io/uchiwa)**: Documentation for https://github.com/sensu/uchiwa. This project is reaching [EOL on December 31, 2019](https://github.com/sensu/sensu-docs/milestone/34).
- **[Sensu Enterprise](https://docs.sensu.io/sensu-enterprise)**: Documentation for https://github.com/sensu/sensu-enterprise. This project is reaching [EOL on March 31, 2020](https://github.com/sensu/sensu-docs/milestone/34).
- **[Sensu Enterprise Dashboard](https://docs.sensu.io/sensu-enterprise-dashboard)**: Documentation for https://github.com/sensu/sensu-enterprise-dashboard. This project is reaching [EOL on March 31, 2020](https://github.com/sensu/sensu-docs/milestone/34).

Product names are defined in a few key locations: config.toml, static/stylesheets/homepage.css, static.json, footer.js. See [this PR](https://github.com/sensu/sensu-docs/pull/875) as a reference for creating new products or changing product names.

### Versions

Within each product, docs are versioned through 100% duplication, which means that for every version of each product, we have a folder containing all the docs.

Versioned products:

- Sensu Go (starts at 5.0)
- Sensu Core
- Sensu Enteprise (starts at 2.6)
- Sensu Enteprise Dashboard (starts at 2.9)

Non-versioned products:

- Uchiwa: Although the Uchiwa project is versioned, historically the docs have always lived at /uchiwa/1.0. 
- Plugins: Since this content isn't tied to a single codebase, all plugins content lives at /plugins/1.0.

The system of 100% duplication was designed for a release system with a relatively slow progression of minor versions. With the higher rate of minor version releases in Sensu Go, we're working on a way to reduce the overall content surface area by deprecating outdated versions of the docs. (See [Trello](https://trello.com/c/kLtujuAU/120-deprecate-old-docs-version) and https://github.com/sensu/sensu-docs/issues/1647.) It might also be prudent to consider changing to a partially-versioned system or a deploy-a-branch pattern using a tool like Netlify ([reference](https://github.com/istio/istio.io#creating-the-release-branch)).

#### Which versions do I need to update?

- For usability and consistency updates, at a minimum, update the current version and any pre-releases versions. Bonus points for updating all versions supported under the Sensu License (current version + three previous minor versions).
- For undocumented features, update all versions.
- For important security-related updates, update all versions.

Remember: find-and-replace is your friend!

#### How do I add a version?

See [this wiki page](https://github.com/sensu/sensu-docs/wiki/Adding-a-version).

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

Within a product and version, individual docs can live at the root level or within a section. Sections are surfaced in the sidebar. Sections include a homepage with an automatically generated list of pages. For example: https://docs.sensu.io/sensu-core/1.8/api. Sections require an `_index.md` file within the section directory ([example](https://github.com/sensu/sensu-docs/blob/master/content/sensu-go/5.12/guides/_index.md)).

Sensu Go sections:

* Landing Page (top level)
* Release notes (top level)
* Getting Started
* Installation
* Guides
* Dashboard
* API
* Sensuctl
* Reference

### Pages

Docs are written as markdown files with extension `.md`. See the [style guide](https://github.com/sensu/sensu-docs/wiki/Sensu-docs-style-guide).

## Redirects

To redirect a URL, use Hugo's [aliases frontmatter attribute](https://gohugo.io/content-management/urls/#aliases).
You can also use [static.json](https://github.com/sensu/sensu-docs/blob/master/static.json) to apply redirects using URL matching.

## Images and diagrams

Images are not versioned within the docs project. Images live at [`/static/images`](https://github.com/sensu/sensu-docs/tree/master/static/images).

Files have the option to be versioned or not. To create a versioned file, add the file to a `/files` directory within the version directory ([example](https://github.com/sensu/sensu-docs/tree/master/content/sensu-go/5.12/files)). To create a not versioned file, add the file to [`/static/files`](https://github.com/sensu/sensu-docs/tree/master/static/files).

```
# Reference an image in /static/images
<div style="text-align:center">
<img alt="Sensu Clustered Architecture" title="Clustered Sensu Go Backend with Embedded etcd." src="/images/clustered_architecture.svg" width="800 px">
</div>
<!-- Diagram source: https://www.lucidchart.com/documents/edit/475f950e-2770-4bf7-af73-57bc834cebdd -->

# Reference a file in a versioned /files directory
See the [example config file](../../files/agent.yml) for flags and defaults.
```

### Diagrams

The Sensu diagram template lives in [Lucidchart](https://www.lucidchart.com/invitations/accept/627f2b8d-0db6-4fc0-9c1a-ac8c76caf97d). Diagrams are clearest and smallest when uploaded as SVGs with transparent backgrounds; screenshots and diagrams using non-SVG logos are best uploaded as PNGs.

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

## Create an offline PDF copy of docs

Follow these steps to create an offline PDF copy of a version of the docs:

1. Clone a local copy of the docs repo, /sensu-docs.
2. Run a local hugo server with offline layouts:

```
yarn
yarn run server --layoutDir=offline
```

3. Delete the `versions.md` file from your local copy of the docs version you want to PDF.
4. Navigate to http://localhost:1313/ and select the product and version you want to PDF. Copy the local URL.
5. Open Acrobat and navigate to *File* → *Create* → *PDF from Web Page* to open the *Create PDF from Web Page* window.
6. Paste the local URL in the *URL:* field.
7. Click **Capture Multiple Levels** and select the following **Settings** options:

- Leave **Get only ... level(s)** selected and change the number of levels to *10*.
- Select **Stay on same path** and **Stay on same server**.

8. Click the **Settings...** button to open the *Web Page Conversion Settings* window. Make sure the *File type* is **HTML**. Under *PDF Settings*, select only **Create bookmarks**.
9. In the *Web Page Conversion Settings* window, click **OK**.
10. In the *Create PDF from Web Page* window, click **Create**.
11. When the PDF is generated, save the file with this naming convention: `sensu-go-5-12_sensu-docs`
12. Save the PDF in Sensu's Amazon S3 account in the `sensu-docs` bucket, inside the `pdfs` folder.

## Update the Supported Versions page

Update the supported versions page (versions.md) each time we release a version of Sensu Go. The required updates depend on whether the release is a new minor version or a patch release:
- If the release is a new minor version (with a new version of documentation):
   - Create an offline PDF of the new docs version.
   - Add a row in the versions.md table for the new minor version.
   - Update the link to the release notes and the offline PDF copy in AWS.
   - Mark the fourth previous version as "Not supported" in the versions.md table. For example, if you add version 5.15, mark version 5.12 as "Not supported."
- If the release is a patch release (e.g., 5.x.x with no new version of documentation):
   - Add a row in the versions.md table for the new release.
   - Update the link to the release notes for the new version. Use the link for the offline PDF copy in AWS as for the last minor version. For example, the 5.14.2 release should link to the same offline PDF copy as 5.14.1 and 5.14.0.

## Archive docs versions

Remove docs that are more than three minor versions old from the docs.sensu.io website. Here's how to remove the archived version of the docs from docs.sensu.io:

1. Create the archived and product directory. Run:

   `mkdir -p archived/sensu-go`

2. Use git to move the target version into the archive:

   `git mv content/sensu-go/5.0/ archived/sensu-go/`

3. Edit config.toml to remove the version being archived:

   `vi config.toml`

4. Commit changes to the sensu-docs repo and create a pull request.

### Create offline PDF of an archived version

1. Clone a local copy of the docs repo, /sensu-docs.
2. Symlink the archived version into the live site content for local server usage.

   a. Change working directory to the product root:
   
   `cd content/sensu-go`
   
   b. Create a relative symlink to the archived doc content:
   
   `ln -sfv ../../archived/sensu-go/5.0`

3. Run `yarn` and `yarn run server --layoutDir=offline`
4. Open `http://localhost:1313/sensu-go/5.0/` and create the offline PDF.

## Issue cleanup

Before starting issue cleanup (when you expect to close or update issues in bulk), run the following command in the #reliability Slack channel to pause alerts:

`/github unsubscribe sensu/sensu-docs`

When finished, restart with:

`/github subscribe sensu/sensu-docs`

## Sensu Go getting started content

- **Katacoda+Docker monitoring-event-pipeline tutorial**
  - Tutorial: https://docs.sensu.io/sensu-go/latest/getting-started/tutorial
  - Content: https://github.com/sensu/katacoda-scenarios/tree/master/sandbox
  - Content milestone: https://github.com/sensu/katacoda-scenarios/milestone/1
  - Source: https://github.com/sensu/sandbox/tree/master/sensu-go-docker
  - Source enhancement ideas: https://github.com/sensu/sandbox/issues/58
- **Vagrant monitoring-event-pipeline tutorial**
  - Content: https://docs.sensu.io/sensu-go/latest/getting-started/learn-sensu
  - Source: https://github.com/sensu/sandbox/tree/master/sensu-go
- **Kubernetes+Sample app container-and-application-monitoring tutorial**
  - Content: https://docs.sensu.io/sensu-go/latest/getting-started/sample-app
  - Source: https://github.com/sensu/sensu-kube-demo
- **Sensu+Prometheus metrics tutorial**
  - Content: https://docs.sensu.io/sensu-go/latest/getting-started/prometheus-metrics
  - Source: https://docs.sensu.io/sensu-go/latest/files/up_or_down_dashboard.json
- **Live demo**
  - Content: https://docs.sensu.io/sensu-go/latest/getting-started/demo
  - Source: https://github.com/sensu/monitoring-caviar

The Sensu monitoring-event-pipeline workflow can be summarized as follows:

1. Create events using the events API
2. Handle API-created events
3. Add an agent and create a check to collect metrics

See the [Katacoda wiki page](https://github.com/sensu/reliability/wiki/Katacoda).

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

### Third column for table of contents
Make the center column more narrow to support a right-side column for a fixed table of contents
The table of contents should be a fixed element that persists on scroll.
As I scroll through the page, the table of contents highlights the line representing the currently viewed section.
Ideally we would have the option for autogenerated or custom table of contents, configured via a frontmatter attribute.

Design references:

- https://docs.mesosphere.com/1.13/storage/mount-disk-resources/
- https://docs.microsoft.com/en-us/azure/virtual-machines/linux/tutorial-virtual-network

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
