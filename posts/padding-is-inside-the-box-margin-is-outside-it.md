---
title: Padding is inside the box, margin is outside it
created: 2026-11-30
modified: 2026-12-02
draft: true
sources:
  - https://developer.mozilla.org/en-US/docs/Glossary/Inline-level_content
  - https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Introduction_to_the_CSS_box_model
  - https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing
  - https://developer.mozilla.org/en-US/docs/Web/CSS/margin
  - https://developer.mozilla.org/en-US/docs/Web/CSS/padding
  - https://tailwindcss.com/docs/padding
---

Today I learned that `padding` and `margin` are not two ways to write the same gap. One is part of the element, the other is space between elements — and which one you reach for decides what the box _is_, not just how far apart things look.

I learned it the slow way: from a `py-12` of my own that looked harmless and quietly broke a tooltip.

# One is the box, the other is around it

Every element is a stack of boxes: content, padding, border, margin.

```text
margin
  └—— border └—— padding └—— content ┘
```

`padding` sits **inside** the border. It belongs to the element: a background paints through it, a border wraps it, a click lands on it, and `getBoundingClientRect()` includes it. `margin` sits **outside** the border and belongs to nobody — nothing is painted there, nothing is clickable, and the next element’s margin may collapse into it.

That is the whole distinction, and it means the two are not interchangeable whenever _anything other than the eye_ reads the box.

# The `py-12` that cost me a tooltip

I had a decorative link wrapping a single glyph:

```html
<a href="/index.png" class="py-12">𖥸</a>
```

It looked like vertical breathing room around the glyph. It was actually a 124px-tall box around 28px of text, because vertical padding on an inline element doesn’t push the line apart — it overflows and inflates the border box.

Nothing looked wrong on the page. What broke was everything that measures the element:

* the tooltip I anchor to that box appeared ~100px above the glyph;
* the hover target was four times the height of the thing you aim at;
* and the 96px it added was spacing pretending to be padding, so it couldn’t collapse or be overridden like a margin.

The fix moved the space outside the box and shrank the box to its content:

```html
<a href="/index.png" class="my-12 block w-fit">𖥸</a>
```

`my-12` is now the gap, and the box is the glyph again.

# Which one owns the space

The rule I’ve ended up with is short: **space between siblings is margin (or `gap`/`space-y` on the parent); space inside something you can see or hit is padding.**

| The space is… | Use | Why |
|---|---|---|
| Between two rows of a list | Parent `gap` / `space-y`, or `divide-y` for a hairline | One owner for the gap, no double counting |
| Inside a card that has a background or border | `padding` | The paint has to reach the edge; that’s what padding is |
| Making an icon button comfortable to click | `padding` | Hit area is the border box |
| Lifting an element off its neighbours | `margin` | Nothing should be painted in that space |
| Around a glyph that must stay hug-tight (tooltip anchor, hover tint, scroll target) | `margin`, plus `w-fit` / `inline-block` | The box has to stay the size of the content |

The failure mode is subtler than “wrong utility used”. It’s **two owners for one gap**:

```html
<div class="mt-12 pt-8">…</div>
```

Nothing paints in that `pt-8`, so 80px of gap is now declared twice, in two places, and changing one of them changes nothing you can see until it does. Same shape: a component whose padding only makes sense when a _parent_ draws dividers. The list should own the divider, the card should own its padding.

# Two details worth keeping

**Vertical padding on inline elements.** For `display: inline`, padding-block paints outside the line box without moving lines apart. The visual result is overlapping backgrounds, and the measured result is a box taller than the text. If you need vertical padding, you need `inline-block`, `block` or `flex` first.

**Margins collapse; padding does not.** Two stacked siblings’ margins merge into the larger of the two. That’s usually why a gap “disappears” near a container edge — and why `padding-top` on the container is the standard fix when you actually want the space held open. But it’s also why margin is the honest owner between siblings whose spacing you want to be _shared_ rather than _added_.

# How I check a page now

A quick pass that found five real cases on my own site, none of which looked wrong on screen:

1. List every padding utility, then ask of each element: **does anything paint in this padding?** If there’s no background, no border, no outline, no hover tint — the padding is a margin wearing a costume.
2. For interactive elements, compare `getBoundingClientRect().height` against the content height. If padding dominates by more than ~2×, the box is an illusion, and anything anchored to it — tooltips especially — will sit far from what the user sees.
3. Count how many rules own one gap. `mt-*` on one element plus `pt-*` on its neighbour, or `mb-*` on a wrapper plus `p-*` on the card, are the same bug.

The trick is that this class of bug is invisible in a screenshot. It only shows up the moment something else reads the geometry.

**Key takeaway:** pick padding when the space is part of the element you can see or click, margin when it is the distance to something else — and when an element is decorative and narrow, keep its box identical to its content (`w-fit`, `inline-block`) so every measurement of it agrees with the eye.
