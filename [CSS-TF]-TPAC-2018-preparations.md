
## Baseline alignment

Problem description: aligning complex inline content with the baseline of the text is currently difficult.

* other use cases
  * SVG icons with text https://blog.prototypr.io/align-svg-icons-to-text-and-say-goodbye-to-font-icons-d44b3d7b26b4
* current solutions: tracking dimensions during conversion and setting `style="vertical-align:..."`
* potential approaches:
  * Under/over, sub+supscripts and fractions using nested flexbox. https://codepen.io/daniwiris/pen/JOqvpB
  * Under/over using nested inline-table https://codepen.io/pkra/pen/BYwBXB
* CSS GitHub issue: https://github.com/w3c/csswg-drafts/issues/1339

## Stretchy constructions 

Problem description: stretchy constructions are very difficult to do via CSS. 
* other use cases
  * text layout
* potential approaches
  * Vertical stretchy construction in pure CSS (with webfonts).  https://codepen.io/pkra/pen/aLjGxZ
  * Traditional vertical construction (switching between fonts/glyphs and stretchy construction) using element/container queries, CSS (with webfonts). https://codepen.io/pkra/pen/gvvagd
  * Horizontal (single-element) stretchy brace using CSS radial gradients. https://codepen.io/lrenhrda/pen/hkLIe
  * CSS borders (no webfonts)
  * [Houdini]
  * [variable fonts]

## Enclosures


## Roots


## Larger questions

* where does CSS WG draw the line? Where do we draw the line?
  * do we just consider "you can do it" or "you can do it well/convenient/nicely"?
    * what popular solution works, let's make it better.
  * there's a question of accessibility for developers
    * e.g., a textbook publisher. can we expect them to write or re-use a Houdini component?
* Zoom-in problems, especially when stitching before::main::after

## other notes

* italic correction
* baseline alignment in sub/upscripts
* dpvc's list
  * Ability to align a stack of boxes on the baseline of any one of them.
  * Ability to shift boxes horizontally from a centered position (similar to vertical-align, but for moving boxes from their natural horizontal position, with corresponding changes to the bounding box (unlike relative positioning, which doesn't change the bounding box).
  * Ability to position the baseline of a box relative to the top/bottom of another (or at least the containing) box.
  * Ability to make CSS selections based on vertical or horizontal size of a box (like media queries, but for arbitrary box, not just the window)
  * Ability to make CSS selections based on text content of an element (e.g., to handle the operator dictionary defaults for <mo> elements).

