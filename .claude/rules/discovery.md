---
paths:
    - 'src/EventListener/DiscoveryLinkListener.php'
    - 'src/DependencyInjection/WebLinkPass.php'
    - 'src/Service/UrlGenerator.php'
    - 'src/Twig/LlmsTxtExtension.php'
    - 'tests/EventListener/DiscoveryLinkListenerTest.php'
    - 'tests/DependencyInjection/WebLinkPassTest.php'
    - 'tests/Service/UrlGeneratorTest.php'
    - 'tests/Twig/LlmsTxtExtensionTest.php'
    - 'docs/src/content/docs/guides/discovery.md'
    - 'docs/src/content/docs/reference/routes.mdx'
---

# Discovery

- **Discovery** goes through WebLink: `DiscoveryLinkListener` (priority 8) adds a link to the request's `_links`, which
  WebLink's `AddLinkHeaderListener` (priority 0) serializes with the other links. Only successful HTML main requests
  (not XHR, Turbo Frames, redirects, errors, other formats).
