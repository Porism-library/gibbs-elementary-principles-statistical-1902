# Notes: Chapter XIII (ch13), printed pages 152-164, PDF 176-188

## What was done

- Pass 1: read every page image with `./scan pagetext 176 188` beside it. The manifest is
  in `transcription/entries/ch13/manifest.md`.
- Pass 2: wrote `source/entries/ch13.ptx`. The prose comes from the OCR, checked against the
  page images. Every display, and every inline formula with bars or accents, was read from
  zooms at 270-600 dpi (`zoom/`). The chapter begins at the top of PDF 176 and ends at the
  foot of PDF 188. Chapter XIV begins on PDF 189.
- Pass 3: `./scan validate`: clean, and every reference has its target.

Contents: equations (455)-(481), 27 numbered (`ch13-eq-455` … `ch13-eq-481`). 5 unnumbered
displays. 4 footnotes. No figures, no new macros, no divisions.

Displays on each page (scan / `md` in file): PDF 176-180 0/0, 181 2/2, 182 3/3, 183 6/6,
184 8/8, 185 4/4, 186 8/7, 187 2/2. On PDF 186 the "etc." centred below (477) is a second
`mrow` (unnumbered) of the (477) `md`, not an `md` of its own.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- (466), PDF 184: the ε₁″ in the first fraction on the right has no bar. The other three
  ε's have bars. Checked at 600 dpi.
- PDF 187, the sentence after (481): "between W̄, ε̄₁ − ε̄₁″, ε̄₂′ − ε̄₂″, etc.": the first
  ε̄₁ has no prime. Checked at 600 dpi.
- PDF 185: "the ensemble to which ε₁ and η₁ relate" is printed without bars. Earlier on the
  same page, "to which η̄₁ and ε̄₁" has them. Both checked at 600 dpi.

## Judgments for the reviewer

- **≦ / ≧.** Every inequality in the displays has the double-bar sign (`\leqq`, `\geqq`):
  the first display on PDF 181, (461)-(467), (470)-(472), (474)-(479), (481) and the two
  unnumbered displays at the foot of PDF 184. The inline signs on PDF 180 (`D > D̄|ₚ`,
  `D < D̄|ₚ`) and PDF 185 ("the sign < in (472)") are plain > and <. All were read on zooms.
- **(481), PDF 187.** The bar over W is faint but visible at 600 dpi: `\overline{W}`, with a
  comment in the file.
- **Path average, PDF 180-181.** It is printed as D with a bar and a vertical rule with
  subscript p, written `\overline{D}|_p`.
- **"2 n", PDF 177.** It is printed with a space between the 2 and the n, written `2\,n` and
  `2\,n - 1`.
- **Faint marks** (sensible reading kept, with a comment in the file where it is inline):
  - PDF 178: a small slanting mark after "(η̄)" before "at that time", read as a speck, not a
    prime.
  - PDF 184: a speck after the last Θ₂ of (466), not read as a full stop.
  - PDF 186: "encrgy". The bar of the second e did not print. Transcribed "energy", with a
    comment.
  - PDF 176: a dot in "we·shall" (footnote). PDF 185: a mark in "arbitrary,-may". PDF 177:
    a mark over "considered". All are specks and are ignored.
  - The pencil marks in the margins of PDF 187 and 188 are a reader's marks and are not
    transcribed.
- **Run-in words before displays** ("or", "which gives", "Hence", "or, since") stand in the
  left margin on the page. In the file they are text between `md`s, as in ch11.
- **The display group on PDF 184-185.** The two unnumbered inequalities at the foot of PDF
  184 and "Hence (470)" on PDF 185 are one paragraph. The page comment is inside it.

## References

- Chapter I (four times), Chapter IV, Chapter X and Chapter XI are `xref`s to `ch1`, `ch4`,
  `ch10` and `ch11` with `text="custom"` and the printed words.
- "Theorem III of Chapter XI" (PDF 184, 185, 186) is an `xref` to `ch11-theorem-3`. The
  footnote "See Chapter XI, Theorem VII." (PDF 183) is an `xref` to `ch11-theorem-7`.
- Footnote on PDF 182: "See Chapter IV, page 37." Chapter IV is an `xref` to `ch4`. "page 37"
  is kept as printed, followed by
  `<!-- XREF: ch4, page 37 (PDF 61), ... eqs. (96), (97) -->`, since ch4 is not transcribed
  yet.
- "In the last chapter" and similar phrases are plain words, not references.
- Every equation reference in the chapter ((463), (467), (472), (473)) is an `xref` to its
  `ch13-eq-N`.

## Renumbered divisions

None.

## Conventions to add

- The bar of an average (η̄, ε̄) is `\bar{...}`, with primes and subscripts outside:
  `\bar{\eta}_1''`. The wider bar over a capital (W̄, D̄) is `\overline{...}`.
- The path average D̄|ₚ is `\overline{D}|_p`.

## Unreadable

Nothing.
