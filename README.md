# Masonry Bible Blog

A static blog built with [Pelican](https://getpelican.com/) and [uv](https://github.com/astral-sh/uv).

## Features
- **Masonry Layout**: A responsive, modern grid layout for blog posts.
- **Bible Verse Support**: Includes example posts with Bible chapters.
- **GitHub Pages Ready**: Automated deployment via GitHub Actions.
- **Fast and Secure**: No database, just static HTML.

## Local Development

1. Install `uv` if you haven't already.
2. Clone the repository.
3. Install dependencies:
   ```bash
   uv sync
   ```
4. Build and serve the site:
   ```bash
   uv run pelican content -o output -s pelicanconf.py -r
   ```
   Then open `http://localhost:8000` (or the port shown).

## Deployment

The blog is automatically deployed to GitHub Pages when you push to the `main` branch.
