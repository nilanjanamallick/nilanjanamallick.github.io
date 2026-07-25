# Adding work to the journal

## 1. Copy the template

Duplicate `entries/_template/` and rename it with lowercase words separated by
hyphens:

```text
entries/morning-light-on-college-street/
```

Keep `index.qmd` as the document filename. The folder name becomes the public
URL, so avoid changing it after publication.

## 2. Choose a type

- `photography`: a photograph or photo series
- `art`: painting, drawing, printmaking, or mixed media
- `prose`: essays, stories, and prose fragments
- `poetry`: poems; an image is optional
- `recipe`: food writing with ingredients and a method
- `other`: work that does not fit another shelf

The Journal automatically includes every published entry.

## 3. Edit the metadata

```yaml
---
title: "A specific title"
description: "One or two useful sentences for listings and sharing."
date: 2026-07-25
type: photography
categories:
  - light
  - city
image: cover.jpg
image-alt: "Late afternoon light crossing a red wall."
featured: false
draft: true
---
```

Remove `image` and `image-alt` when a cover is unnecessary. Use two to five
categories that connect ideas across forms.

## 4. Add images

Keep images beside the entry:

```text
entries/morning-light-on-college-street/
  index.qmd
  cover.jpg
  detail-one.jpg
```

Inside the post:

```markdown
![Close detail of layered blue brushwork.](detail-one.jpg)
```

Use JPEG or WebP for photographs, keep a high-quality source elsewhere, and
normally size web images to 1600–2400 pixels on the long edge.

## 5. Preview and publish

Keep `draft: true` and run:

```bash
quarto preview
```

When ready, change it to `draft: false`, run `quarto render`, then commit and
push the whole entry folder.

## Featuring

Any number of posts may retain `featured: true`. The homepage sorts them by date
and displays only the newest four, so there is no feature order to maintain.
