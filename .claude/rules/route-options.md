---
paths:
    - 'src/EventListener/RouteOptionsListener.php'
    - 'src/Routing/LlmsTxtEntry.php'
    - 'tests/EventListener/RouteOptionsListenerTest.php'
    - 'tests/Routing/LlmsTxtEntryTest.php'
    - 'tests/Fixtures/AttributeRouteLoader.php'
    - 'docs/src/content/docs/guides/route-options.md'
    - 'docs/src/content/docs/reference/attributes.mdx'
---

# Route options

- **Route options are cached.** `RouteOptionsListener` loads the route collection (every attribute, YAML or XML route
  file: the router does not keep it in production) only to build `%kernel.build_dir%/llms_txt_routes.php`, a
  `ConfigCache` tracking the collection's resources like the router's own cache. It is also an optional cache warmer.
  URLs are still generated per request (they depend on the request context). Without the cache factory and directory
  (the 2-argument constructor), or when the file cannot be written, it reads the collection as before.

## Common Patterns

- **Static pages**: `options: ['llms_txt' => new LlmsTxtEntry(title: …, description: …, section: …)]` on the route;
  the array form (`{title, description, section}`) for YAML/XML routes, both validated by `LlmsTxtEntry`.
