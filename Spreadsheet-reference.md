# Spreadsheet Reference

The image gallery is built from the spreadsheet `src/_data/images.ods`. Every image should have one row in the spreadsheet. 

## Spreadsheet structure

You can open `src/_data/images.ods` in LibreOffice Calc, Microsoft Excel, Google Sheets, or any spreadsheet program compatible with the OpenDocument Spreadsheet (`.ods`) format. You can also use a different file format, so long as the file is named `images` and the format is supported by [SheetJS](https://docs.sheetjs.com/docs/miscellany/formats/). If you use a format other than `.ods`, `.csv`, or `.xlsx`, add the format to the `extensions` array in `plugins.ts`:

```ts
.use(sheets({
  sheets: "first",
  extensions: [".ods", ".xlsx", ".csv", ".txt"],
}))
```

Make sure that there is only one `images` spreadsheet in the `src/_data` folder – delete the original `src/_data/images.ods` if creating a new one in a different format!

The spreadsheet used in the demo site matches this column header layout:

| `filename` | `date` | `alt` | `caption` | `artist` | `nationality` | `tags` |
|---|---|---|---|---|---|---|
| `vanitas.jpg` | `1665` | `A still life featuring a skull adorned with a crown` | `Vanitas Still Life` | `Jan van Kessel the Elder` | `Flemish` | `flowers` |
| `beatrice.jpg` | `1882` | `Young girl in black dress with red sash` | `Miss Beatrice Townsend` | `John Singer Sargent` | `American` | `people, animals` |

## Reserved columns

The spreadsheet reserves the following four column names for Soño to render the gallery, although only `filename` is strictly required. Column headers must be exactly lowercase as shown below:

### `filename`

**Required:** Yes

The exact filename of the image file in the `src/assets/images/gallery/` folder, including the file extension. File names are case-sensitive (e.g. `image.JPG` and `image.jpg` are different).

### `date`

**Required:** No

For the year range filter. You can write dates in any format as long as the year is the only 4-digit number in the cell. The theme extracts this year to define the range boundaries for the slider.

### `alt`

**Required:** No

Alternative text for screen readers and accessibility. Recommended for all images, but not required.

### `caption`

**Required:** No

The caption displayed in the PhotoSwipe lightbox. Captions support standard inline [Markdown](https://www.markdownguide.org/) formatting (e.g., `*italics*`, `**bold**`, and links).

If a link URL inside a caption contains parentheses (common with Wikimedia Commons links, e.g. `https://commons.wikimedia.org/wiki/File:Example_(detail).jpg`), wrapping it in standard Markdown link parentheses will break the markdown and PhotoSwipe caption parser.

To avoid parser issues, wrap the URL in angle brackets `<...>` inside the markdown link:

```text
[Image Name](<https://commons.wikimedia.org/wiki/File:Example_(detail).jpg>)
```

## Custom metadata columns

Any columns added to the spreadsheet beyond the reserved ones are automatically treated as custom metadata. Lume reads these columns at build time and maps them as `data-` attributes on each gallery element. These attributes are read by `src/assets/js/gallery-filter.js` at runtime to filter images.

Column names are lowercased and spaces are replaced with hyphens (e.g. a column named `Artist Name` is mapped to `data-artist-name`).

### Comma-separated values

If a cell contains multiple values separated by commas (e.g. a tags cell containing `people, animals, nature`), the filter engine splits them into separate, independent values using `, ` as the delimiter. Visitors can filter by each value individually, rather than having the values grouped into a single value.
