# Notes: ch4, Chapter IV (printed pages 32-45, PDF 56-69)

## What was done

- Pass 1: read the OCR text of PDF 56-69 and each page image; wrote `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch4.ptx`, from the heading at the
  top of PDF 56 to the end of the text on PDF 69 (Chapter V begins on PDF 70). The prose
  comes from the OCR, checked against the page images; every display was read from 300-dpi
  zooms. There are page comments for pages 32-45.
- Pass 3: `./scan validate`: clean, and every reference has its target.

Counts: 30 numbered displays, (88)-(117), with ids `ch4-eq-88` ... `ch4-eq-117`, each with
`number="yes"` and `<!-- Original: (N) -->` (PreTeXt shows 4.1-4.30). (106) and (107) are
three-line `md`s, numbered on their last `mrow`. There are 8 unnumbered displays and 8
footnotes (`ch4-fn-1` ... `ch4-fn-8`). Displays on each page in the scan: 56: 3, 57: 6,
58: 1, 59: 1, 60: 4, 61: 2, 62: 1, 63: 2, 64: 3, 65: 0, 66: 1, 67: 4, 68: 9, 69: 1. The file
has the same number on each page.

No figures, no tables, no new macros.

## References

- Equations (20), (23), (41), (42), (46) of Chapter I: `xref`s to `ch1-eq-N`, which are in ch1's file.
- "the paragraph following equation (20)" (PDF 56 footnote): ch1 has no id on that
  paragraph, so it gets `<!-- XREF: ch1, the paragraph following (20), page 8 (PDF 32) -->`.
- "Chapter I, p. 19" (PDF 58 footnote) and "Chapter I, p. 4" (PDF 66 footnote): "Chapter I" is
  an `xref` to `ch1`, and each page has an XREF comment (p. 19: the paragraph on the
  dimensions of the coefficient of probability; p. 4: the paragraph on the external
  coördinates a_1, a_2 at (7)).
- References inside the chapter are plain `xref`s to the displays, as ch1 and ch2 write them.
- I gave ids to three paragraphs (`ch4-p-finite-integral-intro` and `ch4-p-finite-integral`
  on p. 35, and `ch4-p-other-distributions`, where the discussion that starts on p. 37 begins),
  because other entries point at them: ch10 points to "Chapter IV, pp. 35 ff." and ch11 to
  "pages 37-41". The linking script can use them.

## Looks wrong in the original (kept as printed, with a comment)

- PDF 63, text after (100): "the functions ω_1 + ω', ω_2 + ω_2', and ω_3 + ω_3'". The first
  term's primed ω has no subscript 1. The same sentence has "ϵ_1 + ϵ'", where (100) has
  ϵ + ϵ'. Both were confirmed on a 300-dpi zoom.

## Unreadable / supplied

- PDF 69, eq. (117): the first d of dψ is written in by hand in a reader's ink, and no printed d
  can be seen. The mathematics and (112) require it, so I supplied it as `d\psi` and kept an
  UNREADABLE comment. **A reviewer should check this.**

## Judgments for the reviewer

- PDF 67: there is a grey mark after "as well as Θ," and another after "differentiation of the
  equation" (which ends a line before (106)). Both are lighter than the ink and look like
  marks on the paper. I transcribed no punctuation after "equation" (the OCR read ";"), and
  said so in a comment.
- PDF 66, (104): there is a faint mark after "−A_1," below the line; I took it for a speck.
  PDF 68, (114): there is a dot above the first minus sign; I took it for a speck too.
- PDF 66: the comma after the italic *external* is set outside the `em`.
- PDF 63: the footnote * has two paragraphs (the second, on Maxwell's memoir, is indented).
  I joined them into one `fn`, since `fn` cannot hold paragraphs. The memoir's title is in `<q>` with
  its full stop inside, as printed; *Cambr. Phil. Trans.* is a `pubtitle`.
- PDF 65-66: the footnote † runs on from p. 41 to p. 42. There is a page comment inside the `fn`
  and another before the first paragraph of p. 42.
- PDF 59 footnote: the page prints "There is no" with almost no space between "is" and "no"; I read it as two words.
- Integral limits "all" and "phases" are written as in ch1: `\int\limits_{\text{phases}}^{\text{all}} \ldots \int`.
  (93) has no limits, as printed.
- (110) has no bars (η, ϵ); (111) has bars on ϵ and η, as printed. In (113) and (114) the bar is
  over the letter only (d\bar\epsilon, d\bar\eta).
- A reader's marks (a pencil box round (97) on PDF 61; underlining and brackets on PDF 62,
  64, 65; scribbles in the margins of PDF 63 and 65) are not transcribed. A comment at the head
  of the file says so.
- The title keeps the placeholder's sentence case, as ch1 and ch2 do. The scan prints it in
  capitals with a full stop.

## Renumbered divisions

None.

## Conventions to add

None. The conventions file covered every glyph this chapter needed (ϵ, Θ, η, φ not present,
v/ν not present).
