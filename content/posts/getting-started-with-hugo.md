---
title: "Getting Started with Hugo"
date: 2026-04-20
draft: false
categories:
  - Tutorial
tags:
  - hugo
  - static-site
  - go
description: "A beginner's guide to setting up a Hugo static site from scratch."
---

Hugo is one of the fastest static site generators available today. Built with Go, it can generate hundreds of pages in milliseconds.

## Why Hugo?

- **Blazing fast**: builds in under a second for most sites
- **No dependencies**: single binary, no Node.js or Ruby required
- **Flexible**: supports themes, shortcodes, and custom layouts

## Installation

Install Hugo via Homebrew on macOS:

```bash
brew install hugo
```

Verify the installation:

```bash
hugo version
```

## Creating a New Site

```bash
hugo new site my-blog
cd my-blog
```

## Adding a Theme

Hugo supports themes via modules. Add a theme to `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/michenriksen/hugo-theme-til"
```

Then initialise the module:

```bash
hugo mod init my-blog
hugo mod tidy
```

## Writing Your First Post

```bash
hugo new posts/hello-world.md
```

Open the generated file and set `draft: false` when you're ready to publish.

## Running the Dev Server

```bash
hugo server
```

Visit `http://localhost:1313` to see your site live with hot-reload.

---

That's all you need to get started. Happy blogging!
