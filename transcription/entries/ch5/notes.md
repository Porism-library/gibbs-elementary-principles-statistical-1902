# Notes: ch5, Chapter V, Average values in a canonical ensemble of systems

Printed pages 46-56, PDF 70-80. The whole chapter is in `source/entries/ch5.ptx`, from its
heading (top of PDF 70) to display (147) (PDF 80). Chapter VI begins on PDF 81.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every display read from
  300-dpi zooms, doubtful marks at 600-1200 dpi (zooms in `zoom/`).
- Pass 3: `./scan validate` clean; every reference has its target.

Counts: 30 numbered equations, (118)-(147), ids `ch5-eq-118` ... `ch5-eq-147`, each with
`number="yes"` and `<!-- Original: (N) -->` (PreTeXt prints 5.1-5.30). (137) and (140) are
two-line displays numbered on the second line. 17 unnumbered displays in the main text. 3
footnotes. The third footnote holds 9 displayed formulae (5 on PDF 78, 4 on PDF 79). No
figures, tables, divisions, or new macros.

Display count per page (main text), checked against the file: PDF 70: 6, 71: 4, 72: 5,
73: 3, 74: 4, 75: 4, 76: 3, 77: 6, 78: 1, 79: 4, 80: 4.

## Cross-references

- "equation (3)" (PDF 74): `xref` to `ch1-eq-3`.
- "Compare note on p. 12" (PDF 77, footnote): printed words with
  `<!-- XREF: ch1, (27), page 12 (PDF 36), ... -->`. The footnote in ch1 (its fn attached
  just before (27)) has no `xml:id`, so no `xref` could be written.
- References to (121), (128), (134), (136), (137), (140) inside the chapter are `xref`s.

## Renumbered divisions

None.

## Things that look wrong in the original (kept as printed)

- PDF 77, (138), (139), and the first line of (140): a comma where subscript 1 is expected:
  d(p, … p_n), d(u, … u_n), d(q̇, … q̇_n), dp, … dp_n. Checked at 600 dpi: the marks are
  commas with tails, not worn 1s. Elsewhere (PDF 75, 76, 77) the same Jacobians print p_1, u_1.
- PDF 76, (134): the exponent is u_1² … u_n² with no plus signs between the terms (and
  −u_1² … −u_n² in (140) and on PDF 79). As printed.
- PDF 78, footnote: "homogenous" (the main text has "homogeneous").
- PDF 75 prints "formulæ", PDF 80 "formulae": each kept.

## Judgments for the reviewer

1. **PDF 72, (127), exponent of M.** The numerator is filled in and prints like an "8"
   (zoom `p72e.png`, 1200 dpi). Read as ½: integrating the velocity factors of (121) gives
   ∏(2πm_iΘ)^{1/2} = M^{1/2}(2πΘ)^{3ν/2}. A comment in the file says so. This mark changes
   the mathematics, so please check it.
2. **PDF 74, (131).** The subscript of the second dp is a small, worn 1 (zoom `p74d.png`); read dp_1.
3. **PDF 80, (147).** A faint speck above and right of the last q (zoom `p80c.png`); read as the
   undotted dq_n (the element is dq̇_1 … dq̇_n dq_1 … dq_n). Comment in the file.
4. **PDF 76, "du/dq̇".** The dot over q is faint but present at 600 dpi (`p76f.png`).
5. **Displays in the footnote (PDF 78-79)** are inline `\displaystyle` `<m>`, each after a comment
   "Displayed on its own line in the original", because `fn` takes no `md` (the same treatment
   as ch1). Paragraph breaks inside the footnote ("Multiplying…", "For the average…",
   "Adding the equation") are marked by comments. The continuation on PDF 79 starts flush
   left, so it does not begin a new paragraph.
6. **Integral limits** are placed above and below (`\int\limits`) where the page sets them so
   (PDF 77 (140), the footnote's integrals), and at the side elsewhere ((129), (130), (135)).
7. **(129) and (135)**: the integrals in numerator and denominator have `\displaystyle`, to
   keep the printed size.
8. The subscript ν on PDF 70-72 (material points 1 … ν, "3ν or n") is Greek ν by its shape
   (pointed bottom). This agrees with the conventions file.
9. "law of errors" (PDF 71) and "completing the square" (PDF 75, footnote) are printed in
   single quotes: `<sq>`.
10. Reader's pencil marks in the margins of PDF 79 and 80 are not transcribed (comments in the file).

## Conventions to add

- Multiple integrals are `\int \ldots \int` (the dots printed on the baseline between the
  signs). Limits go `\int\limits_{-\infty}^{+\infty}` where printed above and below, and
  `\int_{-\infty}^{+\infty}` where printed at the side.
- The exponent of e is an upright fraction: `e^{\frac{\psi-\epsilon}{\Theta}}`, with a leading minus
  outside the fraction where the page puts it there (`e^{-\frac{m_1\dot{x}_1^2}{2\Theta}}`).
