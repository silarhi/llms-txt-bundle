# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.2] - Unreleased

### Fixed

- `llms-txt:dump` gives the new file the default permissions when it cannot read those of the previous one: it used to write it with no permissions at all (`0000`).

## [1.6.1] - 2026-11-27

### Fixed

- `debug:llms-txt` names a listener given as a string (`'App\Listener::populate'`, a function name) as is: it appended `::__invoke`.

## [1.6.0] - 2026-11-27

### Added

- `Silarhi\LlmsTxtBundle\LlmsTxt` holds the names of the files, routes and format (`FILENAME`, `FULL_FILENAME`, `ROUTE`, `FULL_ROUTE`, `MARKDOWN_FORMAT`): `LlmsTxtBundle` keeps its constants, but loading the bundle class needs `symfony/dependency-injection`.

### Changed

- `symfony/framework-bundle` is no longer required: the package requires the components its classes use (`symfony/config`, `symfony/event-dispatcher`, `symfony/filesystem`, `symfony/http-foundation`, `symfony/http-kernel`, `symfony/routing`, `psr/link`), and `conflict` keeps `symfony/framework-bundle` and `symfony/dependency-injection` at 6.4+. Registering the bundle still needs the framework; an application without it builds the generator, the renderers, the dumpers and the controller by hand, see [Without the bundle](https://llms-txt-bundle.silarhi.dev/getting-started/installation/#without-the-bundle).

## [1.5.1] - 2026-11-26

### Added

- A usage provider for [shipmonk/dead-code-detector](https://github.com/shipmonk-rnd/dead-code-detector), which reported the link providers as dead code: include `vendor/silarhi/llms-txt-bundle/shipmonk.neon` in your PHPStan configuration. It keeps the methods carrying `#[AsLlmsTxtLinkProvider]`, and the `__invoke()` method or the one `method` names of a class carrying it.

### Fixed

- `debug:llms-txt` accepts a `--max-size` given as an integer, as code passes it (`$tester->execute(['--max-size' => 524288])` in a `CommandTester`, an `ArrayInput`): only a string was accepted.

## [1.5.0] - 2026-11-26

### Added

- `#[AsLlmsTxtLinkProvider(section: 'Products')]` registers a method returning the links of a section, without writing a `LlmsTxtPopulateEvent` listener: on a method (one service can feed several sections), or on a class for its `__invoke()` method. A `priority` orders providers and listeners together. The attribute adds the `llms_txt.link_provider` tag, which services can also carry by hand. An invalid provider fails with `InvalidLinkProviderException`.
- `llms-full.txt`, the Markdown of the pages: `Link` takes a `content` (a string, or a closure returning a string or an iterable of strings, only called when that file is rendered), and the file lists each page with a content under its title and its source URL. `full: true` enables it: `GET /llms-full.txt` (in `routes.php`, `404` while disabled), and `llms-txt:dump` writes it next to `llms.txt`.
- Markdown versions of the pages, with `markdown_versions: true`: a route whose `_format` requirement lists `md` (`requirements: ['_format' => 'html|md']`) answers Markdown at its `.md` URL, and to an `Accept` header preferring `text/markdown` to `text/html`, without `{_format}` in its path too. The bundle registers the `md` request format (`text/markdown`), adds `Vary: Accept`, links the HTML page to its Markdown version (`rel="alternate"`, through WebLink), and stops Twig from escaping HTML in the `*.md.twig` templates. The link of a route carrying an `llms_txt` option points to its `.md` URL; `LlmsTxtEntry` takes `markdown: true` or `false` to force or prevent it.
- `debug:llms-txt` lists the sources of the links (route options, link providers, listeners) with their priority, the sections and the size of the files, and warns about duplicate or relative URLs, another host, empty titles or sections, and a file over `--max-size` (1 MiB by default). `--strict` fails on a warning, `--format=json` for a CI.

## [1.4.0] - 2026-10-29

### Security

- The `/llms.txt` responses carry `X-Content-Type-Options: nosniff`.

## [1.3.0] - 2026-10-12

### Changed

- Generating the file no longer loads the application's whole route collection on every request: the routes carrying the `llms_txt` option are cached in `%kernel.build_dir%/llms_txt_routes.php`, next to the compiled routes and invalidated with them (a route file change rebuilds it in debug). `cache:warmup` writes it, so a read-only build directory works. With 1,000 attribute routes carrying the option, `/llms.txt` is generated 9 times faster when not dumped (15.9 ms to 1.8 ms), 38 times with 10,000 (720 ms to 19 ms). An invalid option still fails the requests of the file, not the warmup.
- `symfony/web-link` is an optional dependency: only the `Link` header of `discovery.link_header` (off by default) needs it. Run `composer require symfony/web-link` if you enable that option, or if your application uses WebLink itself (the `preload()` or `link()` Twig functions, `AbstractController::addLink()`…) without requiring it: it no longer comes with the bundle. Enabling `link_header` without it fails when the container builds.

## [1.2.0] - 2026-10-05

### Added

- `Silarhi\LlmsTxtBundle\Routing\LlmsTxtEntry`, the `llms_txt` route option as an object: `options: ['llms_txt' => new LlmsTxtEntry(title: 'CGU', section: Section::OPTIONAL)]` in a `#[Route]` attribute, typed and checked by the IDE and static analysis instead of an array whose typos only failed at render time. An empty title or section fails as soon as the routes load. The array form stays for the routes YAML or XML declare.

## [1.1.1] - 2026-10-05

### Changed

- The file renders about 2.3 times faster, the memory unchanged (200,000 links: 615 ms to 266 ms on the fly, 588 ms to 262 ms dumped). The renderer yielded one chunk per link, and PHP file streams do not buffer writes: the controller buffer and the dumped file took one write and one hash update per line. Lines are now batched into chunks of about 64 KiB, and the controller sends its buffer by 64 KiB instead of 8 KiB.
- The whitespace of titles and descriptions only goes through the regex when there is something to collapse, Unicode spaces included.

## [1.1.0] - 2026-10-05

### Added

- On-the-fly responses carry a `Content-Length` and an `ETag`, and answer `304 Not Modified` to a matching `If-None-Match`. The dumped file answers `304` too.

### Fixed

- The controller rendered the file while sending it: a `LlmsTxtPopulateEvent` listener failing half way (a URL that cannot be generated, a lost database connection…) left a truncated `200` in the caches. The file is now rendered whole before the response starts, into a `php://temp` buffer that spills to a temporary file past 256 KiB: a failure becomes an error page, and the memory stays flat.

## [1.0.0] - 2026-10-05

### Added

- `LlmsTxtPopulateEvent`: its listeners add the links of the [llms.txt](https://llmstxt.org) file, the way `SitemapPopulateEvent` fills a sitemap.
- The `llms_txt` route option (`title`, `description`, `section`) adds static pages without a listener.
- `GET /llms.txt` (`@LlmsTxtBundle/config/routes.php`) serves the dumped file when there is one and builds it on the fly otherwise; `llms-txt:dump [target] [--base-url]` writes it atomically.
- `Document::addLinks()` takes an iterable read only while the file is rendered: with a generator, the memory stays flat whatever the number of links.
- Discovery: the `llms_txt_link()` and `llms_txt_url()` Twig functions, and an opt-in `Link` header on HTML pages through WebLink (`discovery.link_header`).

[1.6.2]: https://github.com/silarhi/llms-txt-bundle/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/silarhi/llms-txt-bundle/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/silarhi/llms-txt-bundle/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/silarhi/llms-txt-bundle/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/silarhi/llms-txt-bundle/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/silarhi/llms-txt-bundle/releases/tag/v1.0.0
