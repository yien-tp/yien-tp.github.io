---
title: "Hugo Template Basics"
date: 2026-04-21
draft: false
categories:
  - Tutorial
tags:
  - hugo
  - templates
  - go
description: "Key concepts for writing Hugo templates — variables, functions, and partials."
---

Hugo uses Go's `html/template` package. A few things worth remembering.

## Variables

```html
{{ $name := "Hugo" }}
<p>Hello, {{ $name }}!</p>
```

The dot `.` refers to the current context (usually the page):

```html
<h1>{{ .Title }}</h1>
<time>{{ .Date.Format "2006-01-02" }}</time>
```

## Conditionals

```html
{{ if .Params.draft }}
  <span>Draft</span>
{{ else }}
  <span>Published</span>
{{ end }}
```

## Range

```html
{{ range .Pages }}
  <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
{{ end }}
```

## Partials

Break templates into reusable pieces:

```html
{{ partial "header.html" . }}
```

Pass custom context with a dict:

```html
{{ partial "card.html" (dict "page" . "class" "featured") }}
```

## Site vs Page Variables

| Variable | Scope |
|----------|-------|
| `site.Title` | Global site config |
| `.Title` | Current page |
| `site.Params.foo` | Custom params |
| `.Params.foo` | Page front matter |

## Useful Functions

```html
{{ .Date | dateFormat "Jan 2, 2006" }}
{{ .Content | truncate 200 }}
{{ .Summary | plainify }}
```
