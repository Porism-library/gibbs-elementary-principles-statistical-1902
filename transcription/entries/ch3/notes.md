# Notes: Chapter III (ch3), printed pp. 26-31, PDF 50-55

## What was done

- Pass 1: read the OCR text of PDF 50-55 (`./scan pagetext`) beside each page image;
  manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx`. Prose from the OCR, checked line by line against
  300-dpi zooms; every display and every inline formula read on zooms (390 dpi for (78)
  and (85)). Page comments at pp. 26-31. The chapter begins at the heading on PDF 50 and
  ends with "system a, b', ... h." on PDF 55; the rest of PDF 55 is blank.
- Pass 3: `./scan validate`: clean; every reference has its target.
- No macros added; no figures.

## Counts (per page, scan vs file)

- Displays: PDF 50: 1; 51: 5 (72, 73, the dr_1/dr_2 pair, 74, integral chain);
  52: 4 (75-78); 53: 5 (dt = F(r_1) dr_1, the identity, 79, 80, 81); 54: 4 (82, integral
  chain, 83, 84); 55: 3 (85-87). Total 22 `md`, of which 17 numbered ((71)-(87),
  ids `ch3-eq-71` ... `ch3-eq-87`; PreTeXt numbers them 3.1-3.17, the printed number is in
  an `Original` comment before each).
- Footnotes: 1 (PDF 50, on the chapter title).

## Judgments for the reviewer

1. **Footnote on the title (PDF 50).** The * is printed after "MOTION." in the title;
   PreTeXt allows no footnote in a title, so it hangs on "We have seen".
2. **Unclosed quotation mark (PDF 50, footnote).** The page prints an opening “ before
   "Zusammenhang" and no closing mark (confirmed on a zoom). Written with `<lq/>` alone,
   not `<q>`, so as not to invent the closing mark. The journal abbreviation
   "Sitzb. der Wiener Akad." is a `pubtitle`; the article title is left as plain text after
   the `<lq/>`.
3. **"whence" (PDF 51)** is printed at the left margin on the line of (74); it is set as a
   word of the text between the unnumbered pair of displays and (74).
4. **Nested fractions** in (77), (78), (79), (84), (85), (86): the inner Jacobian is
   written with `\dfrac` so that it is not shrunk, as the page sets it full size.
5. **Equation reference "(37)" (PDF 50)** is an `xref` to `ch1-eq-37` (Chapter I's file
   holds it); PreTeXt will print it as (1.37).
6. **Alignment** of the two three-line integral chains (PDF 51, 54) is at the = signs,
   approximately as printed.
7. Specks ignored: a dot before r_1 in "in terms of ·r_1, ... r_2n" (PDF 52), a dot before
   the fraction in (80) (PDF 53), a dot above the line of (83) (PDF 54). None changes the
   reading.
8. In the third line of the integral chain on PDF 54 the d of d(b, ... h) looks upright;
   set as italic d like every other d (typography).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- (78), PDF 52: the second denominator is d(c_1, ... h), where (77) and the first term
  have d(c, ... h).
- (85), PDF 55: the numerator of the second term is printed ṙ_1′ (with a prime), where
  (84) has ṙ_1.
- PDF 54, last line: "the first number represents the differential", for "member"
  (as on PDF 52).
- PDF 50 footnote: the opening double quote is never closed (see judgment 2).

## Renumbered divisions

None.

## Conventions to add

- None required. Followed ch1's forms: `\text{func.}\ (a, \ldots h)`, Jacobians as
  `\frac{d(\ldots)}{d(\ldots)}`, `\int \ldots \int`, dotted `\dot{r}_1`. Possible addition:
  an unclosed printed quotation mark is written with `<lq/>` (or `<rq/>`) alone.
