# TunneLyra Implementation Tasks

## Remaining in the requested foundation scope

- [ ] Complete Part 5's full configuration schema, per-key validation, built-in defaults, and invalid-value fallback behavior across every supported setting.
- [ ] Implement database and cache connection-string parsing, scheme-to-driver resolution, TLS options, and safe credential redaction.
- [ ] Implement the complete legacy-key migration and automatic movement of shared sections and credentials to their owning area files, preserving effective values and backups.
- [ ] Integrate configuration loading with startup, command-line and environment precedence, generated secrets, atomic writes, and file watching when the dependent startup parts are implemented.
- [ ] Complete config path overrides and runtime directory selection as part of the server startup flow; current path helpers provide platform defaults only.

## Deferred to later implementation parts

- [ ] Implement AI.md PARTS 6-33, 34, and 35 as required by SPEC.md and IDEA.md, following PLAN.AI.md's dependency order; PART 36 is not activated.
