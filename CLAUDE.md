# CLAUDE.md

This file provides guidance for Claude Code when working on the LLMs.txt Bundle project.

## Project Overview

LLMs.txt Bundle is a Symfony bundle that builds, dumps and serves an [llms.txt](https://llmstxt.org) file, the way
PrestaSitemapBundle handles sitemaps: listeners of `LlmsTxtPopulateEvent` add the links, a controller serves the file
and a command dumps it.

## Tech Stack

- **Language**: PHP 8.2+
- **Framework**: Symfony 6.4 / 7.x / 8.x: `symfony/config` (`ConfigCache`), `symfony/event-dispatcher` (+ contracts),
  `symfony/filesystem`, `symfony/http-foundation`, `symfony/http-kernel` (kernel events, cache warmers),
  `symfony/routing`, `psr/link`
- **Dev**: `symfony/framework-bundle`, `symfony/dependency-injection` (the bundle class and `DependencyInjection/`:
  registering the bundle needs the framework, installing the package does not), `symfony/twig-bundle`, `twig/twig`
- **Optional**: `symfony/console` (`llms-txt:dump`), `symfony/twig-bundle` (`llms_txt_url()`, `llms_txt_link()`),
  `symfony/web-link` (`discovery.link_header`)

## Repository Structure

```
src/
├── Attribute/          # AsLlmsTxtLinkProvider (class or method, repeatable): adds the llms_txt.link_provider tag
├── Command/            # DumpCommand (llms-txt:dump [target] [--base-url]: llms.txt, and llms-full.txt when enabled),
│                       #   DebugCommand (debug:llms-txt [--strict] [--format=json] [--max-size])
├── Controller/         # LlmsTxtController (two services: llms.txt, llms-full.txt): serves the dumped file, or renders it whole into a php://temp buffer
│                       #   (Content-Length, ETag, 304) before responding
├── Debug/              # @internal, for debug:llms-txt: Inspector (builds the Report), SourceDescriber (the listeners),
│                       #   LinkChecker (counts, duplicates, relative URLs, host, titles), Report, Source, SectionStats,
│                       #   DumpedFile, LinkCheck (read-only results)
├── DependencyInjection/ # WebLinkPass: discovery.link_header needs symfony/web-link and framework.web_link,
│                       #   LinkProviderPass: one LinkProviderListener per llms_txt.link_provider tag,
│                       #   MarkdownEscapingPass: MarkdownEscapingStrategy as Twig's autoescape, with markdown_versions
├── Event/              # LlmsTxtPopulateEvent
├── EventListener/      # RouteOptionsListener (the "llms_txt" route option), LinkProviderListener (one link provider),
│                       #   MarkdownVersionListener (md format, Accept negotiation, Vary, rel="alternate" of the
│                       #   Markdown routes),
│                       #   DiscoveryLinkListener (Link header of HTML pages, through WebLink's "_links")
├── Exception/          # LlmsTxtExceptionInterface and implementations
├── Model/              # Document, Section (links or lazy iterables of links), Link (+ content for llms-full.txt)
├── PHPStan/            # LinkProviderMemberUsageProvider: shipmonk/dead-code-detector keeps the link providers
│                       #   (registered by the root shipmonk.neon, which apps include: it needs the detector)
├── Routing/            # LlmsTxtEntry: the "llms_txt" route option as an object (fromArray() for YAML/XML routes),
│                       #   MarkdownRoutes (@internal: the routes whose "_format" requirement lists "md", cached)
├── Service/            # Generator (+ interface), MarkdownRenderer, FullMarkdownRenderer (+ RendererInterface),
│                       #   Markdown (@internal: inline text, escaping, section order, chunks), Dumper (+ interface),
│                       #   UrlGenerator (absolute URL of the file, for discovery)
├── Twig/               # LlmsTxtExtension (llms_txt_url, llms_txt_link), MarkdownEscapingStrategy (no escaping in *.md.twig)
├── LlmsTxt.php         # The file, route and format names (LlmsTxtBundle repeats them, but needs DI to load)
└── LlmsTxtBundle.php   # Bundle class with configuration tree and service wiring
config/
└── routes.php          # GET|HEAD /llms.txt, /llms-full.txt (404 unless full.enabled)
tests/                  # PHPUnit tests mirroring src/ ("unit" suite), StandaloneTest (the README's "Without the bundle"),
                        #   LlmsTxtBundleTest (the constants it keeps, "bundle" group),
                        #   Functional/ ("functional" suite: LlmsTxtTest, FlatMemoryTest),
                        #   Fixtures/ (TestKernel, PopulateSubscriber, CatalogLinks, PageController (an HTML and Markdown action),
                        #   AttributeRouteLoader, FailingStreamWrapper, FailingPhpStreamWrapper, templates/)
```

## Build & Test Commands

```bash
# Install dependencies
composer install

# Run tests
vendor/bin/phpunit

# Static analysis (level: max)
vendor/bin/phpstan analyse

# Code style check
vendor/bin/php-cs-fixer fix --dry-run --diff

# Code style fix
vendor/bin/php-cs-fixer fix

# Code modernization check
vendor/bin/rector process --dry-run

# composer.json validation + normalization check
composer validate --strict
composer normalize --dry-run

# composer.json normalization fix
composer normalize
```

## Architecture Notes

The architecture notes live in the topic rules below.

## Coding Conventions

- Strict types everywhere: `declare(strict_types=1)` in all PHP files
- PSR-4 autoloading under `Silarhi\LlmsTxtBundle\`
- Code style enforced by PHP-CS-Fixer (`.php-cs-fixer.dist.php`) — uses `@Symfony` and `@Symfony:risky` rulesets
- Static analysis enforced by PHPStan (`phpstan.neon`) at **level max**
- Code modernization managed by Rector (`rector.php`) — targets PHP 8.2+, includes deadCode, codeQuality, and
  typeDeclarations rulesets. `RenameClassRector` is skipped: Symfony 8.1 moves the bundle classes to
  `DependencyInjection\Kernel`, which 6.4 and 7.x do not have.

## Releases

Lightweight tag `vX.Y.Z` on `origin/main` once CI is green, with a GitHub release whose notes follow the
`CHANGELOG.md` entry. Packagist updates from the GitHub hook.

## Topic Rules

Detailed conventions live in `.claude/rules/` and load automatically when a matching file is read. When planning or
starting something new before opening such a file, read the rule first.

| Rule                   | Covers                                                    | Loads with                                                        |
| ---------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| `rendering.md`         | Flat memory, controller buffer, dumper, llms-full.txt     | `src/{Service,Controller,Model}`, `DumpCommand`, their tests      |
| `link-providers.md`    | `#[AsLlmsTxtLinkProvider]`, `LinkProviderPass`, dead code | `src/{Attribute,Event,PHPStan}`, `LinkProvider*`, `shipmonk.neon` |
| `route-options.md`     | The `llms_txt` route option and its cache                 | `RouteOptionsListener`, `LlmsTxtEntry`, their tests               |
| `markdown-versions.md` | `md` format, Accept negotiation, Markdown escaping        | `MarkdownVersionListener`, `src/Routing`, `MarkdownEscaping*`     |
| `debug-command.md`     | `debug:llms-txt` and the `Debug\` classes                 | `src/Debug`, `DebugCommand`, their tests                          |
| `discovery.md`         | Link header, WebLink, Twig functions                      | `DiscoveryLinkListener`, `WebLinkPass`, `LlmsTxtExtension`        |
| `bundle.md`            | Bundle configuration and optional services                | `src/LlmsTxtBundle.php`, `src/DependencyInjection`, `TestKernel`  |
| `exceptions.md`        | Domain exceptions and when they are thrown                | `src/Exception`, the classes throwing them                        |
| `ci.md`                | Laminas matrix, extra checks, docs workflow, pnpm         | `.github`, `.laminas-ci.json`, `phpstan.neon`, `composer.json`    |
| `dependencies.md`      | Version ranges, `bump:tools`                              | `composer.json`, `renovate.json`                                  |
| `documentation.md`     | What to update for public API, CHANGELOG entries          | `docs/src`, `README.md`, `CHANGELOG.md`                           |

Applies everywhere, even outside those paths:

- **Framework optional**: keep `src/` outside `LlmsTxtBundle.php` and `DependencyInjection/` free of DI and
  Config-definition APIs, and of the `LlmsTxtBundle` constants (use `LlmsTxt`) (see `ci.md`).
- **Memory stays flat**: never collect links or chunks into an array (see `rendering.md`).
- **Public API** changes update `docs/`, the PHPDoc and `CHANGELOG.md` (see `documentation.md`).
- **Optional services** are registered with `class_exists()`, not `ContainerBuilder::willBeAvailable()` (see
  `bundle.md`).
