# Docs: rules for editing

These rules apply to anyone, person or agent, who adds to or changes anything under `docs/`.

## All docs

- Links between docs use relative paths, e.g. `[data model](spec/data-model.md#entry)`.
- Use GitHub-flavoured Markdown only.
- Draw diagrams in Mermaid.

## Spec (`docs/spec/`)

- The spec is the source of truth for what gets built. The wiki is written from it.
- Requirements state what users can do, not how the interface does it.
- Write for people as well as agents.
- Each requirement has an ID made of its file’s prefix and a three-digit number, starting at 001. Prefixes: `USR`, `APP`, `WEB`, `DAT`, `ING`, `RET`, `BE`, `SYN`.
- Each requirement has acceptance criteria that a test or a reviewer can check.
