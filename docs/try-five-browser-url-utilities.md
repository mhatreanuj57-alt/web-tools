# Try five browser URL utilities

## Resolve a relative asset

Try `new URL("../img/icon.svg", "https://example.org/docs/start/").pathname`.

Expect `/docs/img/icon.svg`. A trailing slash makes start a directory for path resolution.

## Keep repeated filters

Try `new URLSearchParams("tag=css&tag=js").getAll("tag")`.

Expect both values in insertion order. Calling get alone returns only css.
