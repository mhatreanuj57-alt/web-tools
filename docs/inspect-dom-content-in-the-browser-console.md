# Inspect DOM content in the browser console

## Find images missing alt attributes

On your own test page run `document.querySelectorAll("img:not([alt])").length`.

Review each match. An intentionally empty decorative alt attribute is present and will not be counted.

## List heading levels

Run `Array.from(document.querySelectorAll("h1,h2,h3,h4,h5,h6"), h => h.tagName)`.

Look for jumps such as H2 to H4 and inspect whether a parent heading is missing.

## Spot duplicate IDs

Run `const ids = Array.from(document.querySelectorAll("[id]"), e => e.id)` then `[...new Set(ids.filter((id,i) => ids.indexOf(id) !== i))]`.

An empty array means no repeated IDs in the queried document. Shadow roots require separate checks.

## Read the declared language

Run `document.documentElement.lang`.

An empty string indicates no language value on the root element. Compare any returned tag with the primary page language.

## Measure horizontal overflow

Run `document.documentElement.scrollWidth - document.documentElement.clientWidth` before and after narrowing the window.

A positive difference measures extra horizontal pixels. Inspect fixed-width children before hiding overflow.
