# Custom Pages

Soño supports creating and managing custom content pages, such as an "About" or "Contact" page, alongside your main image gallery. Pages can be added and modified through LumeCMS by running `deno task serve` then visiting [http://localhost:3000/admin/collection/pages](http://localhost:3000/admin/collection/pages) in your browser, or by editing the files in the `src/pages/` directory in a text editor. LumeCMS provides a live preview and a visual Markdown editor.

## Directory structure

All custom pages are stored as Markdown files inside the `src/pages/` directory:

```text
src/
└── pages/
    ├── _data.yml      # Folder-wide defaults
    └── about.md       # Individual page (e.g. /about/)
```

## Adding new pages

Create a new file in the `src/pages/` directory. By default this page will be accessible through the header's navigation menu.

Pages can use any templating engine supported by Lume. By default [src/pages/_data.yml](#folder-configuration-_datayml) is configured to use Markdown and Vento.

### Front matter attributes

Each individual custom page supports controlling information about the page by adding attributes to the front matter. See Lume's [page data documentation](https://lume.land/docs/creating-pages/page-data/) for more information. The most common attributes are:

```markdown
---
title: About
url: /about/
description: Learn more about this gallery and the artist.
---
```

* **`title`**: The display name of the page. This is used as the link text in the header menu and the title in the browser tab.
* **`url`**: The destination URL path where the compiled static page is published (e.g. `/about/` or `/contact/`). If left blank, the URL will be `/pages/{filename}/`.
* **`description`**: An optional description of the page, used for `<meta name="description">` search engine tags. If left blank it inherits the description from `src/_data.json`.

## Folder configuration (`_data.yml`)

The `src/pages/_data.yml` file defines directory-wide front matter defaults that automatically apply to every page created inside the folder:

```yaml
menu: true
layout: layouts/base.vto
templateEngine:
  - vto
  - md
```

* **`menu: true`**: Automatically add the page to the navigation menu in the header.
* **`layout: layouts/base.vto`**: Sets the default layout template for rendering custom pages.
* **`templateEngine`**: Configures which templating enginge is used to process the page files. The default `[vto, md]` allows the use of Vento variables or includes inside Markdown files.

Most users will not need to modify these settings.
