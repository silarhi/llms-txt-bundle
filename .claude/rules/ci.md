---
paths:
    - '.github/**'
    - '.laminas-ci.json'
    - 'phpstan.neon'
    - 'phpunit.xml.dist'
    - 'composer.json'
    - 'package.json'
    - 'pnpm-workspace.yaml'
    - 'docs/package.json'
    - 'docs/pnpm-workspace.yaml'
    - '.husky/**'
---

# CI/CD

- Uses **Laminas CI Matrix Action** (`.github/workflows/continuous-integration.yml`)
- PHPStan runs in the matrix (lowest PHP, latest dependencies) and on the latest PHP ("PHPStan on the latest PHP" in `.laminas-ci.json`): ignore an error inline with `@phpstan-ignore`, or in `phpstan.neon` with `reportUnmatched: false` when only one of the two setups reports it
- Configured extensions: `pcov`
- Ignores PHP platform requirements for PHP 8.4, 8.5 and 8.6 (`ignore_php_platform_requirements`); PHPUnit is
  excluded on 8.6, README Linting everywhere
- Additional checks (`.laminas-ci.json`), on lowest PHP with latest dependencies:
  `composer validate --strict && composer normalize --dry-run --diff`, and "PHPUnit without the bundle dependencies":
  it removes `symfony/framework-bundle`, `symfony/twig-bundle` and `symfony/dependency-injection`, then runs the `unit`
  suite without the `bundle` group (the `DependencyInjection/` tests, `LlmsTxtBundleTest`). The `functional` suite (its
  kernel needs the framework) is left out. Keep `src/` outside `LlmsTxtBundle.php` and `DependencyInjection/` free of
  DI and Config-definition APIs, and of the `LlmsTxtBundle` constants (use `LlmsTxt`): applications without a kernel
  build the services by hand
- The `main` ruleset requires the `CI passed` job; coverage is published to the `badges` branch
- Runs on: `ubuntu-latest`
- Documentation site (`.github/workflows/docs.yml`): the reusable `silarhi/docs-kit` workflow builds `docs/` when it
  changes (pull requests and `main`), with GitHub Pages permissions to deploy it from `main`
- pnpm is the package manager (root for the git hooks, `docs/` for the site, each with its own lockfile): its version is pinned by `packageManager` in `package.json`, and `pnpm-workspace.yaml` lists the dependencies allowed to run install scripts (`allowBuilds`; pnpm fails the install on a new unlisted one).
