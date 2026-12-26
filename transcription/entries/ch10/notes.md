# Notes: Chapter X (ch10), printed pp. 115-128, PDF 139-152

## What was done
- Pass 1: I read all 14 pages, each page image next to the OCR (`./scan pagetext`). The
  manifest is `manifest.md`.
- Pass 2: `source/entries/ch10.ptx`. Prose is from the OCR, checked against the page images:
  line-end hyphens joined, "codrdinates" corrected to "coördinates" as printed. Every
  display was read from zooms at 270-300 dpi, and doubtful glyphs at 600-700 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 64 displays (46 numbered, (373)-(418), plus 18 unnumbered), the same number as
  the pages, counted page by page: 140:1, 141:4, 142:2, 143:7, 144:7, 145:3, 146:8, 147:5,
  148:7, 149:5, 150:4, 151:6, 152:5. There are 9 footnotes and no figures.
- No macros were added to `main.ptx`.

## Numbering
This is a book, so equations use PreTeXt's chapter numbering (10.1-10.46), with
`number="yes"` on each one. The printed book-wide number is in an `<!-- Original: (N) -->`
comment and in the id `ch10-eq-N`. In the displays of two lines ((400), (406), (407)), only
the last line is numbered, as printed. In print, (414) has its number on its own line
because the formula is long; here it is one line.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 145 (p. 121): "which shows that dφ d log V approaches the value unity". There is no
  solidus between dφ and d log V (600 dpi). It is transcribed as `d\phi \quad d\log V`.
- PDF 147 (p. 123): "The denominator in this case becomes ϵ^φ dϵ". The base is the same
  lunate ϵ as in dϵ, where e^φ is meant (600 dpi).
- PDF 150 (p. 126), eq. (407), second line: the exponent is −(ϵ−ϵ′)/ω² + φ, without the
  square that the first line and (408) have (600 dpi).
- PDF 151 (p. 127): "If n < 2, we shall have also e^φ = 0". The sense (e^φ vanishes at
  V = 0 when n > 2, cf. p. 122 and p. 126) suggests ">", but the zoom shows "<".
- PDF 152 (p. 128), eq. (417): the numerator begins "de" with a closed italic e, where (416),
  (418) and the final display have dϵ (600 dpi).

## Judgments for the reviewer
- **PDF 148 (p. 124), eq. (400), first line.** After the average bar over dφ_{1p}/dϵ_{1p},
  the place for the subscript holds a grey, handwritten-looking ϵ, larger than the type. I
  take it for a reader's pencil mark, like the other pencil marks in this copy (PDF 149,
  150), and do not transcribe it: the bar is written `\left. ... \right|` with no subscript,
  and a comment says so. If a reviewer judges it printed, add `_{\epsilon}`.
- PDF 148, eq. (400), second line: the two numerators are read as d e^{φ_p} and d e^{φ}
  (closed e, at 700 dpi). One of them has a speck on it.
- **Average notation.** The book prints ū|_ϵ with the overbar and the vertical stroke
  meeting in a corner. It is written `\overline{u}|_{\epsilon}`, and around a fraction as
  `\left.\overline{\frac{..}{..}}\right|_{\epsilon}`. See "Conventions to add".
- Multiple integrals printed as ∫∫ and ∫∫∫ are written `\iint` and `\iiint`, the standard
  forms. The integrals over "all / phases" follow the survey's form,
  `\int\limits_{\text{phases}}^{\text{all}}\cdots\int`.
- **Paragraphs** follow the indentation on the page. "Accordingly" (PDF 148) and "Again, if
  n_1 > 2" (PDF 148) are indented, so each starts a paragraph. "We have therefore" (PDF 144)
  and "It will be observed" (PDF 152) are flush, so each continues the paragraph before it.
- **The † footnote on PDF 142** runs onto PDF 143 in two paragraphs. They are joined into one
  `fn`, because a footnote holds no `p`. A comment inside the footnote marks the page break.
- The words "or" and "or again" that the page sets at the left of a display are text
  between the displays.
- **Chapter references.** "Chapter IV" and "Chapter VIII" are `xref text="custom"` links
  to ch4, ch8 and ch9, with the printed Roman numeral as the link text.
- There are no Latin/Greek look-alikes in doubt: ω, ϵ, φ, ψ, Θ, and v (only in "u and v")
  are clear.

## Page references
- "the method described on page 116" (PDF 148) is an xref to `ch10-p-gaussian-density`
  (PDF 140).
- "this chapter, page 119" (PDF 152, footnote) is an xref to `ch10-p-temperature` (PDF 143).
- "Compare Chapter IV, pp. 35 ff." (PDF 145, footnote) has the comment
  `XREF: ch4, page 35 (PDF 59)`.
- "See Chapter IX, page 111" (PDF 152, footnote) has the comment
  `XREF: ch9, page 111 (PDF 135)`.

## References to equations in other chapters
I found the chapter ranges from the OCR: ch8 holds (265)-(316), ch9 holds (317)-(372).
Cited from ch8: (266), (288), (289), (292), (298), (299), (301), (305), (306), (307), (316).
Cited from ch9: (322). Each one has an `XREF` comment.

## Renumbered divisions
None.

## Conventions to add
- The microcanonical and canonical averages ū|_ϵ and ū|_Θ, where the overbar meets a
  vertical stroke: `\overline{u}|_{\epsilon}`, `\overline{u}|_{\Theta}`, and around a
  fraction `\left.\overline{\frac{d\phi_p}{d\epsilon_p}}\right|_{\epsilon}`. Chapters XI and
  later probably use it too.
- Double and triple integrals printed as separate signs with no limits are `\iint` and
  `\iiint`.

## Marks not transcribed
Readers' pencil marks: the line under the first two lines of PDF 139, a cross in the margin
of PDF 149, a loop and writing on PDF 149-150, strokes in the margins of PDF 144 and 150,
and the ϵ on PDF 148 noted above. The running heads and page numbers are left out as well.
