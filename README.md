# Jayce's Personal Space

A personal space for projects, learning, games, music, and words worth keeping.

## Stack

Plain HTML and CSS. No build step, package manager, JavaScript, or external assets are required.

## Local preview

Run from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`.

## Structure

```text
index.html                 Homepage
404.html                   Not-found page for GitHub Pages
assets/
  css/                     Shared styles
  images/                  Portraits and other images
  icons/                   Site icons
notes/                     Notes index and individual articles
projects/                  Project detail pages
collection/                Games and music collection
words/                     Bilingual quote collection
now/                       Current focus and learning
```

Each content page lives in its own directory with an `index.html`, producing clean URLs such as `/notes/benchmark-score/` and `/projects/wfledger/`.

The remaining `<slug>.html` files are lightweight redirects for old addresses. Edit content in the directory-level `index.html` files, not in these redirects.

## Adding a note

1. Copy an existing article directory under `notes/` and rename it.
2. Update the article content, metadata, canonical URL, and relative asset paths.
3. Add the article to `notes/index.html` and the homepage notes section when appropriate.
4. Check local links, image loading, narrow-screen layout, and dark mode.

Keep each article's URLs and asset references relative to its own directory. Articles under `notes/<slug>/` use `../../` for root-level assets and pages; section index pages use `../`.

## Conventions

- Chinese is the primary language; retain English technical terms and quotations where appropriate.
- Cite verifiable sources and preserve relevant context for quotations and project claims.
- Keep the visual style minimal, quiet, and readable. Content takes priority over decoration.
- Work locally and commit locally. Do not push to the remote repository.
