# Notes: ch9, Chapter IX, The function φ and the canonical distribution

Printed pages 100–114, PDF 124–138. The file is `source/entries/ch9.ptx`.

## What was done

- Pass 1: read all 15 page images alongside the OCR (`./scan pagetext 124 138`) and wrote
  `manifest.md`.
- Pass 2: took the prose from the OCR and checked it line by line against the page images.
  The OCR was badly garbled where a reader's pencil marks cross the text (PDF 125, 126), and
  those lines were read from the image alone. Every display was read from zooms at 300–800 dpi.
  Equations (317)–(372) are all present, with ids `ch9-eq-317` … `ch9-eq-372`. Ch10 already
  points at `ch9-eq-322`. There are also 20 unnumbered displays and 9 footnotes.
- The displays on each page were counted against the scan, and the counts match.
- Pass 3: `./scan validate` is clean, and every reference has its target. Validation asked for a
  `shorttitle` because the title contains `<m>\phi</m>`, so I added one with a plain φ.
- No macros were added, and no figures were cropped (the chapter has none).

## Cross-references

- Within the entry: `xref` to `ch9-eq-NNN`. The ranges "(362)–(372)", "(364)–(368)" and
  "(363)–(372)" are written as `xref first= last=`.
- To ch4, which is already transcribed: (104) and (112) are `xref` to `ch4-eq-104` and `ch4-eq-112`.
- Comments for targets not yet in the book: (191) and (252) are in ch7, because ch7 begins at
  (178). (269), (275), (289) and (314) are in ch8, because ch8 begins at (265).
- "See page 96" (footnote, PDF 124): `<!-- XREF: ch8, between (305) and (306), page 96 (PDF 120), ... -->`.
  It points to the passage saying that e^φ vanishes for the least value of ε when n > 2.
- "as shown on page 101" (PDF 133): `xref text="custom"` to the paragraph `ch9-p-brackets-vanish`
  (PDF 125), which argues that the bracket vanishes at the limits.
- "Chapter VII" and "Chapter XIV": `xref text="custom"` to `ch7` and `ch14`, as in other entries.
  "the last chapter" (PDF 131) and "a subsequent chapter" (PDF 128) are left as words.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

1. **(325), PDF 126**: the page prints (ψ **+** ε̄)/Θ = η̄. (331) and η = (ψ−ε)/Θ call for a
   minus. A reader's pencil blot covers the top of the sign, but the stroke below the bar is
   the printer's ink, so the sign reads as "+".
2. **(328), PDF 126**: the suffix of the last factor reads "a, q" at 600 dpi. One might expect
   "p, q" here, since A₁ = −dε/da₁ is taken at constant p, q.
3. **PDF 130, prose after (345)**: "The order of magnitude of η̄ **−** φ₀ is therefore that of
   log n". (345) has η̄ + φ₀. Checked at 600 dpi: it is a minus.
4. **(354), PDF 132**: the first denominator is printed dε₂² (a subscript 2 as well as the
   square). Checked at 800 dpi.
5. **Inequality chain, PDF 134**: the last factor is printed e^{−ε′/Θ′} with a prime on ε
   (checked at 700 dpi). The next page argues that this member vanishes for ε = ∞, so the prime
   looks like a misprint.
6. **(369), PDF 136**: the last member is printed −\overline{(d²φ/dε²)²}, squared (checked at
   700 dpi). The footnote on PDF 131 and the case h = 2 on PDF 136 both have −\overline{d²φ/dε²}
   with no square.

## Faint or damaged marks (sensible reading kept, with a comment in the file)

- (343), PDF 130: a reader's pencil mark covers the "1" of the exponent −1 and the suffix 0.
  Both are legible.
- (353), PDF 132: the 2s of d²η and dε² in the first fraction are broken in the print. Read as 2.
- PDF 132: a faint dot after the dash of "'law of errors' —", probably a speck. Not printed.
- PDF 137: the s of "is" in "it is easy" is blotted. Read as "is".

## Judgments for the reviewer

- **Bars of average on differential coefficients.** The book prints the bar over the numerator
  only (d̄φ over dε). I wrote `\overline{\frac{d\phi}{d\epsilon}}`, as ch10 does. Where the page's
  bar plainly covers more, I followed its extent: over u and dφ in (359), (363) and the footnote
  on PDF 133; over the whole product in (329), (349), (363)–(368). In the footnote on PDF 133 it
  is not clear whether the bar over "u dη/dε" starts over the u. I followed (359), whose bar
  covers u (PDF 133).
- **Footnote marks on equation numbers.** (359), (367) and (369) print the mark before the
  number ("*(359)"). PreTeXt allows no `fn` in a display, so each footnote hangs right after its
  display, with a comment.
- **Footnotes with displays** (PDF 129, 131, 133) are written as inline `\displaystyle` `m`,
  because a `fn` holds no `md`. This follows ch1.
- **(323)** has two `mrow`s, and only the last line, which carries the number, is numbered.
  (338), (339) and (345) set the number on a line of its own because the formula is wide. Each is
  a single line here.
- **"or", "and", "whence" beside a display** (PDF 126, 132, 135, 136) are words in the running
  text before the display.
- The heading is printed in capitals with a full stop. The title is in sentence case, as in the
  other entries.

## Renumbered divisions

None. The chapter has no subdivisions.

## Conventions to add

- An averaged differential coefficient, printed with the bar over the numerator, is written
  `\overline{\frac{d\phi}{d\epsilon}}` (whole fraction). This follows ch10's practice; the
  conventions file does not yet state it.
- ≦ is `\leqq` (as already used in ch11, ch13–ch15).
- A chapter title containing φ gets `<shorttitle>` with a plain φ, for the validation check.
