# Notes: Preface (printed pp. vii–xii, PDF 13–18)

## What was done
- Pass 1: read all six page images beside the OCR (`./scan pagetext 13 18`); manifest in
  `manifest.md`. The entry is prose only: 17 paragraphs and the closing initials and date.
  It has no mathematics, displays (0 on every page), footnotes, or figures.
- Pass 2: transcribed into `source/entries/preface.ptx` from the OCR, checked against the
  page images sentence by sentence. Line-end hyphens were rejoined. Page comments
  `<!-- page vii (PDF 13) -->` … `<!-- page xii (PDF 18) -->` were put where each printed page
  begins, inside the paragraph where a page breaks in mid-sentence (ix, x, xii).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## OCR errors corrected (the page prints the right word)
- PDF 13: "ina" → "in a"; "@ given" → "a given"; "from~those" → "from those".
- PDF 14: "to'explain" → "to explain"; "Siitzen iiber … Gasmolekiile" → "Sätzen über …
  Gasmoleküle" (checked on a zoom); "‘The laws" → "The laws".
- PDF 15: stray "-" and "!" marks in the margin (specks) left out.
- PDF 17/18: stray "." marks in the margin left out.

## Markup judgments for the reviewer
- Italics (`em`): "statistical" (PDF 14), "i. e." (PDF 16), "canonical", "modulus"
  (PDF 17). The full stop after "statistical" is outside the `em`.
- Boltzmann's paper title (PDF 14), printed in roman between double quotes, is an
  `articletitle` (PreTeXt supplies the quotation marks). The year "(1871)" follows it.
- "theory of errors." and "last multiplier," (PDF 17) are `<q>`, with the punctuation
  inside the quotes as printed.
- Chapter references are `xref`s with custom text: "first chapter" → ch1, "second chapter"
  → ch2, "third chapter" → ch3, "fourth" (in "fourth and following chapters") → ch4,
  "Chapter XIV" → ch14, "Chapter XV" → ch15 (all PDF 16–18).
- The closing "J. W. G." (flush right) and "New Haven, December, 1901." (flush left, with
  "New Haven" in small capitals) are two plain paragraphs. PreTeXt's `preface` has no
  signature element that I could confirm, so the flush-right placement is lost (a comment
  records it).
- "density-in-phase" (PDF 16) is broken at a line end after "density-in-". The hyphens
  belong to the compound (cf. "extension-in-phase", printed mid-line on the same page),
  so they are kept.
- The opening "THE" (PDF 13) is set in small capitals, transcribed "The".

## Faint or broken marks
- PDF 15, last line: the "o" of "our" is broken (OCR "cur"). Kept as "our", with a comment.

## Left out (not the book's)
- PDF 13: a library accession number "94203" stamped below the text.
- Running heads "PREFACE." and the page numbers.

## Looks wrong in the original
- Nothing.

## Unreadable
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- None needed. A suggestion: chapter references in prose ("the first chapter",
  "Chapter XIV") are `xref`s to the chapter's entry id, with the printed words as custom text.
