# Design decisions

The site combines a quiet editorial studio with the warmth of an artist’s
sketchbook. Warm paper, charcoal, muted terracotta, restrained rules, and
generous whitespace keep attention on the work.

Quarto keeps the publishing workflow small: one settings file, one stylesheet,
one folder per entry, and built-in listings, categories, drafts, feeds, and
static rendering.

The homepage has two native listings:

- Featured: `featured: true`, newest first, limited to four, two columns
- Recently published: the five newest public entries

Newsreader is used for headings and long-form reading; DM Sans is used for
navigation and metadata. Both have system-font fallbacks.

All entries live under `entries/`. A `type` field powers form archives and
Quarto categories connect ideas across forms. Poetry has a narrower measure,
recipes expose practical metadata, and artwork preserves its natural ratio.

The initial entries and images are fictional samples. The About portrait is a
labeled placeholder rather than a fabricated likeness.
