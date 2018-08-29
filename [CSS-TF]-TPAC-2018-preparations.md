
## Baseline alignment

Problem description: aligning complex inline content with the baseline of the text is currently difficult.

* other use cases
  * SVG icons with text https://blog.prototypr.io/align-svg-icons-to-text-and-say-goodbye-to-font-icons-d44b3d7b26b4
* current solutions: tracking dimensions during conversion and setting `style="vertical-align:..."`
* potential replacements:
  * Under/over, sub+supscripts and fractions using nested flexbox. https://codepen.io/daniwiris/pen/JOqvpB
  * Under/over using nested inline-table https://codepen.io/pkra/pen/BYwBXB
* CSS GitHub issue: https://github.com/w3c/csswg-drafts/issues/1339

