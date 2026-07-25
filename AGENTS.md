# Repository conventions

## Product intent

This is Nilanjana’s unified Quarto creative journal. Every publishable work is
one entry folder under `entries/`. Do not split forms into separate content
systems or introduce a CMS, database, JavaScript framework, or unnecessary
client-side state.

## Commands

- Preview with drafts: `quarto preview`
- Production build: `quarto render`
- Check installation: `quarto check`

Run `quarto render` before considering a change complete.

## Content rules

- Each post belongs in `entries/<slug>/index.qmd`.
- Keep that post’s images in the same folder.
- Use lowercase, durable, hyphenated folder names.
- Valid types: `photography`, `art`, `prose`, `poetry`, `recipe`, `other`.
- The Journal is the complete chronology, not an entry type.
- Every entry needs a description and at least one useful category.
- Whenever `image` is present, include factual `image-alt` text.
- Use `draft: true` until ready. Drafts must appear in preview and remain absent
  from production.
- `featured: true` makes a post eligible for the homepage, which automatically
  displays only the newest four eligible posts.

## Design and accessibility

- Preserve the quiet editorial/sketchbook direction and CSS custom properties.
- Prefer Quarto’s native Markdown, listings, navigation, and draft behavior.
- Do not add React, Vue, Tailwind, npm dependencies, or unnecessary JavaScript.
- Keep text measures comfortable and artwork uncropped when appropriate.
- Keep site identity, navigation, URL, and social settings in `_quarto.yml`.
- Preserve semantic heading order, keyboard navigation, visible focus states,
  useful alternative text, contrast, and reduced-motion behavior.
- Check small-phone layouts for overflow.

## Definition of done

- `quarto render` completes without errors.
- Expected pages and feeds are present in `_site/`.
- Draft content is absent from public listings and rendered body content.
- Internal links and images resolve.
- The homepage contains no more than four featured entries.
- Documentation reflects changes to authoring or deployment.
