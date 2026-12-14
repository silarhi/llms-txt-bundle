---
paths:
    - 'src/Attribute/**'
    - 'src/Event/**'
    - 'src/DependencyInjection/LinkProviderPass.php'
    - 'src/EventListener/LinkProviderListener.php'
    - 'src/PHPStan/**'
    - 'shipmonk.neon'
    - 'tests/DependencyInjection/LinkProviderPassTest.php'
    - 'tests/EventListener/LinkProviderListenerTest.php'
    - 'tests/PHPStan/**'
    - 'tests/Fixtures/CatalogLinks.php'
    - 'tests/Fixtures/PopulateSubscriber.php'
    - 'docs/src/content/docs/guides/link-providers.md'
    - 'docs/src/content/docs/guides/event-listener.md'
    - 'docs/src/content/docs/reference/attributes.mdx'
    - 'docs/src/content/docs/reference/document.mdx'
---

# Link providers and dead code detection

- **Link providers are event listeners.** `#[AsLlmsTxtLinkProvider]` (autoconfigured in `loadExtension()`, the
  reflector typed `ReflectionClass|ReflectionMethod` since Symfony reads the targets from it) only adds the
  `llms_txt.link_provider` tag `{section, method, priority}`. `LinkProviderPass` (before optimization, after the
  autoconfiguration, before `RegisterListenersPass`) validates each tag and registers a `LinkProviderListener` tagged
  `kernel.event_listener` with the provider's priority: providers and hand-written listeners share one order. The
  provider is a `Closure::fromCallable()` definition; the listener checks the result is iterable, not each link.
- **Dead code detection.** `PHPStan\LinkProviderMemberUsageProvider` (a `ReflectionBasedMemberUsageProvider`) marks
  the methods carrying `#[AsLlmsTxtLinkProvider]` as used, and on a class carrying it the method it names
  (`__invoke` by default, compared case-insensitively). `shipmonk.neon` registers it; the bundle's own `phpstan.neon`
  includes it, since phpstan/extension-installer only registers the dependencies' extensions. Its rule test reads
  `tests/PHPStan/Data/`, excluded from PHPStan and Rector. Tags set by hand stay invisible to the detector.

## Common Patterns

- **Adding links**: `#[AsLlmsTxtLinkProvider(section: …)]` on a method returning `iterable<Link>` (a generator for
  large sections); a `LlmsTxtPopulateEvent` listener to change the document itself, which calls
  `$event->getDocument()->addLinks($section, $generator)`, `addLink()` only for a handful of links.
