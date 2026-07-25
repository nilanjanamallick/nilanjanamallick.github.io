# Nilanjana’s creative journal

A simple Quarto website for **Nilanjana — Student, Artist, Overthinker…**
Photography, art, prose, poetry, recipes, and miscellaneous experiments live
together in one chronological Journal.

The included posts and images are fictional demonstrations. Replace them with
Nilanjana’s work before treating the site as a finished public portfolio.

## Preview

Install [Quarto](https://quarto.org/docs/get-started/) and its VS Code extension,
then run:

```bash
quarto preview
```

Draft entries are visible during preview.

## Build

```bash
quarto render
```

The public site is written to `_site/`. Draft entries are excluded.

## Add an entry

Read [docs/CONTENT_AUTHORING.md](docs/CONTENT_AUTHORING.md). In brief:

1. Copy `entries/_template/`.
2. Rename the folder with a lowercase slug.
3. Put the entry’s images in that folder.
4. Edit `index.qmd`.
5. Preview with `draft: true`.
6. Change it to `draft: false` when ready.

Global settings are in `_quarto.yml`; the design is in `styles.css`.

## Featured posts

Add `featured: true` to any post. The homepage automatically selects the four
most recent featured posts and displays them in a two-by-two grid. The grid
becomes one column on phones.

## GitHub Pages

The site is configured for `https://nilanjanamallick.github.io`.

1. Create `nilanjanamallick/nilanjanamallick.github.io` on GitHub.
2. Push this project to its `main` branch.
3. In **Settings → Pages**, select **GitHub Actions** as the source.
4. The included workflow will render and deploy after each push to `main`.

Nothing in this project creates a remote repository or publishes automatically.
