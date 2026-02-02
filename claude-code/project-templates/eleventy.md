# Project Context

Static site built with Eleventy (11ty).

## Tech Stack

- Eleventy 2.x+
- [Templating: Nunjucks / Liquid / etc.]
- [CSS: Tailwind / vanilla / etc.]
- [Build tools: PostCSS, esbuild, etc.]

## Key Directories

- `src/` - Source files
  - `_data/` - Global data files (JSON, JS)
  - `_includes/` - Layouts and partials
  - `posts/` - Blog posts or content collection
  - `pages/` - Static pages
  - `assets/` - CSS, JS, images
- `_site/` - Built output (gitignored)

## Conventions

### Templating
- Use Nunjucks (`.njk`) for layouts and complex logic
- Use Markdown for content pages
- Front matter for page metadata

### Data Cascade (priority low to high)
1. Global data (`_data/`)
2. Directory data (`posts/posts.json`)
3. Template front matter
4. Computed data

### Collections
- Tag-based: add `tags: posts` to front matter
- Custom: define in `eleventy.config.js`

### Permalinks
- Set in front matter: `permalink: /about/`
- Or use directory structure

## Commands

```bash
npm run dev      # Development with hot reload
npm run build    # Production build
npm run serve    # Serve built site
```

## Configuration

Main config in `eleventy.config.js`:
- Input/output directories
- Custom filters and shortcodes
- Collections
- Passthrough file copy

## Notes

[Add project-specific notes, deployment target, CMS integration, etc.]
