---
"@biomejs/biome": patch
---

Fixed [#13386](https://github.com/biomejs/biome/issues/13386): the Markdown parser no longer reports "Expected a list item" when a list inside a blockquote inside a list item ends with a fenced code block and is followed by a blank line and the next item of the outer list.
