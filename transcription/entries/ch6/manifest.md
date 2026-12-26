# Manifest: Chapter VI, Extension in configuration and extension in velocity

Printed pages 57-67, PDF 81-91.  Begins at the chapter heading on PDF 81; ends at the foot
of PDF 91 (Chapter VII begins on PDF 92).

## 1. Front matter

Chapter heading: "CHAPTER VI." / "EXTENSION IN CONFIGURATION AND EXTENSION IN VELOCITY."
(small capitals, no hyphens).  Title kept as in `job.yml`, sentence case, without the period.
No byline (a chapter of a single-author book).

## 2. Divisions

None.  The chapter is continuous prose with no sections or numbered articles: `chapter`
`ch6` holding paragraphs only.

## 3. Numbered items

Equations (148)-(177), numbered through the whole book.  Each is `md` with
`number="yes"` (PreTeXt numbers them 6.1-6.30) and `<!-- Original: (N) -->`, id `ch6-eq-N`.

| printed | PDF | id |
|---|---|---|
| (148) | 81 | ch6-eq-148 |
| (149), (150) | 82 | ch6-eq-149, ch6-eq-150 |
| (151)-(156) | 83 | ch6-eq-151 ... ch6-eq-156 |
| (157), (158) | 84 | ch6-eq-157, ch6-eq-158 |
| (159)-(161) | 85 | ch6-eq-159 ... ch6-eq-161 |
| (162)-(165) | 86 | ch6-eq-162 ... ch6-eq-165 |
| (166)-(169) | 87 | ch6-eq-166 ... ch6-eq-169 |
| (170)-(177) | 88 | ch6-eq-170 ... ch6-eq-177 |

Unnumbered displays: PDF 82, the Jacobian identity and a four-line chain of integrals
(continued on PDF 83 by a second four-line chain); PDF 84, p1...pn q̇1...q̇n; PDF 86,
Δ_p^½ dp1...dpn; PDF 90, the determinant |ε_ij| and Δ_q̇^½ dq̇1...dq̇n; PDF 91, three
expressions in d²ε/dq̇i dq̇j.

Display count per page: 81: 1; 82: 4 (149, 150, Jacobian identity, chain A); 83: 7
(chain B, 151-156); 84: 3 (157, product, 158); 85: 3; 86: 5; 87: 4; 88: 8; 89: 0;
90: 2; 91: 3.  Total 40.

Footnotes (marked *, one per page): PDF 81, 82, 83, 85, 87.  `fn` inline; ids not needed.

No theorems set as such.  The statement on PDF 88 ("If an ensemble ... multiplied by δt^n"),
which the text then calls "this theorem", is set in roman as an ordinary paragraph: kept a `p`
(judgment, see notes).

## 4. Numbering

Book-wide publication file: equations level 1 (chapter-prefixed).  Printed numbers kept in
comments.

## 5. Macros and notation

No new macros.  Δ_q̇ written `\Delta_{\dot q}`; ½ exponents `\frac{1}{2}`; ellipses on the
baseline `\ldots`, including between multiple integral signs (`\int\ldots\int`); the energy ε
`\epsilon` (conventions); η `\eta`; partial derivatives with italic d.

## 6. Bibliography

None.

## 7. Figures

None.

## 8. Render risks

`vmatrix` (amsmath, MathJax supports it); unbalanced `\biggl(` in one row (the printed
misprint on PDF 82), valid in both LaTeX and MathJax.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept as printed)

- PDF 82, last line of the first chain: the parenthesis opened before d(P1,...Pn)/d(Q̇1,...Q̇n)
  is never closed and has no exponent ½.
- PDF 88, (175): d(q_n ... q_n') for d(q_n − q_n'); and Δ_q^½ with no dot on q (Δ_q̇ elsewhere).
- PDF 82 / 83: "dQ_1 . . dQ_n", "dP_1 . . dP_n" with two dots.
- PDF 82: the middle numerator d(q̇1 ... q̇n) has no comma.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1902).
