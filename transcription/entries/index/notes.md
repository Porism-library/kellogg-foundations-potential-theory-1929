# Notes: Index (printed pp. 379–384, PDF 393–398)

## What was done
- Read the six pages on the page images and transcribed every entry from 300-dpi zooms of each half-column (twelve zooms, in `zoom/`), with the OCR text only as a guide; accents and faint marks checked at 600 dpi (Föppl, Hölder, "continuum").
- `source/entries/index.ptx`: root `appendix xml:id="book-index"` kept; title "Index". Each letter group is a `p` with an unmarked `ul` (`marker=""`); subentries are nested `ul`s that follow the printed indentation. Page comments at each printed page.
- Correction after the first check: every list item that holds a heading and a nested sublist (80 of them) now wraps both in one `p` (`<li><p>heading <ul>…</ul></p></li>`), because PreTeXt drops text set beside a nested list. No words changed.
- `./scan validate`: clean; every reference has its target.
- No macros added to `main.ptx`; no figures; no `xml:id`s added.

## Judgments for the reviewer
1. **Markup of the index.** A printed index has no PreTeXt equivalent (PreTeXt builds its own index from `idx`), so it is transcribed as nested unmarked lists, one list per letter group. The two-column layout and the bold initial letter of each group are not reproduced (typography).
2. **Page numbers kept as text, not linked.** Each page number points to a page of another entry. The job's rule for page references (an `XREF` comment for each one) would mean well over a thousand comments; I left the numbers as plain text, which is what the index prints. If the book wants links, a script could map the numbers to the `<!-- page N (PDF M) -->` comments in the chapter files. **Please decide.**
3. **Personal names in ordinary case.** The index prints names in capitals and small capitals (ABRAHAM, ASCOLI), and that is the only thing that tells a person from a subject ("Ascoli, 265" and "Ascoli, theorem of, 265"; "Gauss" and "Gauss' integral"). I followed the book's convention (ordinary case, as in the chapters and the Bibliographical Notes), so the distinction is lost. A reviewer may prefer some markup for names.
4. **"See also" lines set on their own line** (Force: "See also attraction.", PDF 395; Harmonic: "See also potential", PDF 395; Regular: "See also arc, curve, surface, surface element.", PDF 397) are printed indented further than the subentries. They are transcribed as the last item of the sublist, with a comment.
5. **Repeated heading at the column top.** PDF 397: the right column begins "Potential, logarithmic, 63, …", repeating the heading of the Potential entry that ends the left column. Kept as printed, as a separate top-level item, with a comment.
6. **Nesting where the indentation is ambiguous.** PDF 393 "Boundary": "solutions, 311" is at the turnover indent below "problem of potential theory, first, 236, second, 246, third, 314", and "reduced, 336" deeper again: transcribed as level 3 and level 4. PDF 393 "Analytic": "of harmonic functions, 220" deeper than "character of Newtonian potentials" (level 3). PDF 397 "Open": "surface, 112" deeper than "regular curve" (level 3, i.e. open regular surface).
7. **Printer's imprint.** "Printed by Oscar Brandstetter. Leipzig." at the foot of p. 384 (PDF 398) is kept as a final paragraph, with a comment. It is not a running head or signature, but a reviewer may prefer to drop it.
8. Line-end hyphens joined: "polyno-mials" (PDF 394), "solu-tion" (PDF 394), "inde-pendent" (PDF 396), "sur-face element" (PDF 397), "exten-sion" and "con-formal" (PDF 398), "attrac-tion" (PDF 395). Kept hyphens printed mid-line: non-homogeneous, Many-valued, Self-potential, Arithmetico-geometric, Bolzano-Weierstrass, Heine-Borel, Cauchy-Kowalewski, Cauchy-Riemann, Riemann-Weber.
9. "Continuously differentiable" (PDF 394) is printed with almost no space in a tight line ("Continuouslydifferentiable"): written with a space.

## Unreadable / supplied
- PDF 393, right column: "Characteristics … of the kernel of potential theory, 30?" — the last digit is cut off by the edge of the scan. Supplied as **309**: what is left is the top of a 9, and Chapter XI § 11, "The Characteristic Numbers of the Special Kernel", begins on p. 309 (ch11.ptx). `UNREADABLE` comment kept.
- PDF 393: final letter of "electrostatic" (Conductor entry) cut off at the edge; the word is certain.

## Faint or broken marks (sensible reading, comment in the file)
- Föppl (PDF 395), Hölder (PDF 396): the umlaut over the small-capital O is worn to one stroke like an acute; read as ö (as the Bibliographical Notes did for Föppl).
- Möbius (PDF 396): the umlaut shows as one mark; read as ö.
- "Neumann, F , 377" (PDF 397): the full stop after F is faint; read "F.".
- "of a harmonic function" (Derivative, PDF 394): the o is broken. "Lamellar" (PDF 396): the L is broken.
- Stray specks after "254" (Developments, PDF 394) and "Perkins, 244" (PDF 397): not transcribed.

## Looks wrong in the original (kept as printed)
- PDF 396: "Holder condition" without umlaut, just under "Hölder" (comment `As printed`). The chapters print "Hölder condition".
- PDF 393: "Cauchy-Kowalewski existence theorem 245" and "Cauchy-Riemann differential equations 341": no comma before the page number.
- PDF 395: "Gravity, 1, 3, 20, 21 See also attraction and force.": no full stop after 21.
- PDF 394: "Coordinates" without diaeresis, where pp. 383–384 print "coördinates".
- PDF 395: "Frechet" without accent (the chapters mostly print "Fréchet" too, once "Frechet").
- The alphabetical order is not strict in places (Bray before Bouligand; Laplacian and Laplace's differential equation before Lagrange; Wien, Weinstein, Wiener, Weierstrass after Whittaker; Neighborhood after Newton's law; Interior before Integral; Curtiss before Curl): kept in the printed order.

## Latin/Greek letters
- The only Greek letter is the bold γ (PDF 395, first entry of G), clearly γ by its descending loop; consistent with the book's γ for the constant of gravitation.

## Renumbered divisions
None.

## Conventions to add
- An index in the original: transcribed as nested unmarked lists (`ul marker=""`), one `p` per letter group, page numbers as plain text; names in ordinary case. An item with subentries is `<li><p>heading <ul>…</ul></p></li>`.
