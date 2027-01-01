# Changelog

What each version of the Markanto specification changed, in short. The link of a version leads to its full list.

## 0.6.1 — 2027-01-02

More examples; the language is that of 0.6.0.
[All changes](https://github.com/markantolang/spec/blob/v0.6.1/spec.md#changes-from-060)

- 78 more examples, 393 in all, for rules that had none or whose examples showed only a part of them.
- The tables of ID places and of escapes name an example for every row.

## 0.6.0 — 2027-01-01

Markanto is now CommonMark 0.31.2 with GitHub's extensions, and names each exception (§1.1, §1.3). There is no
version 0.4 or 0.5 of the language.
[All changes](https://github.com/markantolang/spec/blob/v0.6.0/spec.md#changes-from-032)

- Every source reads as a tree. A likely mistake is a warning, not an error.
- What CommonMark and GitHub's Markdown read, Markanto reads, such as setext headings, reference links and HTML.
- New: formulas in `$x$` and `$$x$$`, GitHub's alerts, and an id at the end of a paragraph.
- A definition list has its term first, and an attribution is the last paragraph of its block quote.
- A fenced container takes its id and attributes in braces, and nests in other blocks.
- The nodes have the names of CommonMark and GFM. The grid is gone.
- The examples are in a form that a program can run.

## 0.3.2 — 2026-12-03

Two examples are corrected; the language is that of 0.3.1.
[All changes](https://github.com/markantolang/spec/blob/v0.3.2/spec.md#changes-from-031)

## 0.3.1 — 2026-12-03

Cases that 0.3.0 left open are decided. No syntax is added.
[All changes](https://github.com/markantolang/spec/blob/v0.3.1/spec.md#changes-from-030)

- Link brackets are read once from the left, as the implementations of CommonMark do.
- A quote line of only spaces or tabs is empty.
- The canonical form of escapes, backslashes and character references is fixed.

## 0.3.0 — 2026-11-15

Markanto reads more of what Markdown writers write, and warns where CommonMark reads something else.
[All changes](https://github.com/markantolang/spec/blob/v0.3.0/spec.md#changes-from-020)

- A nested list may stand on its parent's content column or four spaces in, and two or more spaces may follow a list
  marker.
- New warnings name a line without `>` after a quote, tag-like text and a link reference definition.
- A paragraph line directly over `---` is an error.

## 0.2.0 — 2026-10-29

Two changes bring Markanto closer to GFM.
[All changes](https://github.com/markantolang/spec/blob/v0.2.0/spec.md#changes-from-010)

- A number with a dot, such as `3.14` at the start of a line, is text.
- `\|` in a table cell is a pipe, inside code too, but not in the value of an attribute.

## 0.1.0 — 2026-09-04

The first version.
