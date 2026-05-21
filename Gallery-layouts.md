# Gallery Layouts

The following fields in `src/_data.json` control how the gallery looks through layout and thumbnail cropping options.

## `gallery_style`

**Type:** `"fixed-height"` | `"grid"` | `"masonry-css"` | `"masonry-js"`

Controls how thumbnails are arranged. Example screenshots of the different layout types and how they interact with `image_fit` are available on the [demo site](https://koikurasu.github.io/sono/about/).

| Value | Layout | JavaScript required |
|---|---|---|
| `fixed-height` | All thumbnails share a fixed height; widths vary by aspect ratio. Fills row by row. | No |
| `grid` | All thumbnail containers share a fixed height and width. Fills row by row. | No |
| `masonry-css` | Fixed width, variable height. Fills top-to-bottom within each column. | No |
| `masonry-js` | Fixed width, variable height. Fills left-to-right while minimizing vertical gaps. Falls back to `masonry-css` without JS. | Yes |

## `image_fit`

**Type:** `"cover"` | `"contain"`
**Only applies to:** `gallery_style: "fixed-height"` or `"grid"`

Controls how thumbnails fill their container. Has no effect on masonry layouts, where image height is always determined by the image's natural aspect ratio.

- `cover`: Crops the thumbnail to fill the container. No empty space, but parts of the image may be hidden.
- `contain`: Scales the thumbnail down to fit inside the container without cropping. May leave empty space above/below or left/right.

## `gallery_aspect_ratio`

**Type:** string (CSS `aspect-ratio` value)
**Only applies to:** `gallery_style: "grid"`

The aspect ratio of each thumbnail container in the grid. Accepts any valid CSS `aspect-ratio` value:

- `"1/1"` (Square)
- `"4/3"` (Standard landscape)
- `"16/9"` (Widescreen)
- `"2/3"` or `"0.75"` (Portrait)

## `hover_captions`

**Type:** boolean

When `true`, captions are shown overlaid on thumbnails on hover, in addition to appearing in the lightbox. When `false`, captions only appear in the lightbox.

Note: if the visitor has JavaScript disabled, captions are always shown below each thumbnail regardless of this setting.
