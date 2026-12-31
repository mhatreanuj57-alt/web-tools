# Inspect DOM content in the browser console

## Find images missing alt attributes

On your own test page run `document.querySelectorAll("img:not([alt])").length`.

Review each match. An intentionally empty decorative alt attribute is present and will not be counted.
