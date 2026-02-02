---
paths:
  - "**/*.njk"
  - "**/*.11ty.js"
  - "**/*.liquid"
  - ".eleventy.js"
  - "eleventy.config.js"
---

# Eleventy (11ty)

## Project Structure

```
src/
├── _data/           # Global data files
│   └── site.json
├── _includes/       # Layouts and partials
│   ├── layouts/
│   │   └── base.njk
│   └── partials/
│       └── nav.njk
├── posts/           # Content collection
│   └── *.md
├── pages/           # Static pages
└── assets/          # CSS, JS, images
```

## Data Cascade (Priority low to high)

1. Global data (`_data/`)
2. Directory data (`posts/posts.json`)
3. Template front matter
4. Computed data

```yaml
# Front matter
---
title: My Post
tags: posts
layout: layouts/post.njk
---
```

## Collections

```javascript
// eleventy.config.js
eleventyConfig.addCollection("posts", (collectionApi) => {
  return collectionApi.getFilteredByGlob("src/posts/*.md")
    .sort((a, b) => b.date - a.date);
});
```

```njk
<!-- Template usage -->
{% for post in collections.posts %}
  <a href="{{ post.url }}">{{ post.data.title }}</a>
{% endfor %}
```

## Filters and Shortcodes

```javascript
// Custom filter
eleventyConfig.addFilter("dateFormat", (date) => {
  return new Date(date).toLocaleDateString();
});

// Shortcode
eleventyConfig.addShortcode("year", () => `${new Date().getFullYear()}`);
```

```njk
{{ post.date | dateFormat }}
{% year %}
```

## Layouts

```njk
<!-- _includes/layouts/base.njk -->
<!DOCTYPE html>
<html lang="en">
<head>
  <title>{{ title }} | {{ site.name }}</title>
</head>
<body>
  {% include "partials/nav.njk" %}
  {{ content | safe }}
</body>
</html>
```
