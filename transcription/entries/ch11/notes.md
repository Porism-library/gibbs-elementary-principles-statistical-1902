# Notes: Chapter XI (ch11), printed pages 129-138, PDF 153-162

## What was done

- Pass 1: read every page image with `./scan pagetext` beside it; manifest in
  `transcription/entries/ch11/manifest.md`.
- Pass 2: wrote `source/entries/ch11.ptx`. The prose comes from the OCR, checked against the
  page images. Every display was read from zooms at 278-500 dpi (`zoom/`). The chapter
  begins at the top of PDF 153 and ends on PDF 162. The rest of PDF 162 is blank apart from
  the library's ink stamp, which is not transcribed.
- Pass 3: `./scan validate`: clean, and every reference has its target.

Contents: 9 theorems (Theorems I-IX, `ch11-theorem-1` … `-9`), equations (419)-(454), 36
numbered in all (`ch11-eq-419` … `ch11-eq-454`), 11 unnumbered displays, 2 footnotes. No
figures, no new macros.

Displays on each page (scan / file): PDF 153 3/3, 154 3/3, 155 5/5, 156 3/3, 157 3/3,
158 6/5 (437 and 438 are set as one `md` of two numbered rows, so the page's 6 displays are 5
`md` elements in the file), 159 6/6, 160 7/7, 161 9/9, 162 1/1.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- (430), PDF 156: the differentials are printed `dq_1 … dp_n`, the reverse of the order used
  everywhere else (`dp_1 … dq_n`). Checked at 500 dpi.
- PDF 161, the unnumbered display after "which may therefore be written": the right-hand
  integral has a bare minus sign as its integrand, `∫…∫ − dp_1 … dq_n`, and the display has
  no closing punctuation.
- PDF 161: "only when the distribution in phase of the original ensembles are all
  identical" (the verb does not agree with its subject).
- (446), PDF 160: both denominators are `ΣN_1`. This is probably what the author meant (the
  sum of all the N's), but it is noted here.

## Judgments for the reviewer

- **Theorems.** Each "*Theorem I.*" … "*Theorem IX.*" is a `theorem` with no title. PreTeXt
  numbers them 11.1-11.9, and the printed numeral is kept in the `Original` comment (the
  book rule for books). There is no "Proof" heading, so each demonstration is a run of plain
  paragraphs after its theorem. Theorem VIII's statement runs across the page break from
  PDF 159 to 160, so the page comment is inside its paragraph.
- **Equation numbers.** These are PreTeXt's (11.N). The printed numbers are in the
  `Original` comments and in the ids (`ch11-eq-419`).
- **Integral limits.** "all" over "phases" is written `\int\limits_{\text{phases}}^{\text{all}}\cdots\int`,
  as the survey says. The ε-limits of (421) and the display after it are written the same
  way: `\epsilon=\epsilon'` below, `\epsilon=\epsilon'+d\epsilon'` above.
- **Coördinate lists, PDF 157.** The page prints them with raised, centred dots, so they are
  written `q_1 \cdots q_n,\ p_1, \cdots p_n`, keeping the printed commas (including the comma
  after p_1). In the differentials the dots are on the line, so those use `\ldots`, as in
  ch1.
- **≦ / ≧** in (436), (440), (442), (444), (447), (448), (449) and the unnumbered display
  after (440): these are the double-bar forms on the page, written `\leqq` / `\geqq`. The
  strict signs in (419), (422), (423), (427), (428), (430), (452)-(454) are > and <, read
  on zooms.
- **Σ.** The old-style capital sigma, printed at text size (not as a large operator), is
  written `\Sigma`.
- **Multi-line displays.** (426), (436) and (440) are two lines with the number on the
  second line, as on the page. The number of (424) and of (447) stands on a line of its own
  below the formula. That is typography, and in the file they are ordinary one-line
  numbered displays.
- **The display pairs on PDF 158 and 161.** "and" stands in the left margin before (439),
  and "But since" / "and" before the first two lines on PDF 161. In the file these words are
  text between separate `md`s.
- **Second derivative, PDF 160.** `dP_1{}^2` is printed with the 2 over the subscript 1, and
  is written `dP_1^2`.
- **Faint marks.** A speck after "But since" (PDF 161) and a dot beside "phases" under
  (420) (PDF 153) are ignored. The pencil asterisks in the margin by (447)/(448) (PDF 160)
  and by line 6 of PDF 161, and the pencil arcs around (447)/(448), are a reader's marks
  and are not transcribed.

## References

- PDF 156: "in Chapter IV" is `<xref ref="ch4" text="custom">Chapter IV</xref>`. Its
  footnote "See pages 37–41." is the printed words followed by
  `<!-- XREF: ch4, pages 37-41 (PDF 61-65), ... -->`, since ch4 is not transcribed yet.
- PDF 159 footnote: "See Theorem I" is an `xref` to `ch11-theorem-1`.
- Every equation reference in the chapter is an `xref` to its `ch11-eq-N`.

## Renumbered divisions

None.

## Conventions to add

- The old capital sigma, printed at text size: `\Sigma`, not `\sum`.
- Double-bar inequality signs ≦ ≧: `\leqq`, `\geqq`.
- A coördinate list printed with raised dots (`q_1 ··· q_n`): `\cdots`. Dots on the line
  in products of differentials: `\ldots`.
- An unlabelled theorem printed with a Roman numeral, in a book: no `title`, and the
  numeral kept in the `Original` comment.

## Unreadable

Nothing.
