# Notes: Chapter VI, Extension in configuration and extension in velocity

Printed pages 57-67, PDF 81-91.  The entry runs from the chapter heading on PDF 81 to the
last line of PDF 91; Chapter VII begins on PDF 92.

## What was done

- Pass 1: I read every page image next to `./scan pagetext 81 91` and wrote `manifest.md`.
  The chapter has no divisions, theorems, figures or bibliography. It has equations
  (148)-(177), 10 unnumbered displays and 5 footnotes.
- Pass 2: `source/entries/ch6.ptx`. The prose comes from the OCR, checked against the page
  image line by line and against zooms wherever the text has mathematics or italics. Every
  formula comes from 300-dpi zooms, and from 600-dpi zooms for the Δ subscripts and the
  misprints listed below. Each printed page starts with a page comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page (81: 1, 82: 4, 83: 7, 84: 3, 85: 3, 86: 5, 87: 4, 88: 8, 89: 0,
  90: 2, 91: 3; 40 in all). The file has the same 40 `md`.
- No macros were added to `main.ptx`. No figures.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 82, the last line of the first chain of integrals: the parenthesis that opens before
  d(P1, … Pn)/d(Q̇1, … Q̇n) is never closed, and the exponent ½ is missing. Written with an
  unmatched `\biggl(`.
- PDF 88, eq. (175): `d(q_n … q_n')` has dots where `d(q_n − q_n')` is meant, and the Δ has
  no dot over its subscript q (every other Δ in the chapter has the dot, Δ_q̇).
- PDF 82, second line of the chain: "dQ_1 . . dQ_n", with two dots. PDF 83, first line:
  "dP_1 . . dP_n", also with two dots. Kept as `.\,.`.
- PDF 82, the Jacobian identity: the middle numerator d(q̇1 … q̇n) has no comma, unlike the
  others.
- PDF 84: "the product of an extension-in-configuration and an extension-in-velocity have the
  dimensions" ("have" kept). PDF 87: "where t represent any time" (kept).

## Judgments for the reviewer

1. **Δ_q̇ (PDF 81-91).** In (148), (150), (152), (154), (155), (157), (158), (160), (161),
   (164), (165), (171), (173), (176), in the parenthesis on PDF 88, in the display on
   PDF 90 and in the text on PDF 91, the q under Δ carries a small dot. It is set a little
   to the upper left, so that at 150 dpi it looks like a speck or a colon ("Δ;"). It is the
   time-derivative dot, written `\Delta_{\dot q}`. In (148) on PDF 81 it is faint, and was
   read by comparison with (155) on PDF 83. In (175) no dot is visible at 600 dpi:
   written `\Delta_q`.
2. **(164), PDF 86.** The exponent ½ is printed before the subscript q̇. Written in the
   standard order `\Delta_{\dot q}^{\frac{1}{2}}`, which looks almost the same.
3. **The Δ on PDF 91** ("Since Δ_q̇ in this expression") is set in a sloping, italic-looking
   Δ, unlike the upright Δ of the displays. Written `\Delta`.
4. **Ellipses between integral signs.** The dots in ∫ . . . ∫ sit on the baseline, like
   those of dq1 . . . dqn, so they are written `\int\ldots\int` (the survey's notation note
   suggests `\cdots`). See "Conventions to add".
5. **The theorem on PDF 88** ("If an ensemble of similar systems … multiplied by δt^n.").
   The next paragraph calls it "this theorem", but it is set in roman as an ordinary
   paragraph, with no heading and no distinguishing type. I kept it as a `p` (id
   `ch6-theorem-velocity-configuration`) rather than a `theorem`, which would add a heading.
   A reviewer may prefer `theorem`.
6. **The footnote on (169), PDF 87.** The mark * is printed inside the display, after
   "½ n log c_ε.". PreTeXt allows no `fn` in mathematics, so the footnote follows the `md`
   at once, in the same paragraph.
7. **The determinant, PDF 90.** The row of dots is printed as five dots across the matrix.
   Written `\cdot & \cdot & \cdot\ \ \cdot & \cdot`, so there are five dots and the
   ellipsis column gets two.
8. **(168), (169).** The small ½ is written `\tfrac{1}{2}`. Exponent halves are
   `\frac{1}{2}` in superscripts.
9. **"Chapter IV." and "Chapter I."** keep their full stops after the roman numeral, as
   printed ("We have seen in Chapter IV. that …"). The numeral is the link text of an `xref`
   with `text="custom"` to `ch4` or `ch1`.
10. **"(157) on page 60" (PDF 90).** Both the equation number and "page 60" are `xref`s to
    `ch6-eq-157`. The equation number is a plain `xref`, so it will print PreTeXt's number
    (6.10). "page 60" uses `text="custom"`.
11. **Line-end hyphens.** "co-/ordinates" (PDF 89) follows the chapter's own "coördinates".
    "exten-/sion-in-velocity", "ex-/tension-in-phase" and similar are joined as
    extension-in-….
12. "of whicha" on PDF 89 is a tight space in the print, transcribed "of which a". The
    signature mark "5" at the foot of PDF 89 is left out.
13. The η_p in (167) (PDF 87) is slightly damaged in the print. It reads as η_p.

## Cross-references to other entries (comments for the link script)

- (140), (141), (142) ×2, (144), (145) → ch5. (142), (144) and (145) were confirmed in
  ch5's pages (PDF 78, 80). (140) and (141) fall in the same run of numbers in ch5.
- (29), (40), (47) → ch1. "(47) in Chapter I" says so in print. (29) is in ch1 because the
  survey puts eq. (25) on PDF 36 and (46) on PDF 42.
- "Chapter I, p. 10" (footnote, PDF 83) → ch1, page 10 (PDF 34).

## Renumbered divisions

None.

## Conventions to add

- The dots between the signs of a multiple integral, ∫ . . . ∫, sit on the baseline in this
  chapter. Proposed: `\int\ldots\int` (the survey suggested `\int\cdots\int`).
- Δ with a dotted subscript q: `\Delta_{\dot q}`; the exponent ½ as `\frac{1}{2}`.

## Unreadable

Nothing.
