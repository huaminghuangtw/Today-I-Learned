---
title: Let the Browser Space Your Chinese
created: 2026-12-01
modified: 2026-12-02
draft: true
sources:
  - https://developer.mozilla.org/en-US/docs/Web/CSS/hanging-punctuation
  - https://developer.mozilla.org/en-US/docs/Web/CSS/text-autospace
  - https://developer.mozilla.org/en-US/docs/Web/CSS/text-spacing-trim
  - https://drafts.csswg.org/css-text-4/
---

I used to type a space between Chinese and English by hand. Now a Linter rule does it on every save, so my notes are full of `中 English 中`.

That space is content. It copies, it pastes, it lands in search results and the RSS feed. But the browser can make the same gap without any character at all, and it has two more tricks for Chinese punctuation that no linter can reach.

All three are CSS properties from [CSS Text 4](https://drafts.csswg.org/css-text-4/). All three are about space.

# The gap between scripts: `text-autospace`

```css
.prose {
  text-autospace: normal;
}
```

`normal` means “add space between an ideograph and a Latin letter, and between an ideograph and a digit”. The gap is 1/8 of a Chinese character’s width, and `text-autospace-size` changes that.

Three things it does not do: it never separates two Chinese characters side by side; it never adds a second gap where a space already exists (`insert` is the default, and it backs off); and it changes nothing in the text — no character is inserted, copy-paste is unaffected.

That last point is the whole point. The Linter edits the document. This edits the line.

# The blank half inside punctuation: `text-spacing-trim`

```css
.prose {
  text-spacing-trim: trim-start;
}
```

A fullwidth bracket is drawn inside a square box, and half of that box is empty. `trim-start` says: when an opening bracket starts a line, set it half-width so it sits flush with the edge of the text instead of half an em in. The keywords you leave out keep the defaults, so you also get adjacent punctuation collapsed (`「（` no longer stacks two empty halves) and a closing bracket at line end trimmed only when it would not otherwise fit.

It needs the font to carry the `halt` or `chws` OpenType feature. Without one, the property quietly does nothing.

# The bracket that hangs outside: `hanging-punctuation`

```css
.prose {
  hanging-punctuation: first last;
}
```

`first` lets an opening bracket or quote hang past the start of the first line. `last` lets a closing bracket hang past the end of the last line, so the final line does not look one character short. It applies to `'` and `"` too, so English quotes get it as well.

This one is not trimming. The character keeps its full width; it is allowed to hang outside the line box, the way a printed page does it.

# None of these replaces the others

| Property | Chrome / Edge | Safari | Firefox |
| --- | --- | --- | --- |
| `text-autospace` | 140 | 18.4 | 145 |
| `text-spacing-trim` | 123 | no | no |
| `hanging-punctuation` | no | 10 | no |

The last two look like duplicates — both fix an opening bracket at the start of a line — and they are not. Chrome trims the glyph. Safari hangs the bracket in the margin. Firefox currently shows neither. Declare both, and each engine picks up the one it knows.

**Key takeaway:** Chinese spacing is three separate problems — between scripts, inside punctuation, at the edge of a line — and no single property solves more than one of them. Declaring all three costs nothing, and none of them touches the text.
