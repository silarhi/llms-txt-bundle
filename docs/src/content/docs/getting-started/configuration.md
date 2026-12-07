---
title: Configuration
description: 'Configure the LLMs.txt Bundle: the header of the file, where it is dumped and how it is served.'
sidebar:
    order: 2
---

Only the `title` needs a value. The [configuration reference](/reference/configuration/) lists every option, with its
type and default.

## The header of the file

```yaml
# config/packages/llms_txt.yaml
llms_txt:
    # The H1 of the file, the name of the site (required, unless a listener sets it)
    title: 'Acme'
    # A short summary, rendered as a blockquote
    summary: 'Hiking and camping gear, shipped from Lyon.'
    # Free Markdown rendered after the summary: paragraphs, lists, anything but headings
    details: |
        Prices include VAT. Orders ship within 48 hours.
```

An [event listener](/guides/event-listener/) can set them instead, from the database for instance.

## Serving

```yaml
# config/packages/llms_txt.yaml
llms_txt:
    # Where llms-txt:dump writes the file, and where the controller looks for it first
    dump_directory: '%kernel.project_dir%/public'
    # "text/markdown" is more accurate, but browsers download it instead of showing it
    content_type: 'text/plain; charset=UTF-8'
    # Cache-Control max-age of the controller responses, in seconds
    max_age: 3600
```

See [serving the file](/guides/serving/).

## Features to enable

| Option                        | Guide                                           |
| ----------------------------- | ----------------------------------------------- |
| `full: true`                  | [llms-full.txt](/guides/llms-full/)             |
| `markdown_versions: true`     | [Markdown versions](/guides/markdown-versions/) |
| `discovery.link_header: true` | [Discovery](/guides/discovery/)                 |
| `route_section`               | [Route options](/guides/route-options/)         |
