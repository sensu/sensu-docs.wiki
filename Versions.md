The Sensu Go, Sensu Core, and Sensu Enterprise, and Sensu Enterprise Dashboard docs are 100% duplicated for every minor version.

### Objectives

- Users can find accurate documentation for their Sensu version.

### Alert bar

### Version dropdown

### Adding a new version

Minor releases of Sensu Go, Sensu Core, and Sensu Enterprise, and Sensu Enterprise Dashboard require you to create a new copy of the docs, update the frontmatter, and update the site config.

1. Create a copy of the latest version directory (ex: `content/sensu-core/1.3`) and rename it with the new version number (ex: `content/sensu-core/2.0`).
2. Update the necessary frontmatter by find-and-replacing within your new directory for the following:
  - `version: "x.x"` (one change per page)
  - `product-name-x.x:` (one change per page)
  - `content/product-name/x.x` (one change per sub-directory index page)
  - `menu: "product-name-x.x"` (one change per top-level page)
> Available prouduct names: `sensu-go`, `sensu-core`, `sensu-enterprise`, `sensu-enterprise-dashboard`.
3. [**Sensu Go only**] Update version numbers in the installation docs. Within the `content/product-name/x.x/installation` directory, find-and-replace the prior version number with the new version number in the format `x.x.x`.
3. In [config.toml](https://github.com/sensu/sensu-docs/blob/master/config.toml), list the new version (and applicable platforms) under the product parameters. For example: add:
```
    [[params.products.sensu_go.versions]]
    version = "5.12"
    platforms = []
```
under:
```
  [params.products.sensu_go]
    identifier = "sensu-go"
    name = "Sensu Go"
    description = "The next-generation monitoring event pipeline"
    weight = 1
    latest = "5.11"
```
4. After merging the PR to create the new version, go through open PRs and select the "update branch" button on each one. This ensures that existing pull requests are able to update new versions. Contributors will need to delete their local branch and re-fetch the branch from GitHub.
5. When you're ready to promote the new version as the latest version:
  - Update the version number for the latest parameter (ex: `latest = "2.0"`) in [config.toml](https://github.com/sensu/sensu-docs/blob/master/config.toml), [static.json](https://github.com/sensu/sensu-docs/blob/master/static.json), and the changelog page.
  - Update the Algolia search version in https://github.com/sensu/sensu-docs/blob/master/layouts/partials/footer_js.html
  - [**Sensu Go only**] Update the installation guide with the new build ID. The build ID is a four-digit number used in the Windows package links (for example: `4888` for v5.11.0); you can find the build ID in the release checklist.

### Images and files
