---
paths:
    - 'src/EventListener/MarkdownVersionListener.php'
    - 'src/Routing/**'
    - 'src/EventListener/RouteOptionsListener.php'
    - 'src/DependencyInjection/MarkdownEscapingPass.php'
    - 'src/Twig/MarkdownEscapingStrategy.php'
    - 'tests/EventListener/MarkdownVersionListenerTest.php'
    - 'tests/Routing/MarkdownRoutesTest.php'
    - 'tests/DependencyInjection/MarkdownEscapingPassTest.php'
    - 'tests/Twig/MarkdownEscapingStrategyTest.php'
    - 'tests/Fixtures/PageController.php'
    - 'tests/Fixtures/templates/**'
    - 'docs/src/content/docs/guides/markdown-versions.md'
---

# Markdown versions

- **Markdown versions are a route requirement.** With `markdown_versions` (off by default), a route whose `_format`
  requirement names `md` among its `|` alternatives (`MarkdownRoutes::accepts()`: a pattern merely matching `md`, such
  as `[a-z]+`, does not opt in) has a Markdown version: at its `.md` URL with `{_format}` in the path, Accept-only
  without (the router ignores a requirement on a variable not in the path). `MarkdownRoutes` caches the names in
  `%kernel.build_dir%/llms_txt_markdown_routes.php` (a `ConfigCache` on the collection resources, also a cache
  warmer). `MarkdownVersionListener` (`kernel.request` 16, after the router) registers the `md` format on the request
  (static, unless the app maps it), switches `_format` to `md` when `Accept` lists a Markdown type before an HTML one
  (wildcards ignored); on the response, `Vary: Accept` and the WebLink `alternate` link on HTML main requests (the
  `.md` URL, or the page URL when `_format` lands in the query string). `MarkdownEscapingPass` swaps Twig's `autoescape`
  `'name'` (TwigBundle's value without `autoescape_service`) for `[MarkdownEscapingStrategy::class, 'guess']`: an array,
  since the compiled container cannot dump a closure and Twig ignores string callables (Rector's
  `ArrayToFirstClassCallableRector` is skipped there). `LlmsTxtEntry::$markdown` `null` follows the requirement:
  the route options cache stores the option (5th element) and whether the route has a `.md` URL (6th), the toggle is
  applied in `populate()` since the cache does not follow the configuration; a 1.4 cache (4 elements) still works.
