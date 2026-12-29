# mdtide

[![CI](https://github.com/port1991/mdtide/actions/workflows/ci.yml/badge.svg)](https://github.com/port1991/mdtide/actions/workflows/ci.yml)

Convert Markdown to ready-to-open HTML pages, with front matter, a table of contents, a built-in stylesheet and batch conversion.

mdtide is an independent project by zatoshi.dev, built with the Blood programming language. It is not affiliated with or endorsed by the Blood project.

![Rendered page](examples/getting-started.png)

## Features

- GitHub Flavored Markdown by default (tables, task lists, strikethrough, autolinks); `--commonmark` switches to CommonMark.
- Writes a standalone HTML page with a clean built-in stylesheet that follows light and dark mode. `--fragment` writes only the body HTML.
- Reads YAML front matter (`---`) and TOML front matter (`+++`). The front matter is removed from the output, `title` becomes the page `<title>`, and the fields are shown in a small metadata block (`--no-meta` hides it).
- `--toc` inserts a nested table of contents built from the heading ids; `--toc-depth N` limits its depth.
- Page title falls back to the first heading, then to the file name, then to `--title`.
- Batch mode: `--out-dir DIR` converts many files, or every Markdown file in a directory, to `NAME.html`.
- Custom stylesheet with `--css FILE`.
- Reads standard input and writes standard output, or writes to `-o FILE`.
- Raw HTML in the Markdown is escaped, and unsafe link targets are refused by the renderer.
- Invalid front matter is reported as `file:line:col: error: ...`.

## How it differs from the official Blood tool

Blood ships [`bmd`](https://github.com/anomalyco/blood/tree/dev/apps/bmd), which renders one Markdown document (file or standard input) to ANSI terminal text or an HTML fragment. mdtide is built for publishing pages: it writes complete HTML documents with a stylesheet, understands front matter, builds a table of contents, and converts whole folders in batch mode. Use `bmd` when you want to read Markdown in the terminal.

Other Blood Markdown projects found while checking: [bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) (a fast CommonMark-to-HTML fragment renderer), [blood-markdown](https://github.com/0xZKnw/blood-markdown) (an Obsidian-flavored parser library), [blood-web-md](https://github.com/raquezha/blood-web-md) (a Markdown library for Blood-web) and [markdownlint-blood](https://github.com/Angroys/markdownlint-blood) (a Markdown linter).

## Install

Install Blood 0.0.26:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
```

Then build:

```sh
git clone https://github.com/port1991/mdtide
cd mdtide
blood pkg fetch
blood build mdtide.main -o mdtide
```

## Usage

```
usage: mdtide [OPTIONS] [FILE|DIR...]

  -o, --output FILE        write to FILE instead of standard output (single input)
      --out-dir DIR        batch mode: write NAME.html for each input into DIR
      --fragment           write an HTML fragment instead of a full page
      --standalone         write a full HTML page (default)
      --toc                insert a table of contents before the content
      --toc-depth N        deepest heading level in the TOC, 1-6 (default 3)
      --commonmark         use CommonMark instead of GitHub Flavored Markdown
      --no-meta            do not show front matter as a metadata block
      --css FILE           use this stylesheet instead of the built-in one (standalone pages)
      --title TEXT         page title when there is no front matter title or top heading
```

Fragment from standard input:

```console
$ printf '# Hi\n\nSome *text* and a [link](https://zatoshi.dev).\n' | mdtide --fragment
<h1 id="hi">Hi</h1>
<p>Some <em>text</em> and a <a href="https://zatoshi.dev">link</a>.</p>
```

A standalone page with a table of contents (the screenshot above):

```sh
mdtide --toc examples/posts/getting-started.md -o getting-started.html
```

The input starts with YAML front matter:

```markdown
---
title: Getting started with mdtide
author: zatoshi.dev
date: 2026-12-29
tags: [markdown, blood, cli]
---
# Getting started with mdtide
...
```

The page gets `<title>Getting started with mdtide</title>` and this table of contents:

```html
<nav class="toc" aria-label="Table of contents">
<p class="toc-title">Contents</p>
<ul>
<li><a href="#getting-started-with-mdtide">Getting started with mdtide</a>
<ul>
<li><a href="#install">Install</a></li>
<li><a href="#features">Features</a>
<ul>
<li><a href="#front-matter">Front matter</a></li>
<li><a href="#tables-and-tasks">Tables and tasks</a></li>
</ul>
</li>
<li><a href="#notes">Notes</a></li>
</ul>
</li>
</ul>
</nav>
```

Batch conversion of a folder:

```console
$ mdtide --out-dir site --toc examples/posts
$ ls site
getting-started.html
release-notes.html
```

Front matter errors point at the line and column:

```console
$ printf -- '---\ntitle: [bad\n---\n# x\n' | mdtide; echo $?
-:2:12: error: invalid YAML front matter: unterminated flow collection
1
```

Exit codes: 0 ok, 1 input or front matter error, 2 usage or I/O error.

## Examples

[`examples/`](examples/) contains the Markdown sources (`posts/`), the generated pages (`getting-started.html`, `site/`) and the screenshot (`getting-started.png`).

## Tests

```sh
blood check
blood lint
blood test
```

The suite has 16 unit tests covering YAML and TOML front matter, front matter errors, heading collection (including skipping code blocks), nested TOC generation and depth limits, titles and fallbacks, fragment mode, escaping, GFM tables and task lists, and option parsing.

## Limits

- Footnotes are not supported by the underlying Markdown renderer.
- The table of contents is built from the rendered headings; headings inside raw HTML blocks are not listed.
- Batch mode scans one directory level (no recursion) and picks `.md`, `.markdown` and `.mdown` files.
- Front matter must be a YAML or TOML mapping; other shapes are ignored.
- No syntax highlighting of code blocks and no PDF output.

## License

MIT. See [LICENSE](LICENSE).
