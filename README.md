# Thinking in Hex

Essays on engineering intelligence. Independent Hugo publication, built with lightweight native templates and CSS, no external theme or client-side JavaScript.

## Preview locally (macOS)

```bash
brew install hugo
hugo server -D
```

## Write

```bash
hugo new content content/essays/my-essay.md
```

Set the title, description, date and tags in its front matter. Preview as a draft; change `draft = false` only when ready to publish. Do not put sensitive or unpublished work in a public repository: draft hides a post from Hugo, not from GitHub. Store confidential drafts separately.

## Deploy

Create a fresh GitHub repository called `thinking-in-hex` in your personal account. Push this folder (excluding `public/`) to its `main` branch. In Settings → Pages, set Source to GitHub Actions. Run the workflow "Publish Thinking in Hex" manually for the first deployment; later pushes deploy automatically.

The workflow uses a fixed Hugo version and verifies the archive checksum. The base URL is set by GitHub Pages during CI. No custom domain or DNS changes are made here.

## Structure

- `content/essays/`: Markdown articles
- `layouts/`: site templates
- `assets/css/`: styling
- `hugo.toml`: settings
- `.github/workflows/hugo.yaml`: CI publishing

The site includes an RSS feed, sitemap, custom 404, per-page metadata and canonical URLs. Git history provides revision tracking.
