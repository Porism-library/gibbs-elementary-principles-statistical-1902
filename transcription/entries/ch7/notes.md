# Notes: ch7, Chapter VII (printed pp. 68–86, PDF 92–110)

## What was done

- Read `job.yml`, `survey.yml`, `conventions.md`, the skill's SKILL.md, `scans.md`,
  `pitfalls.md`, `identifiers.md`, `numbering.md`, and the finished ch2 and ch10 files for the book's
  house style (equation ids `chN-eq-K`, footnote displays, `xref` to chapters).
- Pass 1: manifest in `manifest.md`.
- Pass 2: wrote the entry from the OCR (`./scan pagetext`) checked line by line against the
  page images. All mathematics was read from 300-dpi zooms, with 600/900-dpi zooms
  for doubtful bars, primes and exponents. Zooms are in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan: every display is an `md` (or an `mrow`),
  except the displays inside footnotes (see Judgments).

## Cross-references to other entries

(108) and (112) are in ch4 (which ends at (117)). (140), (142), (144) and (145) are in ch5 ((118)–(147)).
(161), (163) and (164) are in ch6 (from (148)). These entries are not yet transcribed, so each is printed text plus
`<!-- XREF: chN, (K) -->`. "Chapter IV" and "Chapter X" are `xref`s to `ch4` and `ch10`.
"the note on page 54" (PDF 96 and 101) is `<!-- XREF: ch5, page 54 (PDF 78), the footnote ... -->`.

## The faded page, PDF 104 (p. 80)

The survey marks this page as faded and blurred. The library's text layer (`library.txt`) has
nothing for it (it skips from p. 79 to p. 81), so it gave no second reading. Every word and
symbol was read from 300-dpi zooms of the blurred image. The prose is certain. In (236)–(240)
the structure is certain, and the subscripts 1 and 2 (da_1, da_2) can be told apart by their
shapes. (237)–(240) print no limits on the integrals, and the transcription has none. In (240) the
term is printed as one fraction "1 dψ / Θ dΘ", and is transcribed so
(`\frac{1\, d\psi}{\Theta\, d\Theta}`). **Reviewer: please check (236)–(240) against the scan.**

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 94, (193): `\Theta\, \eta_p` without the bar, where (191) and (192) have η̄ and η̄_q (600 dpi).
- PDF 95, (202): `\Theta^2\, d\epsilon_p/d\Theta` without the bar, where (198) and (200) have bars (600 dpi).
- PDF 99: "values of Θ and ε_p slightly less": ε_p has no bar, though the line above has ε̄_p (600 dpi).
- PDF 100, (219): the last factor `\epsilon^{h-1}` has no bar (600 dpi).
- PDF 100, (225): the first bracket prints the exponent before the letter, `{}^2\Theta\, d/d\Theta`.
  The second bracket has Θ² (600 dpi).
- PDF 105: in the prose, `\overline{(A_1 - A_1)(\epsilon - \bar\epsilon)}`: the second A_1 has no bar of
  its own (900 dpi). The same expression a few lines below, and in (243), (245) and (249), has Ā_1.
  (On PDF 107, (249) does show a faint bar, and is transcribed with it.)
- PDF 105, (245): `d\bar{A}/d\bar\epsilon` with no subscript 1 on the A (600 dpi).
- PDF 108: "write A for the force −dε/dA": the denominator is a capital A, where the coördinate is a.
- PDF 110: "the sign of average separately as u": "as" where "on" might be expected (zoomed).

## Judgments for the reviewer

1. **Footnote displays** (PDF 96, 101, 103): PreTeXt allows no `md` in a `fn`, so each displayed
   formula of a footnote is `<m>\displaystyle ...</m>` with a comment, as ch1 does. The two-column
   arrangement in the PDF 103 footnote (indices 2 and 3 left, 4 and "etc." right) is given in
   reading order, left column first by row as printed: 2, 4, 3, etc.
2. **Footnote marks on displays**: "*(228)" (PDF 101) and "etc.*" (PDF 103). The `fn` follows the
   `md` at once, with an `Original` comment saying where the mark was printed.
3. **(243)**: printed beside the middle line of three lines. The number is on the second `mrow`.
4. **(229), (239), (240)**: two printed lines, with the number on the last line, as printed.
5. **PDF 102, successive powers**: the superscripts of (ε−ε̄)^3, D^3 and (Dε̄)^3 look like "8" at
   150 dpi. At 600 dpi they have the open-left 3 of this type, and match Θ³ in (198) (PDF 95), also read at 600 dpi.
   The same applies to Θ³ throughout and to 48/n³ on PDF 103.
6. **PDF 100, (225)**: in `\overline{\epsilon_p^{h-1}}` the subscript is a broken mark under the ε,
   where (224) has p. It is read as p, with a comment.
7. **PDF 94, (196)**: the bar of dε̄ on the left is worn into a curve. Read as the bar.
8. **PDF 93, (190)**: a speck beside the closing full stop. Read as a full stop.
9. **PDF 96 footnote**: a speck at the upper right of Δ_q. Read as Δ_q.
10. **PDF 100**: "From (215) we have also" begins at the margin, not indented, after "which agrees
    with (191)." It is made a new paragraph, with a comment.
11. **Averages over a numerator**: (241), (242), (243) and (251)–(255) print the average bar over the
    numerator only (`\frac{\overline{d\epsilon}}{da_1}`, `\frac{\overline{du}}{d\Theta}`,
    `\frac{\overline{dA_1}}{da_1}`). This is kept as printed.
12. **Integral dots**: `\cdots` between the integral signs, as survey.yml prescribes. The print sets the
    dots low (ch1 uses `\ldots`, ch10 `\cdots`). The book should settle one.
13. **Overline extent**: (204) runs the overline over the exponent 2 as well, while (205) stops before it.
    Both are written `\overline{(\epsilon - \bar\epsilon)^2}`, a typographic difference.
14. **Reader's marks** (pencil asterisk and stroke on PDF 98, a box round (228) on PDF 101, a tick
    over q_1 on PDF 106) are not transcribed. A comment records the first two.
15. The heading word "Returning" is in small capitals in the print. It is ordinary case here, with a comment.

## Renumbered divisions

None.

## Conventions to add

- Integral word limits: `\cdots` or `\ldots` between the signs (see Judgment 12). The book needs one choice.
- An average restricted to one energy: `\overline{A_1}|_{\epsilon}`, as in ch10's `\overline{u}|_{\epsilon}`.
- An average bar printed over the numerator of a derivative: `\frac{\overline{du}}{d\Theta}`, kept as printed.
- Displays inside footnotes: `<m>\displaystyle ...</m>` with a comment, as in ch1.

## Unreadable

Nothing.
