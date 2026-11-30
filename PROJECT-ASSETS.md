# Project assets

## Folder

```text
src/content/projects/<slug>/
  index.md               project metadata + body
  media.yaml             project color + ordered gallery + media presentation
  preview.webp           local image/poster, referenced as preview.webp
  diagram.svg            local SVG diagram
  releases/<version>/    ignored upload-only installers/archives
```

- The folder name must equal the `slug` field; it is the stable route.
- ClipThat! uses `src/content/projects/clipthat/`, `slug: "clipthat"`,
  `displayName: "ClipThat!"`, and `featuredRank: 6`; its route is `/projects/clipthat`.
- Only `*/index.md` is ingested as a project. Other Markdown is not a project;
  images and posters referenced from `media.yaml` are bundled and optimized.
- `media.yaml` is read directly, without registration in `index.md`. It is the
  only gallery source; there is no fallback to frontmatter gallery entries.
- Reference local media as exact filenames such as `preview.webp`, without `./`.
  Dimensions are read at build time, so
  images omit `width`/`height`.
- Keep gallery media flat; `releases/<version>/` is the upload-only exception.

## Template

Copy for a new project and replace the metadata and media:

```markdown
---
slug: "my-project"
displayName: "My Project"
description: "One sentence describing the project."
projectType: "app"
supportedPlatforms: ["Linux", "Windows"]
releaseMaturity: "prototype"
visibility: "draft"
editorialOrder: 99
availability:
  status: "unavailable"
  message: "In development; not yet available."
authoringNotes:
  - "Owner TODO: replace placeholder metadata and media."
---

Short paragraph describing the project.

- One notable feature.

Platform availability: not yet released.
```

Create `media.yaml` beside this template using the examples below. Normal `media`
record order is carousel order; the first supplies the homepage preview unless a
`preview` record selects a gallery item or a separate local image. Project pages show one uncropped selected item with faded
neighbor layers and bounded navigation through round dots, swipe, and keyboard;
a one-item gallery omits navigation and
an empty gallery is not rendered. Set `visibility: "public"` to publish. Add
`featuredRank` to place the card in the homepage featured set; other public
projects appear in the compact grid ordered by `editorialOrder`. Every
referenced file must exist or the build fails. Adding a record automatically
discovers its corresponding local asset on rebuild; files not listed do not
appear, and only normal `media` records add gallery items. Missing or empty
`media.yaml` means an empty gallery.

## HanScan privacy policy

Copy `../hanscan/privacy-policy.md` verbatim into
`src/content/projects/hanscan/privacy.md`, preserving all legal text.
Manually synchronize the bundled copy when the source policy changes;
the website build must not depend on the sibling repository.
This support file is not a project entry. Page presentation and placement
are defined in [DESIGN.md](DESIGN.md).

## WayToCook legal pages

Copy `../WayToCook/docs/legal/privacy-policy.md` to
`src/content/projects/waytocook/privacy.md` and `../WayToCook/docs/legal/terms.md`
to `src/content/projects/waytocook/terms-of-service.md`, preserving all legal text.
The source files are the published versions, not drafts; do not add draft
notices or withhold unresolved items. The only permitted divergence from the
source is the relative `[Privacy Policy](privacy-policy.md)` link in the terms,
which becomes `/projects/waytocook/privacy` so it resolves on the website.
Manually synchronize both bundled copies when their sources change; builds must not depend
on the sibling repository. These support files use the existing legal-page
collections and routes, not separate project entries.

## Gallery media

- `image`: a local filename with required `alt`; `kind: image` is optional and
  is the default. The minimum record is `media` plus `alt`.
- `preview`: a silent looping preview that plays while active and visible; `media`
  may be a local filename or a real HTTPS video URL, with a flat local `poster`
  filename (no `./`), `alt`, and positive integer `width`/`height` matching the
  video and poster aspect.
- `demo`: visitor-controlled and never autoplays; same fields as `preview` with
  `kind: "demo"` and required `hasAudio` (`true` when it has sound, else `false`).

```yaml
items:
  - media: preview.webp
    alt: "Screenshot of My Project showing its main window."
  - media: video.mp4
    kind: preview
    poster: video-poster.webp
    alt: "Short silent clip of My Project in use."
    width: 1280
    height: 720
  - media: https://downloads.drjetski.com/my-project/v1/demo.mp4
    kind: demo
    poster: demo-poster.webp
    alt: "Demonstration of My Project's editing workflow."
    width: 1920
    height: 1080
    hasAudio: true
```

Keep small local preview videos as H.264 MP4 files. For substantial video,
replace `media` with a real HTTPS R2 URL; the URL above illustrates the format,
not a published destination. Never invent a destination. `isPlaceholder` is an
optional boolean for temporary media. Posters are local files, not separate gallery
items; faded video neighbors show posters without loading or playing the video.

## Mobile-app homepage previews

Mobile-focused apps use the paired homepage design defined in [DESIGN.md](DESIGN.md).
Author exactly two distinct gallery filenames in left-to-right order at the YAML root:

```yaml
mobile-preview: [hanscan-demo.mp4, slope.png]
```

Each filename must match exactly one normal `media` record by its case-sensitive
basename. Images and silent looping previews are allowed; controlled `demo` videos
are not. Missing, ambiguous, duplicate, or unsupported selections fail the build.
The pair reuses gallery media, posters, dimensions, alt text, and crops.
It adds no gallery items and does not change carousel order or store exports.
Keep the existing optional `preview` record to author the single homepage caption;
its media selection, alt override, and crop do not override either paired item.
Without `mobile-preview`, the existing single-media homepage behavior is retained.
Desktop-focused apps need not use a pair merely because they support Android or iOS.

## Per-media settings

`media.yaml` beside `index.md` supplies the gallery and per-media settings, read
directly without registration in the project metadata. The dev server watches
additions, edits, and deletions without a restart.

Use a root YAML mapping with optional `project-color` and `mobile-preview` and an `items` sequence
of normal `media` records and at most one optional `preview` record. `items`
defaults to an empty sequence. Each record has exactly one selector, `media` or `preview`:

```yaml
project-color: "#3A8DFF"
items:
  - preview: hanscan-demo.mp4
    text: "Chinese, Pinyin & English OCR"
    text_side: right
    text_pos_y: 0.12
    text_offset: { x: 0, y: 0 }
    style: dark
    crop: { xStart: 0, xEnd: 1, yStart: 0.04, yEnd: 1 }
  - media: hanscan-demo.mp4
    kind: preview
    poster: hanscan-demo-poster.webp
    alt: "HanScan recognizing Chinese text."
    width: 720
    height: 1280
    text: "OCR, Pinyin & Translation"
    highlighted-words: "OCR, Pinyin, Translation"
    text_pos_y: 0.12
    text_offset: { x: 0, y: 0 }
    style: dark
  - media: slope.png
    alt: "HanScan reading Chinese text on a slope sign."
    text: |
      Quick offline OCR
      from anywhere
    text_offset: { x: -12, y: 8 }
    style: light
  - media: preview.webp
    alt: "My Project's main window."
    crop: { xStart: 0.1, xEnd: 0.9, yStart: 0, yEnd: 1 }
```

### Project color

- Author `project-color` only once at the root of `media.yaml`, never in
  `index.md` or individual media/preview records. Accept a quoted string of six
  hexadecimal digits with an optional `#`, normalized to `#RRGGBB`.
- Omission uses studio orange `#ee7135`. This color accents project-detail pages
  only, with readable variants as needed; backgrounds remain neutral and the
  homepage/studio retain orange. Independent previews cannot override it.
- Store overlay accent precedence is CLI `--highlight-color`, then root
  `project-color`, then studio orange. There is no YAML `highlight-color` field.

### Matching and validation

- Each record requires exactly one of `media` or `preview`, never both. A normal
  `media` record authors a gallery item using an exact, case-sensitive flat local
  filename or, for video, the complete real HTTPS URL.
- A `preview` selector first matches the exact, case-sensitive source basename of
  an existing gallery item, including videos, not its poster or a generated asset
  filename. For HTTPS sources, use the filename in the URL path, excluding query
  and hash. Multiple matches are ambiguous and fail the build.
- With no gallery match, `preview` must reference an existing flat local image
  filename without `./`, with its own nonblank `alt`. Dimensions are read at build
  time. Standalone videos and remote images are not supported; missing assets fail
  the build. Files remain explicit YAML references, not automatic gallery additions.
- A gallery-matching preview may supply its own nonblank `alt` to override the
  gallery alt; omission inherits the gallery alt. Explicit blank alt values fail.
- Duplicate gallery sources are invalid, and at most one `preview` entry is
  allowed. A `preview` and a `media` entry may select the same source.
  Invalid YAML, a non-mapping root (including the old top-level sequence),
  malformed entries, duplicate YAML keys or duplicate media filenames, unknown
  fields (including nested fields), and invalid field values fail the build.
- Optional fields may be omitted; explicit nulls are not defaults. Numeric
  fields require finite numbers, not numeric strings.
- Root keys are only `project-color` and `items`; supplied `items` must be a
  sequence. Missing or empty YAML and an omitted `items` key give an empty
  gallery; use `items: []` for an explicitly empty list, not `items: null`.

### Homepage selection and independent settings

- An explicit `preview` selects a matching gallery item or a standalone local
  image for both featured and compact homepage cards. Gallery matches reuse the
  source, poster, and dimensions, with alt inherited unless explicitly overridden.
  It neither adds a gallery item nor changes gallery order; moving or adding the
  selector anywhere in `items` has no effect on carousel order. A separate preview
  works with an empty gallery and is excluded from store screenshot exports.
- Both record types support the optional caption, export, and crop settings below;
  `highlighted-words` is normal-record-only. An explicit
  preview uses only its own caption and export settings and their defaults,
  never those of the matching normal media record. Omitted `text` means no homepage caption;
  omitted `crop` inherits the matching gallery item's crop. An explicit full-image
  crop (`xStart: 0, xEnd: 1, yStart: 0, yEnd: 1`) overrides an inherited crop.
  Standalone preview images without `crop` remain uncropped.
- Without a `preview` entry, use the first gallery item with its normal `media`
  settings, preserving the current fallback behavior.
- Normal `media` records continue to control gallery captions and presentation;
  explicit preview settings apply only on the homepage. Normal media crops apply
  in the carousel, paired previews, and store exports.
- The HanScan example above has its homepage caption, position, offsets,
  dark style, and `yStart: 0.04` crop in the dedicated preview record; the normal
  media record has its own gallery caption and no crop.
  Captions are independent: changing only the preview's `text` to
  `Read Chinese anywhere` would leave the gallery caption
  `OCR, Pinyin & Translation` unchanged.

For a homepage-only image, reference it explicitly with alt text; only the normal
`media` record below enters the gallery and store screenshot exports:

```yaml
items:
  - preview: wumi-preview.png
    alt: "Overview of wumi's Chinese flashcard study interface."
    text: "AI-generated Chinese flashcards"
  - media: wumi-main.png
    alt: "wumi's main screen."
```

Omit the normal `media` record for a separate preview with an empty gallery.
To reuse gallery media instead, use its exact source filename as in the HanScan
example; add `alt` to the preview only when it needs different alternative text.

### Feature captions and export-only overlay settings

- `text` is optional plain, nonblank text. Use `|` for multiline text; preserve
  authored line breaks and do not interpret Markdown or HTML. Without `text`,
  no caption or export overlay is rendered, so crop-only entries are valid.
- On the website, homepage captions remain small plain secondary text beneath
  previews. Project-detail captions are prominent centered headlines above the
  carousel stage, never over media or on neighbors; visual sizing and spacing are
  defined in [DESIGN.md](DESIGN.md). Preserve all authored text and line breaks,
  update through the existing selection binding, and reserve the longest text's
  height against slide-driven movement. Without authored text, omit the text region.
  Captions remain distinct from alt text. Export settings are unchanged.
- The following position, side, offset, and style settings are retained for
  screenshot exports only; they do not position or style website captions.
- `text_pos_y` is optional, defaults to `0.5`, and must be a finite number from
  `0` to `1` inclusive. It sets the banner's vertical center relative to the
  exported image. There is no
  horizontal position fraction.
- `text_side` is optional and accepts only `left` (default) or `right`, on normal
  `media` records or independent `preview` records. Left anchors the label at
  the left edge, extending rightward; right anchors it at the right edge,
  extending leftward, with the highlight on the far right. Mirror the shared
  horizontal inset and placement, keeping text readable and unmirrored.
- Edge-clamp the base banner position inside the media before applying
  `text_offset`. This optional mapping contains numeric CSS-pixel `x` and `y`
  offsets, each independently defaulting to `0`. Negative values are allowed.
  After clamping, shift outward by 38 CSS pixels: left for `left`, right for `right`.
  Apply authored offsets additively on top of that placement so intentional
  overflow outside the media remains visible; offsets do not reserve space or
  change layout dimensions. Offsets stay in screen axes on either side:
  positive `x` moves right and positive `y` moves down.
- `style` is optional and accepts only `dark` (default) or `light`. Dark retains
  the existing opaque cool-neutral gradient and near-white text; light uses a
  light-neutral background and dark text. Both retain the same typography,
  authored accent color, rounded shape, padding, and shadow.
- Export overlays retain their typography, geometry, shadow, scaling, and
  placement behavior; their accent uses the project color unless overridden by CLI.
  Website captions use the selected record's text and optional detail-only word
  emphasis, not overlay presentation settings.

### Highlighted headline words

- Optional `highlighted-words: "OCR, Pinyin, Translation"` belongs beside `text`
  on normal `media` records in `items` only. It is invalid at the root or on
  independent `preview` records. Keep `project-color` once at the root.
- Supply a comma-separated string, not a YAML sequence or another value type.
  Terms are trimmed; blank strings and blank comma entries are ignored. An empty
  list means no emphasis.
- Match literal whole words or terms case-insensitively, highlighting every
  occurrence: `scan` does not match `scanned`. Regex characters are literal,
  not commands; neither HTML nor Markdown is interpreted. Resolve overlaps
  deterministically, longer terms first, without nested emphasis.
- Preserve the original wording, case, whitespace, and line breaks. Missing or
  unmatched terms leave text unchanged; unmatched terms alone do not fail a build.
- Emphasis changes only inline text color in the website's project-detail
  carousel headline, using the existing readable `--project-accent` derived from
  `project-color`. Other text stays near-white; typography, layout, and motion
  stay unchanged. Homepage captions, including first-item fallback captions,
  never gain this emphasis. Screenshot-generator bubbles and stylized headings
  ignore this field and retain their existing rendering and export options.

### Media crops

- `crop` is optional on every media and preview record; omission means no crop
  except for a preview inheriting its matching gallery item's crop. When supplied, it requires
  all four normalized coordinates in authoring order `xStart`, `xEnd`, `yStart`,
  `yEnd`. Each must be finite and within `0`–`1` inclusive, with
  `xStart < xEnd` and `yStart < yEnd` so the retained rectangle has positive spans.
- Normal media crops apply everywhere: featured and compact homepage cards,
  paired mobile previews, selected carousel items, faded neighbors, and store
  screenshot exports. Preview-record crops override only single-media homepage
  previews. The old `preview_crop` key is not supported.
- Apply the same crop to poster and video without modifying source files.
  Displayed aspect ratio and layout height follow the retained rectangle rather
  than reserving the uncropped footprint. Website captions sit beneath that area.
- HanScan and wumi use `{ xStart: 0, xEnd: 1, yStart: 0.04, yEnd: 1 }`
  on all normal media, removing the top 5.6% while retaining the source files.
- Store exports apply the authored crop first, rounding coordinates to source
  pixels; `--crop-status-bar` then removes additional pixels from the retained
  image. Export layout, captions, frames, and sizing use the resulting dimensions.

## Store screenshot generation

From the repository root, run `npm ci` to install dependencies, including
`playwright-core`, and install Chrome separately. Set `CHROME_PATH` to the Chrome
executable to override browser discovery. Rendering uses headless Chrome with
the site's Inter font and [feature-overlay CSS](src/media/featureOverlay.css).
`FeatureOverlay.astro` and `featureOverlay.css` remain for the generator; website
overlay removal does not change export rendering or options.

```sh
./store-screenshot-generator/store-screenshot-generator --project-name hanscan
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --background-color 211e1b
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --background-color '#211e1b' --output-dir ./screenshots
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --padding 2.5
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --no-padding --no-text-overlay
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --highlight-color 33aaff
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --phone-frame
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --stylized-frame --no-text-overlay
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --stylized-frame --crop-status-bar 80
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --background-image ./store-screenshot-generator/hanscan-9-20/gradient_bkg.png --stylized-frame --stylized-text
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --image-dir ./store-screenshot-generator/hanscan-9-20
./store-screenshot-generator/store-screenshot-generator --project-name hanscan --text-offset=-20,10
./store-screenshot-generator/store-screenshot-generator --help
```

- `--project-name` is required and takes the project folder's slug.
- `--device <phone|tablet>` selects the output preset and defaults to `phone`.
  Phone output retains source-based orientation; tablet output is always
  3840×2160 landscape, including for portrait or square sources. Sources retain
  their aspect ratio and fit inside the available space. Supply tablet screenshots
  through `--image-dir` and a matching 3840×2160 `--background-image` for an exact
  background fit. Other background sizes retain centered cover behavior.
- `--image-dir` optionally loads images from another folder, resolving relative
  paths against the current working directory. Supply the exact same filenames
  (including extensions) as the project's gallery images. The project's existing
  `index.md` and `media.yaml` still provide metadata, gallery order, and captions;
  only image sources change. Rendering uses the replacement images' actual
  dimensions and aspect ratios. Every gallery image must exist in the alternate
  folder; missing files fail instead of falling back to the originals. Omission
  uses the project's original images.
- `--highlight-color` is optional: exactly six hexadecimal digits, optionally
  prefixed with `#` (quote a leading `#` in the shell). It overrides the caption's
  accent on the chosen side in dark and light styles, with or without either frame, only in
  the generated document. Precedence: explicit CLI override, then root
  `project-color`, then studio orange `#ee7135`.
- `--text-offset <x,y>` optionally replaces both YAML `text_offset` coordinates
  for every existing caption in the export. Supply two comma-separated finite
  numbers in CSS pixels; negative and decimal values are allowed. Positive `x`
  moves right and positive `y` moves down. These offsets scale with the image,
  just like authored YAML offsets. Use `--text-offset=-20,10` when the value
  starts with a minus sign. Omission retains each caption's YAML offset;
  `--text-offset=0,0` resets both coordinates. Uncaptioned images stay uncaptioned.
- `--no-text-overlay` omits every caption bubble, including its background,
  accent, and shadow. The project's authored captions stay intact.
- `--text-outline` adds a black outline to caption text and stylized headings,
  preserving their fill color. Defaults to off; outline width scales with text size.
- `--text-shadow` adds a slightly blurred black drop shadow to caption text and
  stylized headings. Defaults to off; the shadow scales with text size and can be
  combined with `--text-outline`.
- `--stylized-text` replaces normal caption bubbles with large, centered white
  headings above the screenshot, using each image's normal `media.yaml` `text`.
  Use the local Inter font at weight 900, tight line spacing, and balanced wrapping;
  preserve authored line breaks. Reserve the measured heading height and a gap,
  then uniformly fit and center the full screenshot or phone in the remaining
  area, retaining its selected padding. Long headings shrink to fit within a
  quarter of the canvas height in phone mode, or 20% in tablet mode. Tablet
  headings start at 7.5% of the canvas short edge, rather than 9.5% for phone,
  reserving more room for a landscape screenshot. Images without captions keep the normal layout.
  This works with either frame or neither. `--no-text-overlay` hides bubbles only,
  not stylized headings; authored caption positions, offsets, side, style, and
  highlight colors do not apply to headings.
- `--crop-status-bar <pixels>` removes a fixed number of pixels from the top
  of every loaded image, for example `--crop-status-bar 80` to remove empty
  status-bar safe-area space. Use a non-negative integer, default `0`, smaller
  than each source image's height. Units are original image pixels, including
  replacement images supplied through `--image-dir`, not CSS or output pixels.
  Apply cropping before orientation selection, sizing, corner rounding, shadows,
  phone framing, and caption placement. Captions use the remaining image's
  geometry. Original files and project content are not modified.
- `--background-color` is optional: six hexadecimal digits, optionally prefixed
  with `#` (quote a leading `#` in the shell). Omit this option for a transparent
  background; remove `--background-color ffffff` from `hanscan.sh` when needed.
  Default outputs are generic assets with alpha, not Google Play-compliant
  screenshots. Supply `--background-color 211e1b` for opaque RGB PNG exports:
  the solid background sits behind the entire composition, including transparent
  pixels in the original image. Google Play does not accept transparent screenshots.
- `--background-image <path>` loads a local PNG, JPEG, WebP, SVG, or AVIF image,
  with relative paths resolved from the invocation working directory. Fill the
  entire output canvas using centered cover sizing, preserving aspect ratio and
  cropping background edges as needed. The image sits behind all screenshot and
  text content, above `--background-color` when supplied. Transparent background
  pixels reveal that color or remain transparent when no color is supplied.
- `--padding <percent>` is optional and defaults to `8`. Accept a finite decimal
  percentage from `0` inclusive to `50` exclusive. It sets the minimum inset on
  every edge, measured as a percentage of the final canvas's short edge. Without
  `--phone-frame`, this is image padding, including with `--stylized-frame`;
  with the phone frame, it measures the frame's outer edges.
  Captions and shadows do not count toward this inset.
- `--no-padding` sets the minimum inset to zero, overriding `--padding` when
  both are supplied. The full image or frame still fits the fixed-size canvas
  without cropping, so aspect-ratio differences can leave space on two sides.
  This does not remove black padding inside a phone screen.
- `--phone-frame` is an optional boolean flag, off by default. It requests a
  silver phone frame from `store-screenshot-generator/phone-frame-9-20.svg`, with
  flat side buttons, rounded screen corners, and a black camera dot over the
  image. Its fixed native screen opening is 1440×3200 (9:20); screenshots at
  that aspect ratio fill it exactly. Center other source aspect ratios inside
  the screen with black padding, preserving the full image without distortion.
  Rotate the frame for landscape images. Only screen-corner rounding and the
  camera obscure content.
- `--stylized-frame` is an optional boolean flag, off by default, mutually
  exclusive with `--phone-frame`. It uses
  `store-screenshot-generator/stylized-frame.svg` for a larger corner radius
  and strong drop shadow applied directly to the screenshot. There is no visible
  frame, border, or added letterboxing; the source keeps its natural aspect ratio.
  The SVG defines the reference corner radius and shadow filter. Padding measures
  the screenshot, excluding its shadow; small or zero padding can clip the shadow
  at the canvas edge.
- Output defaults to `store-screenshot-generator/output/<slug>/`, relative to
  the tool, with each image named `<original-basename>.png`. The default output
  folder is ignored by Git; reruns overwrite matching generated outputs.
  `--output-dir` overrides the destination and resolves relative paths against
  the current working directory.
- The tool processes original images in `media.yaml` normal-record order, including
  images without captions, and skips all videos. Author captions in normal
  `media` records in `media.yaml` using `text`, `text_side`, `text_pos_y`, `text_offset`,
  and `style` as documented above, with root `project-color` for the accent. It uses the shared parser's
  gallery items and ignores homepage-only images and homepage-specific captions
  and crops.
- With `--device phone`, final output is 1440×2560 for portrait or square images
  and 2560×1440 for landscape images, using dimensions after any
  `--crop-status-bar` crop. With `--device tablet`, final output is always
  3840×2160 landscape. Use separate output directories to retain both device sets.
  Without `--phone-frame`, uniformly fit the remaining image inside the selected
  padding and center the image itself on the canvas.
  With `--phone-frame`, uniformly fit and center the entire frame, including its outer
  edges, inside that padding. Preserve the source aspect ratio
  without crop-to-fill or cover sizing; the source may be resampled to fit.
  In both modes, captions remain relative to the actual screen/image box, not
  the frame body. Ignore the feature overlay and shadows when computing fit,
  centering, and padding. They follow the image's scale and authored placement,
  may extend into the padding, and may clip at the output canvas edge.
- With `--stylized-text`, reserve the separate heading area before fitting;
  the screenshot is centered in the remaining space rather than the full canvas.
- Without either frame, the only intentional image clipping remains subtle corner rounding: an 8 CSS-pixel
  image-only radius at the 360 CSS-pixel image-width reference, scaled with the
  image and optionally capped for a narrow shorter dimension. With `--stylized-frame`,
  use a 24 CSS-pixel reference radius, capped at one twelfth of the shorter image
  dimension, plus the SVG shadow filter. In tablet mode, use a radius of 1.5% of
  the screenshot's shorter edge without a frame, or 3.5% with `--stylized-frame`;
  scale the SVG shadow offset and blur using that shorter edge as the reference
  instead of its width. With `--phone-frame`,
  the screenshot corners match the SVG screen opening. The final output canvas
  keeps square corners in both modes. The inset adds background padding;
  it does not guarantee protection from unspecified Google Play UI behavior.
- With an explicit background color, outputs target Google Play phone screenshot geometry and format, following
  the [official screenshot requirements](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en):
  JPEG or 24-bit PNG without alpha, minimum dimension 320px, maximum dimension
  3840px, and a longer edge no more than twice the shorter edge. For apps, Google
  recommends at least four screenshots at 1080px or higher in 9:16 portrait or
  16:9 landscape. Geometry and format alone do not guarantee suitability for all
  device listings or promotion eligibility; manually review captions and other
  content requirements before uploading. The optional generic phone frame is a
  marketing asset, not a claim of Google Play promotion compliance; official
  guidance recommends avoiding device imagery. There are no image-selection options.

## Preparation

| Asset           | Format                        | Guidance                                                                    |
| --------------- | ----------------------------- | --------------------------------------------------------------------------- |
| Images          | PNG, JPEG, WebP; SVG diagrams | longest edge 1600–2400px when available, preserve aspect, no upscaling      |
| Looping preview | MP4 (H.264)                   | 5–15s, silent, ≤1280px longest edge, 24–30fps, a few MB                     |
| Preview poster  | PNG, JPEG, WebP               | local, same aspect as the video, with authored `alt`, `width`, and `height` |
| Demo            | MP4 (H.264)                   | may be longer and include audio; never autoplays                            |

## Downloads

Stage binaries at `src/content/projects/<slug>/releases/<version>/<filename>`;
these upload-only folders are ignored by Git and excluded from the static build.
The explicit `make upload PROJECT=<slug>` command maps them to
R2 `releases/<slug>/<version>/<filename>` without editing project metadata or
deploying. It is not a sync: local removal never deletes remote versions.
See [DOWNLOADS.md](DOWNLOADS.md) for environment setup, dry-run, conflict handling,
manual retention, and public verification.

Each download record needs
`label` and `platform`; omit `format` when a pending platform's formats are not
announced. A real `https` `url` makes it an action, and
`version`, `sizeBytes`, `filename`, and `installationNotes` carry release
detail. A record without a real `url` renders an honest pending state.

Before account setup, uploading a release, or publishing its URL, follow
[DOWNLOADS.md](DOWNLOADS.md) for the agreed bucket/public hostname, versioned paths,
delivery verification, billing safeguards, and download protection. Populate an
actionable URL only after verifying the public file; local artifact verification
alone does not make a download available.

## Workflow

1. `npm run dev` to review local edits.
2. `make check` runs content/type checks and the production build before committing.
3. Commit and push `main` for staging; promote fetched `origin/main` to `release`
   with `make deploy-prod` for production. Workers Builds deploys Workers Static
   Assets from Git; verify the existing dashboard branch settings and actual
   deployment URLs using [README.md](README.md).
4. For releases, follow [DOWNLOADS.md](DOWNLOADS.md) before publishing download metadata.

Allowed enum values: [src/projects/projectSchema.ts](src/projects/projectSchema.ts).
