# Styling

The theme's visual appearance and color schemes are controlled via SASS and native CSS variables. Styling configurations are declared inside two files:

- `src/_includes/sass/_gallery_variables.scss`: Controls layout sizes, spacing, and image hover effects.
- `src/_includes/sass/_theme_variables.scss`: Controls colors and typography.

## Gallery variables

The following variables in `src/_includes/sass/_gallery_variables.scss` control the gallery container spacing, image border curves, flex layout spacing, and transitions.

### `$gallery-row-gap`

**Type:** dimension (px, rem, etc.)

The vertical gap between rows of thumbnails.

### `$gallery-column-gap`

**Type:** dimension

The horizontal gap between columns of thumbnails. Has no effect in `masonry-css` layouts, where column widths are created using CSS columns and depend on the user's viewport width.

### `$gallery-width`

**Type:** dimension

The width of the image gallery container on desktop screens. Recommended to use `vw` units (e.g. `90vw`).

### `$gallery-width-mobile`

**Type:** dimension

The width of the outer gallery container on mobile screens. Recommended to use `vw` units.

### `$gallery-mobile-breakpoint`

**Type:** dimension

The screen width threshold at which mobile layout rules and mobile padding variables take effect.

### `$gallery-padding`

**Type:** dimension

The inner padding gap surrounding the gallery container on desktop screens.

### `$gallery-padding-mobile`

**Type:** dimension

The inner padding gap surrounding the gallery container on mobile screens.

### `$gallery-image-border-radius`

**Type:** dimension

The border radius applied to thumbnail images. Customize this value to round thumbnail corners (e.g. `8px` or `20px`).

### `$gallery-justify-content`

**Type:** string
**Only applies to:** `gallery_style: "fixed-height"`

The horizontal alignment of the gallery row when using the `fixed-height` style. Accepts any valid CSS flexbox `justify-content` value, such as `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, or `space-evenly`.

## Hover transitions and filters

The following SASS variables control how images behave when hovered on desktop devices.

### `$gallery-hover-scale`

**Type:** number

The scale factor applied to the image on hover (e.g. `1.03` enlarges the thumbnail by 3%). Set to `1` to disable scaling.

### `$gallery-image-opacity`

**Type:** number (0 to 1)

The opacity of gallery images in their default state.

### `$gallery-hover-image-opacity`

**Type:** number (0 to 1)

The opacity of gallery images on hover.

### `$gallery-image-filter`

**Type:** string

The [CSS filter](https://www.w3schools.com/cssref/css3_pr_filter.php) applied to thumbnails in their default state. Accepts any CSS filter functions (e.g. `grayscale(100%)` or `brightness(90%)`).

### `$gallery-hover-image-filter`

**Type:** string

The CSS filter applied to thumbnails on hover.

Examples of filter combinations:

- **Grayscale to color:**
  - `$gallery-image-filter: grayscale(100%)`
  - `$gallery-hover-image-filter: grayscale(0%)`
- **Normal to high contrast/brightness:**
  - `$gallery-image-filter: contrast(100%) brightness(100%)`
  - `$gallery-hover-image-filter: contrast(120%) brightness(110%)`

Filter functions should be present in both `$gallery-image-filter` and `$gallery-hover-image-filter` in order for the filter transition to work properly.

### `$gallery-hover-transition-duration`

**Type:** duration

The duration of the transition animation when hovering over thumbnails.

### `$gallery-hover-transition-easing`

**Type:** string

The CSS transition timing function used for the hover animation.

## Global theme variables

The `src/_includes/sass/_theme_variables.scss` file defines global typography and color variables.

### `$page-max-width`

**Type:** dimension

The maximum width of standard text pages, such as the About page.

### `$page-bg`

**Type:** color (CSS function or value)

The dynamic background color for the page. Renders white (`#ffffff`) in light mode and dark gray (`#111111`) in dark mode using `light-dark()`.

### `$page-text`

**Type:** color

The dynamic text color. Renders dark gray (`#333333`) in light mode and light gray (`#e4e4e4`) in dark mode.

### `$link-color`

**Type:** color

The link color. Defaults to reading the `--page-text` CSS variable.

### `$font-family-base`

**Type:** font family

The font. Ships with `"Aspekta Variable"`.

## Custom fonts

To use a custom font family in your gallery:

1. **Upload the font file:** Save your custom font files (preferably in WOFF2 format) to `src/assets/fonts/`.
2. **Define the `@font-face`:** Open `src/_includes/sass/_fonts.scss` and update or add the `@font-face` declaration to point to your new file:

```scss
@font-face {
  font-family: "My Custom Font";
  font-weight: 100 900;
  font-display: swap;
  font-style: normal;
  src: url("/assets/fonts/MyCustomFont.woff2") format("woff2");
}
```

3. **Configure the theme variables:** Open `src/_includes/sass/_theme_variables.scss` and update the `$font-family-base` variable to use your new font family name:

```scss
$font-family-base: ("My Custom Font", system-ui, sans-serif) !default;
```
