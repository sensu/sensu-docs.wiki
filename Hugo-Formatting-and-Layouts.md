### Adding Content
Pages are stored in the `/content/` folder. Generally you will have a folder inside `/content/` which is called a section. We've organized each project (Sensu Core, Uchiwa, etc) into a section. Each section can have its own attributes called "front matter". You can set defaults for a section's front matter in the `/archetypes/` folder. Each project also requires configuration in the `/config.toml` file, an example is detailed [here](#variables-and-accessing-front-matter). We will talk about all of these shortly.

#### Creating a Section
This will create a folder for us in `/content/`
```
hugo new sensu-core
```

### Adding Versions

1. Create a copy of the latest version directory (ex: `content/sensu-core/1.3`) and rename it with the new version number (ex: `content/sensu-core/2.0`).
2. Update the necessary frontmatter by find-and-replacing within your new directory for the following:
  - `version: "x.x"` (one change per page)
  - `product-name-x.x:` (one change per page)
  - `content/product-name/x.x` (one change per sub-directory index page)
  - `menu: "product-name-x.x"` (one change per top-level page)
3. Clean up scattered mentions of version numbers using the following find-and-replace patterns. The goal should be to have no lingering instances of `x.x` outside the release notes.
  - `x.x.x/`
  - `x.x.x_`
  - `version x.x,`
  - `-x.x.x-`
  - `x.x ` (with trailing space)
  - `Read the Sensu Go x.x.x release notes`
  - `x.x/files`
3. In [config.toml](https://github.com/sensu/sensu-docs/blob/master/config.toml), list the new version (and applicable platforms) under the product parameters. For example: add `"2.0" = ["Ubuntu/Debian", "RHEL/CentOS"]` under `[params.products.sensu_core.versions]`.
4. After merging the PR to create the new version, go through open PRs and select the "update branch" button on each one. This ensures that existing pull requests are able to update new versions. Contributors will need to delete their local branch and re-fetch the branch from GitHub.
5. When you're ready to promote the new version as the latest version:
  - Update the version number for the latest parameter (ex: `latest = "2.0"`) in [config.toml](https://github.com/sensu/sensu-docs/blob/master/config.toml), [static.json](https://github.com/sensu/sensu-docs/blob/master/static.json), and the changelog page.
  - Update the Algolia search version in https://github.com/sensu/sensu-docs/blob/master/themes/hugo-material-docs/layouts/partials/footer_js.html#L95

### Understanding Front Matter
Front matter is the page-level attributes that are defined in yaml at the top of each page of Markdown. You can define default front matter with archetypes, detailed in the next section. For now, I'll explain the current front matter we are using.
```
---
title: "Sensu Aggregates API"
description: "Sensu Aggregates API reference documentation."
product: "Sensu Core"
version: "1.0"
weight: 5
next: "../checks"
previous: "../clients"
menu:
  sensu-core-1.0:
    parent: api
---
```

- Title: Mandatory. Displayed at the top of the window, in the sidebar, and as the top-most header for the page.
- Description: Optional. A description of the page. Currently not being used on the site.
- Weight: Mandatory. For ordering pages in menus and lists.
- Next: Optional. A relative link to the next file in the reading order, gets used in the footer.
- Previous: Optional. A relative link to the previous file in the reading order, gets used in the footer.
- Menu: Mandatory. The menu context the page belongs to. Currently made of the project name and version. This will likely change.
  - parent: this is a folder in the `1.0` directory that contains the file.
- Version: Optional. Only special pages will not have a version, these will likely be landing pages or pages not associated with a project.
- Product: Project that the page belongs to in a readable fashion. `.Section` gives this as well, so this field could potentially be deprecated.

Some of these attributes, such as version, are only needed because Hugo currently doesn't have a way of understanding a sub-section. As explained earlier, a section is the first level folder inside `/content/`. Any subsequent folders keep that folder name as their `.Section`. This means that `/sensu-core/1.0/examplePage.md` does not know that it's contained within the `1.0` folder without some parsing of it's location. For the time being it's easier to assign a front matter attribute and track it that way.

#### Setting Archetype
In the `/archetypes/` folder, name the file after the section it will be used for, not forgetting the `.md` extension.

Here's an example of pre-defined front matter for any content that will be created for Sensu Core.
```
---
title: "{{ replace .TranslationBaseName "-" " " | title }}"
date: {{ .Date }}
description: ""
weight: 10
menu: "sensu-core"
version: "1.0"
product: "Sensu Core"
---
```

Note: Date is mandatory when using archetypes.

#### Creating Pages
Now you can run:
```
hugo new sensu-core/getting-started.md
```
It will generate a new `.md` file in `/content/sensu-core/` with your pre-defined front matter at the top of the file.

#### Sub-Sections
While you can create sub-sections for versions or related sub-topics through the hugo new command, keep in mind the page's "section" attribute will remain that of it's parent.

#### Landing Pages
You can have an `index.html` page for each section or sub-section you've defined. While not mandatory it can create smoother user navigation.

### Overriding the Theme
Pre-built themes have limitations. However, Hugo makes it easy to override them. You should never edit any content in the `/themes/` folder. If you wish to alter things, you may copy the corresponding files to the `/layouts/`, `/layouts/_default/`, or `/layouts/partials/` folders respectively.

The main index page for the site is `/layouts/index.html/`.

The `/layouts/_default/` directory contains `single.html` which is used as the main template for the site. We've also defined indexes for section and sub-section landing pages here.

The `/layouts/partials/` directory contains small `.html` files which are components used in the other larger templates. There are things such as the header, dropdown menus, and footers here.

### Variables and Accessing Front Matter
View the full list [here.](https://gohugo.io/variables/)

To be used with Go's templating.

A page's front matter can be accessed through the `.Params` variable.

You can also set global site variables inside the `config.toml`. Here's an example of global variables for a project:
```
[params.products.sensu_core]
    identifier = "sensu-core"
    name = "Sensu Core"
    description = "Sensu helps monitoring and does some cool things. It's neato!"
    weight = 1
    latest = "1.0"
    [params.products.sensu_core.versions]
        "1.0" = ["Ubuntu/Debian", "RHEL/CentOS"]
        "0.29" = []
```

You can gain access to all the products with `.Site.Params.Products`. You can access a product's attributes like: ` .Site.Params.sensu-core.description`.