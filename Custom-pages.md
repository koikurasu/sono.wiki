# Custom pages

Soño supports creating and managing custom content pages, such as an "About" or "Contact" page, alongside your main image gallery. Pages can be added and modified through LumeCMS by running `deno task serve` then visiting [http://localhost:3000/admin/collection/pages](http://localhost:3000/admin/collection/pages) in your browser, or by editing the files in the `src/pages/` directory in a text editor. LumeCMS provides a live preview and a visual Markdown editor.

## Directory structure

Custom pages that are configured for editing through LumeCMS are stored as Markdown files inside the `src/pages/` directory:

```text
src/
└── pages/
    ├── _data.yml      # Folder-wide defaults
    └── about.md       # Individual page (e.g. /about/)
```

## Adding new pages

To create a new page editable through LumeCMS, create a new Markdown file in the `src/pages/` directory. By default this page will be accessible through the header's navigation menu.

Custom pages can also be created in the `src/` folder. Pages can use any templating engine supported by Lume. By default [src/pages/_data.yml](#folder-configuration-_datayml) is configured to use Markdown and Vento.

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
templateEngine:
  - vto
  - md
```

* **`menu: true`**: Automatically add the page to the navigation menu in the header.
* **`templateEngine`**: Configures which templating enginge is used to process the page files. The default `[vto, md]` allows the use of Vento variables or includes inside Markdown files.

Most users will not need to modify these settings.

## Adding a form

Soño styles standard HTML form elements, so forms can be added without needing any CSS classes. The following is an example contact form you can add to a custom page:

```html
<form action="YOUR_BACKEND_ENDPOINT" method="post">
  <div>
    <label for="contact-name">Name</label>
    <input type="text" id="contact-name" name="name" placeholder="Jane Doe" required />
  </div>

  <div>
    <label for="contact-email">Email Address</label>
    <input type="email" id="contact-email" name="email" placeholder="jane.doe@example.com" required />
  </div>

  <div>
    <label for="contact-subject">Inquiry Type</label>
    <select id="contact-subject" name="subject" required>
      <option value="" disabled selected>Select an option...</option>
      <option value="general">General Question</option>
      <option value="licensing">Image Licensing</option>
      <option value="commission">Commission</option>
      <option value="other">Other Inquiry</option>
    </select>
  </div>

  <div>
    <label for="contact-message">Message</label>
    <textarea id="contact-message" name="message" rows="6" placeholder="Write your message here..." required></textarea>
  </div>

  <button type="submit">Send Message</button>
</form>
```

Remember to update the `action` attribute to point to your backend endpoint (provided by a third party or your hosting provider, e.g. Netlify Forms, Formspree, etc.).
