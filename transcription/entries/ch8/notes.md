# Notes: ch8, Chapter VIII, On certain important functions of the energies of a system

PDF 111-123 (printed pp. 87-99). The chapter begins at its heading on PDF 111 and ends at the foot
of PDF 123; Chapter IX begins on PDF 124.

## What was done

- Pass 1: manifest in `manifest.md`.
- Pass 2: `source/entries/ch8.ptx`. Prose from `./scan pagetext`, checked line by line against
  zooms; every display read from zooms (300 dpi, 400-900 dpi for small type and the footnotes).
  Page comments for pp. 87-99. Paragraph breaks follow the printed indents. When a line after
  a display is flush left, it stays in the same paragraph.
- Pass 3: `./scan validate`: clean, and every reference has its target.

Counts: equations (265)-(316), all 52 present, each `number="yes"` with an `Original` comment;
59 `md` elements in all, which matches my count of displays page by page (111: 3, 112: 5, 113: 3,
114: 3, 115: 7, 116: 6 (the four-line display with (287) counted once), 117: 3, 118: 3, 119: 10, 120: 4, 121: 6,
122: 5, 123: 1). The displays in the footnotes on PDF 117 (4) and PDF 118 (7) are
`<m>\displaystyle ...</m>` with a comment, as ch1 does, because PreTeXt allows no `md` in a `fn`.
8 footnotes. No figures and no new macros.

## Original kept as printed (reviewer please check)

- **PDF 121, (311)**: the printed numerator of the last term is `(\epsilon_q - \epsilon_q')` with **no
  square**. A "2" stands above it, but at 900 dpi it is lighter and reddish, unlike the type, and
  sits higher than the printed square in (310). I read it as a reader's ink correction and left it out,
  with a comment. If a reviewer judges it printed, add `^2`.
- **PDF 117, footnote ***: "in which ε̇_q is a quadratic function": a sharp dot stands over the ε.
  It is transcribed `\dot{\epsilon}_q` as printed, with a comment. It is probably a stray mark,
  since this is the potential energy ε_q of the preceding footnotes.
- **PDF 114, (274)**: the exponent has ψ_q (confirmed at 600 dpi). The next sentence ("where ψ may be
  determined") and (275) have plain ψ (also zoomed). Kept as printed.
- **PDF 118, footnote ***: the integral for the total energy has lower limit 0, although the integrand
  has (ε − ε_a)^{n−1} and the integral before it has lower limit ε_a. Kept as printed.
- **PDF 116**: the first line of the display with (287) ends `(2\pi\Theta)^{n/2}`, and the next lines `(2\pi)^{n/2}`.
  This is as printed and correct.
- PDF 115: "Since Δ_p is function of the coördinates alone" (no "a"), as printed.
- PDF 111: (265) and the two displays after it have no limits written, as printed. (273), (279), (283), (285),
  (286), (288), (289), (291), (297), (307), (310), (311), (313) have no closing punctuation on the
  page. (270) ends with a comma before a new sentence. All kept.

## Judgments

- **Footnote marks on equation numbers** (*(289) on PDF 117, *(291) and †(292) on PDF 118):
  a `fn` cannot stand in an `md`, so each footnote comes right after its display, with an
  `Original` comment saying where the mark is printed.
- **The display with (287)** (PDF 116): one `md` of four `mrow`s; only the third, which carries the number on
  the page, has `number="yes"` and the id `ch8-eq-287`.
- **The dotted Δ**: on PDF 115 ("or Δ_q̇^{½} dq̇_1 … dq̇_n") and in both footnotes, the subscript of Δ is a
  q with a dot. It is written `\Delta_{\dot{q}}`.
- **The bracket in (313)**: the large left bracket is worn and could be read as a parenthesis at its top.
  It is taken as a square bracket, since it matches the closing one, which is clearly square.
- **"where"** before `e^{\psi_p/\Theta} = (2\pi\Theta)^{-n/2}` (PDF 116) is printed on the display's
  line at the left margin. It is written as prose before the `md`, and so is the "and" before
  the last line of the footnote display on PDF 118 and before (299).
- The tall inline fraction on PDF 121 ("as 1/(2π)^{n/2} d^{n/2}V/dε^{n/2} of ε") is set in the
  sentence on the page, so it is `<m>` with `\dfrac`, not a display.
- ½ is written `\frac{1}{2}` throughout, whether the page sets it small or large (the conditions in the
  footnote on PDF 118 have a full-size ½).
- "foot-notes" (PDF 117) is hyphenated mid-line and kept. "The extension in phase" on PDF 112 is printed without
  hyphens, and kept so. Elsewhere the page has "extension-in-phase", "extension-in-configuration" and so on.
- The reader's pencil boxes, underlinings and margin marks (e.g. PDF 112, 113, 116, 117) are not
  transcribed. The comment at the head of the chapter says so.
- The faint specks on PDF 115 (below (283)) and PDF 116 are noise.

## References

- Within the entry: equations by `xref`. "page 90" (PDF 120) is an `xref` with `text="custom"` to
  `ch8-p-continuity`, the paragraph on p. 90 about fictitious continuity.
- To ch4, which is transcribed: `ch4-eq-92`, `ch4-eq-93`, `ch4-eq-108`. "Chapter IV, p. 35" (footnote, PDF 111):
  `xref` to `ch4` and to `ch4-p-finite-integral`. The OCR read "p. 36", but the zoom shows "35".
- To untranscribed entries, by XREF comments: "pages 54, 72, 77, and 79" (footnote, PDF 117) →
  ch5 p. 54 (PDF 78), ch7 pp. 72, 77, 79 (PDF 96, 101, 103). "See page 77" (footnote †,
  PDF 118) → ch7 p. 77 (PDF 101), probably at *(228).
- The footnote on p. 93 has `xml:id="ch8-fn-quadratic"`, the target of ch14's "See foot-note on page
  93". ch10's references to (266), (288), (289), (292), (298), (299), (301), (305)-(307), (316) can
  link to `ch8-eq-N`.

## Renumbered divisions

None.

## Conventions to add

- Δ with a dotted subscript q: `\Delta_{\dot{q}}`.
- A footnote mark printed before an equation number (*(289)): the `fn` goes right after the display,
  with an `Original` comment.
- ½ in formulas: `\frac{1}{2}` whatever its printed size.

## Unreadable

Nothing.
