# Site metadata

The following fields in `src/_data.json` control site metadata, such as the site name and url.

## `site`

**Type:** `string`

The name of your site. It is displayed in the site header and browser title tabs.

## `description`

**Type:** `string`

A short description of your site. This is indexed by search engines and displayed in search result listings.

## `icon`

**Type:** `string` (relative path)

The path to the site's favicon. SVG is recommended since it scales to any size. The favicon plugin will generate .ico and apple-touch-icon.png variants automatically.

## `lang`

**Type:** `string`

The primary language of the site as a BCP 47 language tag. Used in the `<html lang="">` attribute. Examples: `"en"`, `"fr"`, `"ja"`, `"zh-TW"`.

## `mobile_menu`

**Type:** `boolean`

Enables a hamburger-style mobile navigation menu on small screens. Recommended if you have many [custom pages](Custom-pages).

When disabled, the site's navigation links are displayed inline in the header on all viewports. When enabled, the links are hidden behind a hamburger menu button on small viewports.

## `metas`

**Type:** object

Controls SEO and social metadata via Lume's [metas plugin](https://lume.land/plugins/metas/). The `site`, `description`, `icon`, and `lang` fields are populated automatically from the values above (`"=site"` etc.) and don't need to be changed.

Fields you may want to add:

| Field | Description |
|---|---|
| `twitter` | Your Twitter/X handle including `@`, for Twitter card attribution |
| `fediverse` | Your Fediverse handle, e.g. `@user@instance.social` |
| `generator` | Set to `false` to remove the Lume generator `<meta>` tag |