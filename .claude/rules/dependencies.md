---
paths:
    - 'composer.json'
    - 'renovate.json'
---

# Dependency Constraints

- **Integration libraries** (`symfony/*`) keep **wide version ranges** (`^6.4 || ^7.0 || ^8.0`) so the CI matrix
  genuinely tests from the lowest to the latest supported versions. Never bump their floors to the installed version.
- **QA tools** (php-cs-fixer, phpstan/\*, phpunit, rector, composer-normalize) are bumped via `composer bump:tools`.
- `config.bump-after-update` is left out on purpose: it bumps **all** dev dependencies after every `composer update`,
  integration libraries included — do not add it.
