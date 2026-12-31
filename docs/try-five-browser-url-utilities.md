# Try five browser URL utilities

## Resolve a relative asset

Try `new URL("../img/icon.svg", "https://example.org/docs/start/").pathname`.

Expect `/docs/img/icon.svg`. A trailing slash makes start a directory for path resolution.
