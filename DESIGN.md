# How muzez is built

Covers v prefix for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Numeric pre-release identifiers compare numerically, others lexically, so this case is handled explicitly.
