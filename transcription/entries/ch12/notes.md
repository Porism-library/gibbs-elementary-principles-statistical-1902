# Notes: ch12, Chapter XII, "On the motion of systems and ensembles of systems through long periods of time"

Printed pages 139-151, PDF 163-175. From the chapter heading (PDF 163) to the end of the
text on PDF 175. Chapter XIII begins on PDF 176.

## What was done

- Pass 1: read every page image (PDF 163-175) with the OCR text beside it; manifest in
  `manifest.md`. The chapter is all prose: no divisions, no numbered equations, no displays
  (0 on every page), no figures; 7 footnotes.
- Pass 2: prose from `./scan pagetext`, checked line by line against the page images;
  every primed symbol (t', t'', DV', DV'', η') read on 300-dpi zooms (PDF 172, 173, 174).
  Line-end hyphens joined; signature mark "10" (PDF 169), running heads and page numbers
  left out; readers' pencil marks (margin lines on PDF 164, 166, 172-174; underlining on
  PDF 173, 175; a star in the margin of PDF 175) not transcribed.
- Pass 3: `./scan validate`: clean, every reference has its target.

## OCR errors corrected from the image (not misprints)

- PDF 165: "(8)" is "(3)" on the page.
- PDF 167, 168, 172-174: "(7)", "7", "y", "»" are η; PDF 167's is η̄ (bar confirmed on zoom),
  PDF 168's "(η)" has no bar (zoom).
- PDF 166: "7", "7/(f/)" are T, T/(fF) (zoom).
- PDF 172-175: "¢", "#", "t!", "?" etc. are t' and t'' (zooms).
- PDF 171: "cotrdinates", "codrdinates" are "coördinates".

## Judgments for the reviewer

- **Theorem without heading** (PDF 163): the paragraph "If we imagine an ensemble ...
  first-mentioned extension-in-phase", introduced by "In the following theorem", is a
  `theorem` (`ch12-thm-return`), per the standing rule; PreTeXt adds a heading the original
  lacks. "provided" is italic on the page, kept as `<em>` (prints upright in the italic
  statement). The argument after it ("To prove this, ...") is plain paragraphs, as no
  "Proof" is printed. The other theorems the chapter states in running prose ("In the same
  way it may be proved ...", PDF 165; "A similar theorem may be enunciated ...", PDF 166)
  are not set apart on the page and stay prose.
- **Footnote of four paragraphs** (PDF 166-167): merged into one `fn` (fn holds no `p`),
  with comments where the original starts a new paragraph and where it turns to page 143.
- **"nonexistent"** (PDF 164): printed "non-" / "existent" across a line end and nowhere
  else in the entry; the hyphen is dropped by the standing rule. The period may well have
  written "non-existent"; a reviewer may prefer the hyphen.
- **90° and 1 : 3** (PDF 170) set as `<m>90^\circ</m>` and `<m>1:3</m>`.
- **DV** written `DV`, `DV'`, `DV''` (italic D and V as printed).

## Cross-references

- "Chapter IV, *sub init.*" (PDF 168, footnote †): `xref` to `ch4`, custom text.
- "equation (46) of Chapter I" (PDF 172): `xref` to `ch1-eq-46` (text "(46)") and to `ch1`.
- "Chapter XI, Theorem IV" (PDF 168), "Chapter XI, Theorem IX" (PDF 174), "Theorem VIII of
  Chapter XI" (PDF 175): printed text + `<!-- XREF: ch11, Theorem ... -->` (ch11 not yet
  transcribed).
- "the foot-note on page 118" (PDF 167, footnote): `<!-- XREF: ch10, (374), page 118 (PDF 142),
  the footnote † on the failing case of the microcanonical distribution -->`; that page's
  † footnote is about material points in a vertical circle, as the reference requires.

## Looks wrong in the original

Nothing found. "at any same point of the liquid" (PDF 169), "such element of volume"
(PDF 169), "Other systems which were at first in DV' will at the time t'' be in DV''"
(PDF 172) and "the value of η will be the same as its value in DV' at the time t'"
(PDF 173) are as printed (zoomed) and kept without comment.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Primed symbols in prose (t', t'', DV'') are written with apostrophes, `t''`, not `t^{\prime\prime}`.
- A footnote of several paragraphs: one `fn`, with a comment at each original paragraph break.

## Macros

None added.
