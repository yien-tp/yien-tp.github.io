---
aliases:
  - /notes/hugo-template-basics/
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
![picture 1](https://pub-e5ea9b1a35db47ac8b11516bb38d5bab.r2.dev/e87a9233dcc7e16811873c84ca3d79487192e6511361cf1539edb64d7afa1415.png)  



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
