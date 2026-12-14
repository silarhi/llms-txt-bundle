---
paths:
    - 'src/Service/**'
    - 'src/Controller/**'
    - 'src/Model/**'
    - 'src/Command/DumpCommand.php'
    - 'config/routes.php'
    - 'tests/Service/**'
    - 'tests/Controller/**'
    - 'tests/Model/**'
    - 'tests/Command/DumpCommandTest.php'
    - 'tests/Functional/**'
    - 'tests/Fixtures/Failing*StreamWrapper.php'
    - 'docs/src/content/docs/guides/serving.md'
    - 'docs/src/content/docs/guides/generators.md'
    - 'docs/src/content/docs/guides/llms-full.md'
    - 'docs/src/content/docs/reference/document.mdx'
    - 'docs/src/content/docs/reference/routes.mdx'
    - 'docs/src/content/docs/reference/commands.mdx'
---

# Rendering, serving and dumping

- **Memory stays flat whatever the number of links.** `Section::addLinks()` keeps the iterable unread until rendering;
  `MarkdownRenderer::render()` checks the title eagerly, then yields the file in ~64 KiB chunks (PHP file streams do
  not buffer writes: one chunk per link meant one write per link). Never collect links or chunks into an array.
- **Never a truncated 200.** The controller renders the whole file into `php://temp` (spills to disk past 256 KiB)
  before creating the response, so a listener failing half way is an error page. It sends the buffer with an
  `fread()` loop, not `fpassthru()`, which maps the whole temporary file into the output buffers. A
  `StreamedResponse` runs its callback even on a 304: the controller swaps it for a no-op then.
- **No application cache, no lock.** Built on the fly, the file runs every listener on each request: production sites
  dump it from a cron (`llms-txt:dump`), which the docs push. URLs come from the request context: the bundle relies on
  `framework.trusted_hosts` against forged `Host` headers, it does not override the host.
- **Dumper** writes the chunks to a temporary file next to the target and renames it: atomic, and the previous file
  stays when a listener fails.
- **llms-full.txt** reuses everything: the same document and listeners, `FullMarkdownRenderer` instead of
  `MarkdownRenderer`, a second controller and dumper with `FULL_FILENAME`. `Link::$content` (a string, or a closure
  returning a string or `iterable<string>`) is only read by the full renderer: the closure spares `llms.txt` building
  the pages. Its route is always in `routes.php`; the controller answers 404 while `full.enabled` is false.
- `MarkdownRenderer::inline()` skips its `/\s+/u` regex when there is nothing to collapse. PHP's `/u` enables PCRE's
  UCP mode: `\s` matches Unicode spaces too, hence the UTF-8 lead bytes in the fast-path check.
