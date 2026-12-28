# Book summaries

I started this repository in 2018, when one of my goals was to read more. It began as a reading list to keep myself accountable, with short summaries of the books I finished. I hope some of them are useful to you.

It covers both non-fiction and fiction, including a few short stories.

## Layout

Every entry is a Markdown file in [`books/`](books/), named `<year finished>-<title>.md` (subtitles are usually left out). For example, `books/2019-practical-ethics.md`.

## Metadata

Each file starts with YAML frontmatter:

```yaml
---
title: "The Dispossessed"
author: "Ursula K. Le Guin"
date_finished: 2025-10-14
category: fiction
type: novel
---
```

| Field | Description |
| --- | --- |
| `title` | Title of the book or story |
| `author` | Author or authors (optional) |
| `date_finished` | When I finished it, as `YYYY-MM-DD` (some dates are approximate) |
| `category` | `fiction` or `non-fiction` |
| `type` | `novel` or `short-story` (fiction only) |

## Browsing

Files sort by the year I finished them. To filter by metadata, search the files. For example, to list all the fiction:

```sh
grep -l '^category: fiction' books/*.md
```

## License

[MIT](LICENSE)
