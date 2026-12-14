---
paths:
    - 'src/LlmsTxtBundle.php'
    - 'src/LlmsTxt.php'
    - 'src/DependencyInjection/**'
    - 'tests/LlmsTxtBundleTest.php'
    - 'tests/DependencyInjection/**'
    - 'tests/Fixtures/TestKernel.php'
    - 'docs/src/content/docs/reference/configuration.mdx'
    - 'docs/src/content/docs/getting-started/configuration.md'
    - 'docs/src/content/docs/reference/services.mdx'
---

# Bundle wiring

- **Optional services** are registered with `class_exists()`, not `ContainerBuilder::willBeAvailable()`: the latter
  ignores packages that are dev dependencies of the root package, which they are in this bundle's own test suite.

## Common Patterns

- **Bundle configuration**: all options are defined in `LlmsTxtBundle::configure()` and wired in
  `LlmsTxtBundle::loadExtension()`.
