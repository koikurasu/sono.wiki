# Troubleshooting

## Thumbnails look wrong after changing settings

**Symptom:** Thumbnails are the wrong size, blurry, or using the wrong format after editing `_data.json`.

The image processing pipeline only runs at startup, not when `_data.json` changes while the dev server is running. Changing any of the following settings requires restarting the server to take effect:

- `gallery_style`
- `image_fit`
- `gallery_aspect_ratio`
- `thumbnail_dimension`
- `lightbox_dimension`
- `thumbnail_formats`
- `lightbox_formats`

Stop the server with `Ctrl+C` and run `deno task serve` again.

## Build times are slow

Several factors can significantly increase build time:

**Large `lightbox_dimension`.** Processing time scales with image dimensions. If `lightbox_dimension` is very large, consider reducing it. 1500–2000px is a reasonable range for most screens.

**AVIF format.** AVIF encoding is much slower than JPEG or WebP, particularly at high `effort` values. If build times are too long, try reducing `effort` (e.g. from `6` to `3`) or switching to WebP or JPEG with `mozjpeg: true` for faster builds. This is especially true for large images, such as those generated in `lightbox_formats`.

**Many formats per image.** Each entry in `thumbnail_formats` and `lightbox_formats` produces a separate encoded file. A gallery of 50 images with 3 thumbnail formats x 2 for @2x support and 2 lightbox formats means 400 encoding operations. If build time matters, reduce the number of formats – AVIF + JPEG is sufficient for broad browser coverage.

**First build vs. subsequent builds.** The very first build and builds after adding batches of new images is always slow because nothing is cached. Subsequent builds reuse cached thumbnails for unchanged images via the `_cache/` folder. If you build your site through a remote service like Netlify or GitHub Actions before deploying, make sure the `_cache/` folder is not excluded from your build process. The GitHub workflow used for the demo site contains an example of how to save the cache between runs; it can be viewed at `.github/workflows/deploy.yml`.
