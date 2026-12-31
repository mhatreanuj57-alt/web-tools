# Inspect DOM content in the browser console

## Find images missing alt attributes

On your own test page run `document.querySelectorAll("img:not([alt])").length`.

Review each match. An intentionally empty decorative alt attribute is present and will not be counted.

## List heading levels

Run `Array.from(document.querySelectorAll("h1,h2,h3,h4,h5,h6"), h => h.tagName)`.

Look for jumps such as H2 to H4 and inspect whether a parent heading is missing.
