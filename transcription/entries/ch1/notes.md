# Notes: Chapter I (ch1), printed pp. 3-19, PDF 27-43

## What was done

- Pass 1: read the OCR text of PDF 27-43 (`./scan pagetext`) next to every page image.
  Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx`. The prose comes from the OCR, checked against
  the page images. Every display, and every inline formula with dots or accents, was read
  on 300-600 dpi zooms. There is a page comment at every printed page start (pp. 3-19).
  The chapter begins at the heading on PDF 27 and ends with eq. (47) on PDF 43; the rest
  of PDF 43 is blank, and ch2 begins on PDF 44.
- Pass 3: `./scan validate` reports the whole book clean, and every reference has its
  target.
- No macros added to `main.ptx`. No figures.

## Counts

- Numbered equations (1)-(47): 47 (`number="yes"`, ids `ch1-eq-1` ... `ch1-eq-47`).
  PreTeXt numbers them 1.1-1.47; the printed number is in an `Original` comment before each.
  For the multi-line displays (8), (18), (27), (28), the id and the number are on the
  last `mrow`.
- Unnumbered displays (`md`): 13 (PDF 34: 3; 38: 4; 39: 3; 42: 3, counting `P'' = P'`
  and `N = ...`). The unnumbered line before (28) is a further `mrow` in (28)'s `md`.
- Displays inside footnotes: 3 (PDF 35: 2, PDF 36: 1). These are inline `<m>` with
  `\displaystyle`, because PreTeXt's schema allows no `md` in an `fn`. Each has a comment.
  **Reviewer: this goes against the rule "a display is always `md`", and the schema
  leaves no other way.**
- Footnotes: 6 (PDF 27, 28, 29, 33, 35, 36), all marked * in the original.
- Blocks: 1 `theorem` (PDF 33), 2 `principle` (PDF 34, 42).

## Judgments for the reviewer

1. **Block classes (PDF 33, 34, 42).** All three statements are in italics with no
   heading. On PDF 33 Gibbs writes "We have therefore the theorem :—", so that one is a
   `theorem`. The statements on PDF 34 ("In this form the principle may be called the
   principle of conservation of extension-in-phase") and PDF 42 ("this principle may be
   enunciated as follows") are `principle` blocks (axiom class), following Gibbs's own
   word. On PDF 34 and 42 the roman sentence that follows the italic statement belongs to
   the same printed paragraph. It is set as a new `p` after the block.
2. **Dots in (7), PDF 28:** "F_1 dq_1 .. − F_n dq_n" shows two dots. This is probably a
   worn third dot. Set as `\ldots`, with a comment.
3. **"in" on PDF 31** (line "may be found by substituting ṗ₁ dt for p₁″ − p₁′ in"): the n
   is broken and looks like "ir". Transcribed "in", with a comment.
4. **Faint prime, PDF 38:** in the identity after (33), the first denominator
   d(p₁′, … q_n′) has a faint prime on q_n. It was read at 600 dpi and kept.
5. **Display after (45), PDF 42**, `P' ∫…∫ dp₁′ … dq_n″ = P' ∫…∫ dp₁″ … dq_n″`. A
   reader's pencil stroke starts at the second accent of the left-hand dq_n″ and curves
   over to the right-hand coefficient P′. At 600 dpi the second accent looks as dark as
   the print, so it is transcribed as ″, and the right-hand coefficient as P′ (as printed;
   the next line gives P″ = P′). **A person should look at this place on the scan (PDF 42,
   the second display): the second accent may be the pencil's.** It changes whether
   the left integral ends dq_n′ or dq_n″.
6. **(9), PDF 29:** set as a two-column `array` with a right brace, and a row of spaced
   dots for the printed dotted row.
7. **Integral limits in words, (46) and the next display, PDF 42:** written
   `\int\limits_{\text{phases}}^{\text{all}} \ldots \int`, as the survey says.
8. **Line-end hyphens** were joined. "co-/ordinates" (PDF 33, in the theorem) is
   "coördinates", following the chapter's own spelling, and "co-/efficient" across the
   page break PDF 33/34 is "coefficient", with the page comment inside the word.
   Compounds "extension-in-phase" and "density-in-phase" keep their hyphens.
9. **The ṗ in "according as ṗ is positive" (PDF 31)** has no subscript on the page; an ink
   blot covers the word "as" but not the p. It is kept without a subscript, as is the "ṗ"
   in "D and ṗ will have".

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- (41) and (42), PDF 40: the second term in the bracket is `\frac{dP}{dq_1} d\dot q_1`
  and `\frac{d\eta}{dq_1} d\dot q_1`, with an extra d before q̇₁ (compare (19)).
- (45), PDF 42: the left integral is `P' dq_1' \ldots dq_n'`. The first differential is
  dq₁′ where dp₁′ is expected. At 600 dpi the letter has q's descender, not p's serif.
- The display after (45), PDF 42 (see judgment 5): the right-hand coefficient is P′ where
  P″ is expected.

## Conventions to add

- None needed beyond those in `conventions.md`. Possible additions: (a) `\dot{q}_1`
  style for the dotted velocities; (b) a multiple integral printed "∫ . . . ∫" is
  `\int \ldots \int`; (c) the summation with printed limits "r=1 … r=n" is
  `\sum_{r=1}^{r=n}`, and the bare Σ of (18)-(21), (41), (42) is `\Sigma` (it is printed
  as a capital sigma of text size, not a large operator).

## Renumbered divisions

None (the chapter has no internal divisions).

## Marks not transcribed

The library stamp and perforation on PDF 27. Pencil marks on PDF 28 (top margin, and
bars beside (6)), PDF 30, 31, 33 (top-left margin), 34 (left margin), 35, 40, 41, 42, 43
(underlining and boxing around (47)). The signature mark "2" at the foot of PDF 41. The
repeated book title on PDF 27.
