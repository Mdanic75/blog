# blog

Staging area for Medium drafts. Files served via GitHub Pages so Medium's "Import a story" can fetch them.

## Workflow

1. Author post in `posts/YYYY-MM-DD-slug.html`.
2. Commit + push to `main`.
3. Wait ~30s for GitHub Pages deploy.
4. Open Medium → top-right menu → **Stories** → **Import a story**.
5. Paste URL: `https://mdanic75.github.io/blog/posts/YYYY-MM-DD-slug.html`
6. Medium creates a draft. Review, edit, publish from Medium.

## Notes

- `.nojekyll` disables Jekyll so files serve as-is.
- Keep HTML minimal: `<h1>` title, then content. No nav, no theme. Medium parses `<article>` / `<body>` and discards layout chrome.
- For images, link to public URLs (raw GitHub, imgur, etc.). Medium re-hosts on import.
- For code blocks use `<pre><code>...</code></pre>`. Medium converts to its code block.
- Embeds (YouTube, Tweets, Gists): put bare URL on its own line/paragraph — Medium auto-embeds.
