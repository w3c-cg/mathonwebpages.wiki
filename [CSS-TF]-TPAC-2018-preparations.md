> Note to editors: please add to the bottom until we re-organize.

## Baseline alignment

### Problem description 

Aligning complex inline content with the baseline of the text is currently difficult.

### non-equation use cases

* SVG icons with text https://blog.prototypr.io/align-svg-icons-to-text-and-say-goodbye-to-font-icons-d44b3d7b26b4
* aligning an inline table/grid with the baseline at a particular row of the grid.

### current approaches 

The dominant solution is to track dimensions and set `style="vertical-align:..."`

### potential simplifcations

Demos

* Under/over, sub+supscripts and fractions using nested flexbox. https://codepen.io/daniwiris/pen/JOqvpB
* Under/over using nested inline-table https://codepen.io/pkra/pen/BYwBXB
* CSS GitHub issue for align-at-child https://github.com/w3c/csswg-drafts/issues/1339

CSS Inline Layout Module Level 3's `alignment-baseline: alphabetic` might be a path towards this feature, https://www.w3.org/TR/css-inline-3/#propdef-alignment-baseline (in the [draft of 2018-08-08](https://www.w3.org/TR/2018/WD-css-inline-3-20180808/#alignment-baseline-property)).

## Stretchy constructions 

### Problem description 

Stretchy constructions (primarily of [brackets](https://en.wikipedia.org/wiki/Bracket)) are a common typographic feature but currently very difficult to do via CSS.

### other use cases

* https://en.wikipedia.org/wiki/Bracket#Types_and_uses
* https://macrotypography.blogspot.com/2015/11/curly-braces.html
* https://graphicdesign.stackexchange.com/questions/4819/whats-the-best-way-to-make-a-curly-brace-used-for-grouping-items-together
* https://books.google.de/books?id=LFc3DQAAQBAJ&lpg=PA46&ots=vs7rJgfz16&dq=curly%20brace%20typography&pg=PA45#v=onepage&q&f=false

### current approaches

The typical solution is to track dimensions and manually place boxes with individual glyphs or insert SVG elements with custom dimensions.

### Drawbacks

The boxes can easily misalign due to rounding errors, zoom, etc.

### potential approaches

* Vertical stretchy construction with only 2-3 parts (with webfonts).  https://codepen.io/pkra/pen/aLjGxZ
* Traditional vertical construction (switching between fonts/glyphs and stretchy construction) using element/container queries, CSS (with webfonts). https://codepen.io/pkra/pen/gvvagd
* CSS borders (no webfonts)
  * Horizontal (single-element) stretchy brace using CSS radial gradients. https://codepen.io/lrenhrda/pen/hkLIe

* unexplored ideas 
  * Leveraging variable fonts
  * Houdini custom paint

### related problems

A notable related difficulty: in traditional (print) layout, capable fonts will ship several glyphs of different sizes and only switch to a general stretchy construction when the dimension of the child container is too great for these glyphs. 

Automating this kind of switch is not possible with CSS right now (without element queries). In particular, with such an approach the height and width of the stretchy construction will depend on the dimensions of the children.


## Enclosures

Equation layout often uses enclosures to style content.

Examples:

* (US) long division notation
* actuarial sign ([wiki](https://en.wikipedia.org/wiki/Actuarial_notation))  
* phase-or-angle 
* radical/root
* strike through lines (updiagonal, downdiagonal, vertical, horizontal)
* strike through arrows (various kinds)
* madruwb (Arabic factorial)

TeX/LaTeX packages provide an infinite variation of such designs and MathML proivdes the menclose element alongside an (open-ended) list of attrbute names (including the above as well as various borders).

Most of these are relatively easily realized using CSS, however aligning borders across (pseudo) elements causes issues, making these solutions brittle.

A particular problem are diagonal strike through arrows and generally centering strike throughs.

## Roots

While formally a special case of enclosures, roots are special in that they can also come with an additional index (cube root etc). This poses additional complications.

## Accents and decorators

For example, arrow over a variable.

Inherits the problems of the stretches with the addition that the symbol is close to the variable.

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



## Center-line alignment

### Problem statement

Center-line alignment is in some ways a more advanced case of baselinen alignment.

Traditional (print) equation layout engines have a concept of a "math axis" or similar which provides important information for equation layout.

The typical example is to ensure that a minus sign aligns with the fraction line or with the middle of an equality sign. Another example is the alignment of the minus sign or equal sign with the tip of a stretchy curly bracket (used in piece-wise functions).

### non-equation use cases

As the name "math axis" suggests, this is fairly specific to equation layout.

### current approaches 

The dominant solution is to track dimensions and set `style="vertical-align:..."`; this is combined with webfonts that ensure glpyh and font metrics work out.

### potential simplications

CSS Inline Layout Module Level 3 has `alignment-baseline: mathematical` https://www.w3.org/TR/css-inline-3/#propdef-alignment-baseline (in the [draft of 2018-08-08](https://www.w3.org/TR/2018/WD-css-inline-3-20180808/#alignment-baseline-property)).

