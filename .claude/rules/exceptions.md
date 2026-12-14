---
paths:
    - 'src/Exception/**'
    - 'src/Service/RendererInterface.php'
    - 'src/Service/*MarkdownRenderer.php'
    - 'src/Service/DumperInterface.php'
    - 'src/Routing/LlmsTxtEntry.php'
    - 'src/EventListener/RouteOptionsListener.php'
    - 'src/DependencyInjection/LinkProviderPass.php'
    - 'src/EventListener/LinkProviderListener.php'
    - 'docs/src/content/docs/reference/services.mdx'
---

# Domain Exceptions

| Exception                      | Thrown when                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------- |
| `MissingTitleException`        | The document has no title (`llms_txt.title` unset and no listener sets it)      |
| `InvalidRouteOptionException`  | A route's `llms_txt` option is invalid, or set on a route that needs parameters |
| `InvalidLinkProviderException` | A `llms_txt.link_provider` tag is invalid, or its provider returns no iterable  |

All implement `LlmsTxtExceptionInterface`.
