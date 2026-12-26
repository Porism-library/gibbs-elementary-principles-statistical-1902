# Notes: Chapter XIV, Discussion of thermodynamic analogies (ch14)

Printed pages 165–186, PDF 189–210. File: `source/entries/ch14.ptx`.

## What was done

- Pass 1: I read every page image beside the OCR (`./scan pagetext 189 210`) and wrote `manifest.md`.
- Pass 2: the prose comes from the OCR, checked line by line against the page images. Italics are `<em>` (*a priori*, *i. e.*, *modulus*, *time-ensemble*). The mathematics was read from zooms at 300–600 dpi: every display, every barred or dotted symbol, and every relation sign. Words hyphenated at line ends are joined ("microcanonical", "thermodynamics", "coördinates" and so on); the one hyphen kept is "foot-note" (PDF 197), which is hyphenated mid-line. There is a page comment at the start of each printed page, 165–186. Readers' pencil marks (PDF 192, 193, 198, 210) and the library stamp (PDF 196) are not transcribed.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in the file: 57 `md` (16 numbered, (482)–(497)), 16 `fn`. These match the per-page display count in the manifest.
- No macros were added to `main.ptx`. No figures.

## References

- Own equations: a bare `<xref ref="ch14-eq-N"/>`, as ch10 does (PreTeXt prints 14.n). The printed numbers are in the `Original` comments.
- Whole chapters ("Chapter X", "Chapters IX and X", "the following chapter"): `xref` to the chapter's id with the printed words as custom text.
- Page and equation references into other chapters: the printed words followed by `<!-- XREF: ... -->`. The page-to-chapter mapping uses PDF = printed + 24 and the survey's page ranges:
  - pp. 44, 45 and 35–37 → ch4; pp. 73–75 → ch7; pp. 159, 160, 162–163 → ch13; pp. 143–151 → ch12; p. 93 → ch8; pp. 120–121 → ch10; p. 106 → ch9; p. 19 → ch1.
  - (205) → ch7 (checked: (214)–(217) are on printed p. 75, inside ch7).
  - (321), (327) → ch9; (288), (289), (314) → ch8, following ch10's references to (288)–(316) as ch8.
  - **(124) → "probably ch5"**: not checked against the page. (159) is on printed p. 61, in ch6, so (124) comes before it. The reviewer should confirm whether it is in ch5 or early ch6 (PDF 205 footnote †, page 183 / PDF 207).

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

1. **PDF 194 (twice) and PDF 195 (twice): "ϵ^{-φ}V"**. In "corresponds to temperature is ϵ^{-φ}V", "the average value of ϵ^{-φ}V for any part", "is equal to ϵ^{-φ}V" and "between ϵ^{-φ}V or dϵ/d log V", the base of the power is the energy's lunate epsilon, open on the right and the same shape as the ϵ in the "dϵ" beside it. Equation (485) on PDF 193, and e^φ on PDF 201 and 203, use the closed italic e. Transcribed `\epsilon^{-\phi} V`, as printed, with a comment. **Reviewer: decide whether this stays as printed.** It is consistent over four places, so it is the book's setting, but it is surely meant as e^{-φ}V.
2. **PDF 199**: in the display (n₁−1)/ϵ₁ = (n₂−1)/ϵ₁ = (n₃−1)/ϵ₃, the middle denominator is printed ϵ₁; the sense needs ϵ₂.
3. **PDF 201**: in "d(ϵ + ϵ_q' + ½ m ȧ₁² + ½ m₂ ȧ₂² + etc.) = 0" the first m has no subscript 1 (the energy E above it prints m₁).
4. **PDF 201**: in "ȧ₁ and a₁ + dȧ₁" the a₁ at the start of the next line is printed without a dot. Kept undotted.
5. **PDF 194**: (486) and (487) end "+ etc.", where (482), (483) and (485) end "− etc.". Kept as printed. Probably not a misprint, since "etc." stands for terms of either sign.

## Unreadable / supplied

- **PDF 210, "It is evident that 1/K is equal to…"**: the solidus is not printed. The page shows "1", a gap, then "K". I supplied `1/K`, the form printed on PDF 209 ("1/K, therefore, might be called…"), and kept an `UNREADABLE` comment. **Reviewer: confirm.**

## Judgments for the reviewer

- **PDF 202**: "negligible, —(dϵ/da₁)_{φ,a}, etc., represent these forces". The sign before the parenthesis is long, like a dash. I read it as a minus sign (`-(d\epsilon/da_1)_{\phi,a}`), since the forces exerted by the systems are minus the forces A' that the external bodies exert. It could be typeset as an em dash followed by the expression.
- **PDF 207**: the "general theorem" ("If a system of a great number of degrees of freedom is microcanonically distributed in phase, any very small part of it may be regarded as canonically distributed") is run into its paragraph after "in the words:—". It is not set apart or headed, so I kept it as words of the paragraph and did not make it a `theorem` block. If the reviewers' rule about unheaded theorems is meant to cover run-in statements like this one, it should become a `theorem`.
- **PDF 192**: "momenta (p₁ . . . . p_n)" has four dots, while "(q₁ . . . q_n)" has three; both are written `\ldots`.
- **PDF 208, (491)**: a two-line display with the number printed against the second line only. The first `mrow` is unnumbered and the second has `number="yes"`.
- **PDF 197, 198**: the paired equations on one line (dφ₁/dϵ₁ = …, dφ₂/dϵ₂ = …) are one `mrow` separated by `\qquad`. The second line is a separate `mrow` of the same `md`.
- **PDF 201**: the three alternative forms of the extension-in-phase integral, joined by the marginal words "or" and "or again", are three `md`, with the words in the paragraph between them. The same applies to "where", "whence", "when", "That is", "This requires", "and" and "If we set", which are printed in the left margin of a display line.
- **PDF 201–202**: the energy of the whole system, E, is printed in an upright roman capital, unlike the italic capitals around it. Written `\mathrm{E}`.
- Paragraph continuations across pages were decided by the indentation of each page's first line: only PDF 201 ("To make the problem definite") opens a new paragraph.
- The ϵ on PDF 198 in "dϵ₂/d log V₂" looks slightly rounder than the others; read as the same lunate epsilon.

## Renumbered divisions

None.

## Conventions to add

- The upright capital E (energy of a compound system, PDF 201–202) → `\mathrm{E}`.
- ≦ (PDF 199) → `\leqq`.
- Microcanonical average with a vertical bar and subscript: `\overline{A_1}|_{\epsilon}`, and over a fraction `\left.\overline{\frac{d\epsilon_1}{d\log V_1}}\right|_{\epsilon_{12}}`, following ch10.
- A dotted letter (time derivative): `\dot{a}_1`.
