# Image Processing

The following fields in `src/_data.json` control image processing and thumbnail generation for your gallery.

## Image Dimensions

### `thumbnail_dimension`

**Type:** `number` (pixels)

The maximum dimension used when generating thumbnails:

- For `fixed-height` and `grid`: the fixed height of each thumbnail
- For `masonry-css` and `masonry-js`: the fixed width of each thumbnail

A `@2x` retina variant is also generated at double this dimension for HiDPI displays.

### `lightbox_dimension`

**Type:** `number` (pixels)

Sets the maximum dimension used for lightbox images. Images larger than this value will be scaled down while preserving their aspect ratio. Larger values require more processing time. The recommended range is `1000` to `3000`. Set this to `0` to serve original unmodified files.

### `remove_originals`

**Type:** `boolean`

When `true`, the original image files are not copied to `_site/`; only the generated thumbnails and lightbox images are included. Recommended to save disk space. Has no effect if `lightbox_dimension` is `0`, since in that case the originals are the lightbox images.

## Image Formats

The `thumbnail_formats` and `lightbox_formats` arrays in `_data.json` control what image formats are generated at build time. Each entry in the array produces one output file per source image.

The **last format** in each list is the fallback; it's used in `<img src>` and `<a href>` attributes and must be a format all browsers support. `jpeg` is the safest choice. Earlier formats are offered in `<source>` tags and used when the browser supports them.

Example incorrect configuration:

```json
"thumbnail_formats": [
  { "format": "jpeg", "quality": 80 },
  { "format": "avif", "quality": 60 } // Older browsers cannot load AVIF and will fail!
]
```

Example correct configuration:

```json
"thumbnail_formats": [
  { "format": "avif", "quality": 60 }, // Modern browsers load AVIF
  { "format": "webp", "quality": 75 }, // Secondary modern browser option
  { "format": "jpeg", "quality": 85 }  // Universal fallback for legacy browsers/fallback tags
]
```

### Format Options

These fields are supported in the LumeCMS settings UI.

#### `format`

**Type:** `string`

The target file format to encode. LumeCMS is configured to support `avif`, `jpeg`, `webp`, and `png`, but you can use any format supported by Lume's [Transform Images](https://lume.land/plugins/transform_images/) plugin.

#### `quality`

**Type:** `number` (0 to 100)

The output image quality. Lower numbers compress the file smaller but introduce visual artifacts. Higher numbers improve quality but increase file size.

Suggested starting points:

| Format | Thumbnail | Lightbox |
|---|---|---|
| `avif` | 65–75 | 80–85 |
| `jpeg` | 82–88 | 84–90 |
| `webp` | 75–85 | 80–88 |
| `png` | 100 (lossless) | 100 |

AVIF achieves roughly equivalent quality to JPEG at significantly lower quality numbers — a AVIF at 70 often looks similar to a JPEG at 85.

#### `chromaSubsampling`

**Type:** `"4:4:4"` | `"4:2:2"` | `"4:2:0"`
**Only applies to:** `avif`, `jpeg`, and `webp`

Controls how color information is sampled relative to luminance. 

- `4:4:4` disables chroma subsampling, preserving full color resolution and is recommended for digital art, images with text, logos, and anything with fine color detail or sharp edges.
- `4:2:0` is the default for most encoders. It reduces file size but can cause color fringing on hard edges and text. Generally suitable for photography.
- `4:2:2` is a middle ground between `4:4:4` and `4:2:0`, offering better color detail than `4:2:0` with smaller file sizes than `4:4:4`.

Not applicable to `png`.

#### `effort`

**Type:** `number` (CPU resources)
**Only applies to:** `avif`, `webp`, and `png`

CPU effort spent during encoding. Higher values produce smaller file sizes but take longer to encode. Affects build time, not output quality.
 
| Format | Range | Default |
|---|---|---|
| `avif` | 0–9 | 4 |
| `webp` | 0–6 | 4 |
| `png` | 1–10 | 7 |

Not applicable to `jpeg`.

#### `mozjpeg`

**Type:** `boolean`
**Only applies to:** `jpeg`

Uses MozJPEG defaults. This is equivalent to setting the following options: `{ trellisQuantisation: true, overshootDeringing: true, optimiseScans: true, quantisationTable: 3 }`

Enabling this option achieves significantly better compression sizes but increases build processing times.

#### `lossless`

**Type:** `boolean`
**Only applies to:** `webp` and `avif`

If `true`, enables lossless compression, which perfectly preserves pixel data but results in much larger files.

## Choosing a format

The default options in `src/_data.json` are a good starting point for most galleries:

```json
[
  { "format": "avif", "quality": 68, "chromaSubsampling": "4:4:4", "effort": 6 },
  { "format": "jpeg", "quality": 88, "chromaSubsampling": "4:4:4", "mozjpeg": true }
]
```

AVIF, which offers better compression than JPEG, is served to modern browsers (Chrome, Firefox, Safari 16+); JPEG is the fallback for older browsers.

**If build time matters more than file size**, reduce `effort` on AVIF or drop it from the list. For example, the default `lightbox_formats` in `src/_data.json` drops AVIF to save processing time and storage space. If bandwidth is less of a concern than build time and storage, consider using only `jpeg`:

```json
[
  { "format": "jpeg", "quality": 88, "chromaSubsampling": "4:4:4", "mozjpeg": true }
]
```

**If your gallery contains PNG images with transparency**, use `png` as the fallback:

```json
[
  { "format": "avif", "quality": 68, "chromaSubsampling": "4:4:4" },
  { "format": "png" }
]
```

Lume caches processed images in the `_cache` folder to speed up rebuilds; when a new image is added to the gallery, only the new image is processed. Changing format options causes *all* images to be reprocessed on the next rebuild.

## Advanced: passing additional Sharp options

The format objects in `_data.json` are passed directly to [Sharp's format API](https://sharp.pixelplumbing.com/api-output). Any option Sharp supports can be added to the object, even if it doesn't appear in the LumeCMS UI.

For example, both JPEG and PNG support progressive encoding:

```json
{
  "format": "jpeg",
  "quality": 85,
  "mozjpeg": true,
  "progressive": true
}
```

To find what options are available for a given format, see the Sharp documentation:

- [JPEG options](https://sharp.pixelplumbing.com/api-output#jpeg)
- [AVIF options](https://sharp.pixelplumbing.com/api-output#avif)
- [WebP options](https://sharp.pixelplumbing.com/api-output#webp)
- [PNG options](https://sharp.pixelplumbing.com/api-output#png)

You can use other formats as well, so long as they're supported by Lume's [Transform Images](https://lume.land/plugins/transform_images/) plugin. For example, if you have animated images, you may want to use WebP with GIF as the fallback:

```json
[
  { "format": "webp", "quality": 85 },
  { "format": "gif", "dither": 0 }
]
```

Note that Sharp's AVIF encoder doesn't support animation.

Unknown fields are ignored by Sharp, so adding an unsupported option won't break anything, it just won't have any effect.
