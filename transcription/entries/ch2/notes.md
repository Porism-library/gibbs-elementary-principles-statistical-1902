# Notes: ch2, Chapter II (printed pages 20-25, PDF 44-49)

## What was done

- Pass 1: read the OCR text of PDF 44-49 and each page image, and wrote `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch2.ptx`, from the heading on
  PDF 44 to the end of PDF 49 (Chapter III begins on PDF 50). Prose from the OCR checked
  against zooms of every paragraph. Every display was read from zooms at 300-600 dpi.
  Page comments for pages 20-25.
- Pass 3: `./scan validate`: clean, and every reference has its target.

Counts: 23 numbered displays, (48)-(70), ids `ch2-eq-48` ... `ch2-eq-70`, each with
`number="yes"` and `<!-- Original: (N) -->` (PreTeXt shows 2.1-2.23); 3 unnumbered displays;
1 footnote (`ch2-fn-1`). Displays per page against the scan: 44: 2, 45: 3, 46: 2, 47: 4,
48: 10, 49: 5. The file has the same.

No figures, no tables, no new macros.

## References

- "equation (33)", twice on PDF 47: `xref` to `ch1-eq-33`, which exists in ch1's file.
- (58), (59) on PDF 48 and (68) on PDF 49: `xref`s inside the entry.

## Looks wrong in the original (kept as printed)

- PDF 46, last lines of text: "in terms of p_1'', ... q_1''": the last term is q_1'' (seen at
  600 dpi), where q_n'' is expected. Kept, with a comment.
- PDF 49, eq. (68): no "+" between k²/2 and "...", where (66) and (67) print "+ ... +". Kept,
  with a comment.

## Judgments for the reviewer

- PDF 47, eq. (55), first row: the double accent on P_1 in (p_1'' - P_1'') is broken in the
  print (it looks like "i'"). Read as a double accent, as in the third row. Comment in file.
- PDF 47-48: the limits that sit over (and under) the pair of integral signs in (58)-(60),
  (63), (64) and the unnumbered identity are written `\mathop{\int \ldots \int}\limits^{...}_{...}`,
  so that they stay centred over the pair as printed.
- PDF 48: the second line of the identity has upper limit "kF=k", as printed.
- PDF 47, eq. (55): a right brace and one number for three rows (the middle row is dots).
  Written as `\left.\begin{array}{l}...\end{array}\right\}` in one `md`, as ch1 does for its
  eq. (9). It is not split into `mrow`s, since one number covers the brace.
- PDF 48: "That is" and "whence", printed at the left margin beside (61) and (62), are
  the sentence's prose before each display.
- PDF 49: the trailing marks after (67) and (69) are raised dots; read as full stops.
- PDF 49: k_{R=½} on its own line (unnumbered) is a display `md`.
- The old factorial (|n with a line under it) in (66)-(69) is `\underline{|n}`, as the
  conventions say.
- A reader's pencil marks on PDF 44-49 (asterisks in the margin of PDF 46, underlining,
  brackets in the margins, quotation marks round "corresponds" on PDF 45, a loop round
  "same" on PDF 47) are not transcribed; a comment at the head of the file says so.
- The title keeps the sentence case of the placeholder (as ch1 does). The scan prints it in
  capitals with a full stop.

## Renumbered divisions

None.

## Conventions to add

- Multiple integrals with a limit printed over (or under) the pair ∫ ... ∫:
  `\mathop{\int \ldots \int}\limits^{F=k}_{F=k}` (PDF 47-48).

## Unreadable

Nothing.
