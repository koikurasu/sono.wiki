# Soño wiki

Documentation for the [Soño](https://github.com/koikurasu/sono) Lume theme. For a quick overview of features and gallery styles, see the [demo site](https://koikurasu.github.io/sono/about/).

## Configuration

Soño has four main elements that can be configured:

### `src/_data.json`

Site metadata, gallery layout, and image processing settings. Edit it using LumeCMS by running `deno task serve` then opening [http://localhost:3000/admin/document/settings/edit](http://localhost:3000/admin/document/settings/edit) in your browser, or edit the file directly in a text editor. The LumeCMS interface provides short descriptions of each field; the following pages provide more exhaustive explanations of the fields.

- [Site metadata](Site-metadata): Website name, favicon, base url, social media handles, and other metadata.
- [Gallery layouts](Gallery-layouts): Layout and display options for the gallery.
- [Image processing](Image-processing): Thumbnail and lightbox image processing settings.

### `src/_data/images.ods`

The spreadsheet that controls the gallery images and metadata.

- [Spreadsheet reference](Spreadsheet-reference): Reserved columns, custom metadata columns, multi-value syntax, date formats

### Custom pages

Extra pages beyond the index page, such as an "About" or "Contact" page.

- [Custom pages](Custom-pages): How to create and manage custom non-gallery pages.
- [Multiple galleries](Multiple-galleries): How to create and manage multiple galleries using the `query` parameter.

### SCSS variables

Customize the theme's visual appearance.

- [Variable reference](Styling): The variables in `src/_includes/sass/_gallery_variables.scss` and `src/_includes/sass/_theme_variables.scss` that control visual aspects of the theme not covered by `src/_data.json`, such as gallery spacing, image hover effects, colors, and typography.

## Troubleshooting

See [Troubleshooting](Troubleshooting) for common issues and solutions when using the theme.
