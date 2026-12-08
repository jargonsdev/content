# jargons.dev Content

This repository contains learning content published by [jargons.dev](https://jargons.dev), a developer literacy and education platform. It aims to make software development concepts easier to understand through a growing range of resources, not just dictionary definitions.

Content is kept separate from the website application so contributors can propose and maintain learning resources without changing application code. The site is being connected to this repository through Astro's content layer.

## Content Structure

Content is grouped by content type:

```text
articles/    Learning articles in MDX
dictionary/  Dictionary entries in MDX
```

Each category has its own format and validation rules. The formats below are currently in use.

## Dictionary Entries

Create one `.mdx` file per term in `dictionary/`. Use a lowercase, hyphen-separated filename that matches the term's URL slug, such as `access-modifiers.mdx`.

Each entry must have a `title` in its frontmatter. Put the definition and examples in the MDX body:

```mdx
---
title: "Example Term"
---

Explain the term in clear, direct language. Add examples where they help readers understand it.
```

Keep entries focused and accessible. Use lists to organize longer explanations, and fenced code blocks with a language identifier for code examples.

## Articles

Create one `.mdx` file per article in `articles/`. Use a lowercase, hyphen-separated filename that represents the article's URL slug.

Articles support structured frontmatter for publishing and discovery:

```mdx
---
title: "Article Title"
description: "A short summary of the article."
canonicalUrl: "https://example.com/original-article"
publishedAt: "2026-12-08"
author:
  github: username
cover:
  url: "https://example.com/cover-image.webp"
  alt: "Cover image description"
tags:
  - education
relatedWords:
  - related-term
---

Write the article body in MDX.
```

Keep `title`, `description`, `publishedAt`, and `author` meaningful and accurate. `canonicalUrl` identifies where a republished article originated, `cover` supplies presentation metadata, `tags` helps with discovery, and `relatedWords` can link the article to dictionary entries.

## Contributing

We recommend using the [jargons.dev editor](https://jargons.dev/editor) for contributions across content types. It provides a guided way to add new learning content or sugge   st improvements to existing entries.

You can also contribute directly through GitHub:

1. Fork this repository and create a branch.
2. Add or edit content in the appropriate category directory.
3. Check that filenames, frontmatter, and content follow the category's documented format.
4. Open a pull request against `main` and describe the content change.

You do not need to modify or run the jargons.dev application to contribute content.

## Publishing

After content is merged into `main`, the website's deployment process will fetch this repository and build the updated content. Content pull requests do not change the website application itself.
