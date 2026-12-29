---
title: Getting started with mdtide
author: zatoshi.dev
date: 2026-12-29
tags: [markdown, blood, cli]
---
# Getting started with mdtide

mdtide turns Markdown into **clean HTML pages**. It reads GitHub Flavored Markdown, handles *front matter*, and can add a table of contents.

## Install

Install Blood 0.0.26, then build:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
blood build mdtide.main -o mdtide
```

## Features

### Front matter

YAML between `---` lines and TOML between `+++` lines are read and shown as a metadata block.

### Tables and tasks

| Option | What it does | Default |
|---|---|:-:|
| `--toc` | Adds a table of contents | off |
| `--fragment` | Writes only the body HTML | off |
| `--out-dir DIR` | Converts many files at once | none |

- [x] Standalone pages
- [x] Table of contents
- [ ] PDF export

## Notes

> Raw HTML in the Markdown is escaped, so untrusted documents cannot inject scripts.

See the [Blood language](https://blood-lang.org) for the toolchain.
