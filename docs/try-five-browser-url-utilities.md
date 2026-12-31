# Try five browser URL utilities

## Resolve a relative asset

Try `new URL("../img/icon.svg", "https://example.org/docs/start/").pathname`.

Expect `/docs/img/icon.svg`. A trailing slash makes start a directory for path resolution.

## Keep repeated filters

Try `new URLSearchParams("tag=css&tag=js").getAll("tag")`.

Expect both values in insertion order. Calling get alone returns only css.

## Encode a literal plus sign

Try `new URLSearchParams({q: "C++ basics"}).toString()`.

Expect `q=C%2B%2B+basics`. Literal plus signs become percent escapes while the space becomes a plus.

## Read an anchor independently

Try `new URL("https://example.org/?p=2#intro").hash`.

Expect `#intro`. The query stays in the search property and does not appear in this result.

## Compare normalized origins

Try `new URL("https://EXAMPLE.org:443/a").origin`.

Expect `https://example.org`. The default HTTPS port disappears from the serialized origin.
