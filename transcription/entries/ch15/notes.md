# Notes: ch15, Chapter XV. Systems composed of molecules

PDF pages 211-231 (printed 187-207). The last entry of the book; it ends on PDF 231 with
"constant." and a library stamp (not transcribed).

## What was done

- Pass 1: read every page image with `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; every
  display read from zooms (300-600 dpi, boxes taken from `./scan lines`, pixels =
  points × 2.083). Equations (498)-(563), all present, each with `<!-- Original: (N) -->`,
  `xml:id="ch15-eq-N"`, `number="yes"` (PreTeXt prints 15.n, as the book's conventions say).
  Nine footnotes. No figures, tables, theorems or divisions.
- Display count per page checked against the file: PDF 214: 3; 215: 3; 216: 4 (one
  unnumbered); 217: 2; 218: 4; 219: 3; 222: 6; 223: 3; 224: 8 displays for 11 numbers
  ((530)-(531) and (533)-(535) are one display each, as printed); 225: 4 (one unnumbered);
  226: 4; 227: 3 (H = ... unnumbered; η = ... shares a display with (545)); 228: 9 (one
  unnumbered); 229: 7; 230: 2 unnumbered.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 212, line 1: "indentification" (for "identification").
- PDF 216, eqs. (504), (505), (506): the exponents read "μ1ν1 ... μhνh" with no "+" before
  μhνh. The same sum has "+" in (498)-(503) and from (509) on. (525) on PDF 224 also prints
  "Ω + μ1ν̄1 . . . μhν̄h − ϵ̄" without the "+", while (526) has it.
- PDF 217, eq. (508), third line: the last exponent is printed (μh + νh)/Θ; the lines
  before and after have (μh + ch)/Θ. Read at 600 dpi: νh, not ch.
- PDF 217, last line: "equilbrium".
- PDF 224, eq. (531): "dΨ = dϵ + Θ dH̄ + H̄ dΘ", with ϵ unbarred, where (528) and (529)
  have dϵ̄.
- PDF 226, eq. (541): no bar over the numerator (ν1 − ν̄1)², which (539) and (542) give as
  an average. Checked at 600 dpi: no bar printed.
- PDF 227, eq. (548): two dots, "μ1ν1 . . + μhνh"; written with `\ldots` like the others
  (comment in the file).
- PDF 228, eq. (554): the last term of the exponent is d²ψ/dνh², without the "gen" of the
  other terms (and of the same term in (553) and (557)).
- PDF 228: "probabilty" ("The prob-/abilty that the values").
- PDF 230: "compare with H̄ is the average in a petit ensemble" prints H̄ (the barred
  upright H); kept.
- PDF 230: the second notation display ends "= |ν1 ... |νh," with no "log"; kept.

## Broken letters read at their sensible reading (comment in the file, not a question)

- PDF 218: "since" prints with a damaged c ("sinre"); written "since", no comment needed.
- PDF 220: "energy is nc longer": a broken o; written "no", with a comment.
- PDF 221: "gencric phases": a broken e; written "generic", with a comment.
- PDF 221: "It‘is": a speck; written "It is".
- PDF 226: "in' the": a speck; written "in the".
- PDF 226, after (543): a stray "]" in the right margin of the display; not transcribed.

## Judgments for the reviewer

- **≦** (PDF 217, (507), (508)): written `\leqq`, the printed glyph (double bar). The rule
  "plain standard rendering" might prefer `\leq`; see Conventions to add.
- **Summation sign** (passim): the small capital sigma with subscript, `\Sigma_{\nu_1} \ldots \Sigma_{\nu_h}`,
  and the bare `\Sigma\bar{\nu}_1\,d\mu_1` of (525)-(535), not `\sum`.
- **Determinants (560), (561)** (PDF 229): `vmatrix`, four columns (first, second, dots,
  last), with the two printed rows of dots as rows of `\cdots`. The `md` has no `mrow`, so
  the `\amp` belongs to the matrix; please check the PDF build sets it as one equation.
- **Margin words** "i. e.," (PDF 216, 217) are inside the displays (`\textit{i.\ e.,}`);
  "where", "and", "or", "we have", "If we set", "that is," (PDF 218, 222, 224, 227, 228,
  229) are prose between displays.
- **Averages** `\overline{u}\big|_{\text{grand}}` (PDF 222) follow the convention written
  for `\overline{\mathrm{H}_{\text{gen}}}\big|_{\text{grand}}`. The printed sign is an
  overline turning down into a vertical stroke.
- **Bars over primed quantities** (PDF 226, (544) and the text after it): `\bar{\nu}_1'`, the bar
  over ν only, as printed.
- **Paragraph breaks** taken from the indents in `./scan lines`: new paragraphs at "The
  probability-coefficient of a generic phase in the third" (PDF 219), "The corresponding
  thermodynamic equations" (224), "This shows that" (229), "Now, by (553)" (229); the text
  after a display with no indent stays in its paragraph (e.g. "The value of ϵp", PDF 217;
  "This is evidently", PDF 230).
- **"co-efficient"** (PDF 220): printed "co-effi-/cients" with a hyphen mid-line, kept
  "co-efficients"; and "co-/efficient" broken at a line end, written "coefficient", the
  spelling of the same phrase "coefficient of probability" on PDF 212 (comment in the file).
- **Footnote PDF 224**, "Transactions Connecticut Academy" as `<pubtitle>`.
- **Reader's marks**: pencil and red-pencil underlines, brackets and crosses on PDF 211-231
  ("generic phases", "not", "specific" on PDF 231 are underlined in red pencil but printed
  upright); not transcribed. Library stamps on PDF 216 and 231.

## Cross-references to other entries

- `(92)<!-- XREF: ch4, (92) -->` (PDF 216): eq. (92) is on PDF 58, Chapter IV.
- `See Chapter IV, page 35.` footnote (PDF 217): `xref` to ch4 for "Chapter IV" and
  `<!-- XREF: ch4, page 35 (PDF 59), ... -->` for the page.
- `(114)`, `(117)` (PDF 224) and `(114)`, `(112)` (PDF 225): Chapter IV, PDF 68-69
  (confirmed with `./scan pagetext 68 69`).
- `See page 184-186.` footnote (PDF 229): ch14, PDF 208-210.
- "Chapter IV" (PDF 215, 218, 225) and "Chapter XIV" (PDF 225): `xref` to `ch4`, `ch14`.
- Footnote PDF 224: Transactions of the Connecticut Academy, Vol. III, outside this book.

## Renumbered divisions

None.

## Conventions to add

- ≦ is `\leqq` (PDF 217).
- The small summation sign is `\Sigma` with a subscript (`\Sigma_{\nu_1}`), not `\sum`.
- A determinant's printed rows of dots are rows of `\cdots` in a `vmatrix`.
- An average in a named ensemble is `\overline{u}\big|_{\text{grand}}`, extending the
  H/η entry already in the conventions.

## Unreadable

Nothing.
