Please use the built-in labels for issues:

| label | means |
|---|---|
| `invalid` / `question` | mis-filed, or needs work before it's actionable |
| `wontfix` / `duplicate` | obsolete — comment must say why, or point at the fix |
| `documentation` | process improvement (docs, testing, CI, build) |
| `enhancement` | feature request or performance improvement |
| `bug` | something isn't working (minor geometry/perf issue, hardening) |
| `severe` | major correctness or performance problem (e.g. significant missing geometry) |
| `critical` | a crash, or app otherwise unusable (e.g. near-OOM heap slowing the browser to >> 2× normal) |

Also:

- **`severe` and `critical` are applied alongside `bug`**, not instead of it (precedent: #87). They're severity, not category.
- **`wontfix` doubles as "delivered, stop tracking"** — the label set has no "completed" bucket, so a comment saying which of the two is meant is mandatory.
