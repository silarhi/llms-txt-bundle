---
paths:
    - 'src/Debug/**'
    - 'src/Command/DebugCommand.php'
    - 'tests/Debug/**'
    - 'tests/Command/DebugCommandTest.php'
    - 'docs/src/content/docs/guides/debug.md'
    - 'docs/src/content/docs/reference/commands.mdx'
---

# debug:llms-txt

- **`debug:llms-txt` only reads options and prints**: `Debug\Inspector` builds the `Report` (read-only objects,
  `JsonSerializable` for `--format=json`). It builds the document up to three times (checks, llms.txt size,
  llms-full.txt size): links given as generators can be read once. `SourceDescriber` reads
  `getListeners(LlmsTxtPopulateEvent::class)` and unwraps the debug mode's `WrappedListener`; `LinkChecker` reads
  every link once and keeps the URLs (not the links) to find duplicates. The `Debug\` classes are `@internal`.
