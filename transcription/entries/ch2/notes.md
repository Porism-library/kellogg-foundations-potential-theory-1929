# Notes: Chapter II, Fields of Force (ch2)

## What was done

- Read every page image of PDF 42–62 next to the OCR (`./scan pagetext`). Used `./scan lines`
  to place zooms, and zoomed every dense display, the Jacobians, the footnotes, and every
  doubtful word.
- Transcribed from the heading "Chapter II. Fields of Force." (PDF 42, below the last
  exercise of Chapter I) up to the heading "Chapter III." (PDF 62), into
  `source/entries/ch2.ptx`: 9 sections, 12 numbered equations, 7 exercise groups (26
  exercises), 2 figures, 7 footnotes, and a page comment for each printed page from 28 to 48.
- Display count checked page by page against the scan: p. 29: 4, p. 30: 6, p. 31: 2, p. 32: 5,
  p. 33: 8, p. 34: 4, p. 35: 5, p. 36: 5, p. 37: 1, p. 38: 2, p. 39: 4, p. 40: 1, p. 41: 2,
  p. 42: 1, p. 43: 4, p. 46: 4, p. 47: 8, p. 48: 2. The file has the same number on each page.
- Cropped Fig. 6 (PDF 48) and Fig. 7 (PDF 55) to `assets/ch2-figure-6.*` and `ch2-figure-7.*`,
  leaving out the printed label "Fig. 6." / "Fig. 7.". Neither was redrawn.
- `./scan validate`: clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Kept as printed (each has an `As printed` comment in the file)

- PDF 46 (p. 32): "occuring" (usual spelling "occurring").
- PDF 49 (p. 35): "und by decreasing a" (should be "and").
- PDF 55 (p. 41): "a continuating of the line of force" (probably "continuation").
- PDF 57 (p. 43): "The integral giving the flux is know as Gauss' integral" (should be "known").

## Faint or broken marks (read at their sensible reading, each with a comment)

- PDF 46 (p. 32): "they a e the integrals": the r of "are" is broken. Transcribed "are".
- PDF 50 (p. 36), footnote: "(p, 45)": the point prints like a comma. Transcribed "p. 45".
- PDF 54 (p. 40), footnote 2: the first letter of "perpendicular" is damaged.
- No final point visible: PDF 45 Exercise 1 of § 2 (after "Z = 0"), PDF 53 Exercise 2 of § 5
  ("any integrals"), PDF 59 Exercise 2 of § 8 ("at that point"), PDF 56 the Exercise of § 6
  ("if such exist", no colon). Left without the point, with a comment.
- PDF 58 (p. 44), Exercise of § 7: "center of the sphere For the field": the point is not
  visible, but a sentence ends there. Supplied, with a comment.
- PDF 45 and PDF 51: Exercise 3 prints no point after its numeral. Recorded in the
  Original comment only.
- PDF 43: the pencil underlining of "A line of force is a curve … at that point." is a
  reader's mark. The sentence is in roman type, so it is not marked `em`.

## Judgments for the reviewer

1. **Theorems stated in the running text** (PDF 52–53, Divergence Theorem; PDF 57, Gauss'
   theorem). Neither has a heading. Each is stated inside a paragraph ("may be stated (9) …
   or in words, *…*"; "is known as Gauss' theorem …: *the flux …*"). So both are kept as
   prose, with the italic words as `em`, and not made into `theorem` blocks. A comment
   records this. If the reviewers' rule on headless theorems is meant to cover these, they
   can be wrapped.
2. **Bold terms** "Divergence Theorem", "Gauss' Theorem", "Green's Theorem" (PDF 52) and
   "Gauss' integral", "Gauss' theorem" (PDF 57) are bold in the print. They are marked `term`.
3. **Equation (9)** (PDF 53) is two lines with one number centred between them. It is set as
   an `md` with two `mrow`s, and the number and `xml:id` are on the first line.
4. **Exercise 1 of § 3** (PDF 48): the three motions a), b), c) are each on a line of their
   own. They are set as one `md` with three `mrow`s, each beginning `\text{a)}` and so on.
   The Exercise of § 6 (PDF 56) has its items a)–f) as run-in lines of text, so it is an
   `ol marker="a)"`. Its items have ids, so that "(a), (b), (d)" in the Exercise of § 7
   link to them.
5. **Italic on PDF 46–47**: in "In other words, they are the integrals of the differential
   equations [display] *on the assumption that t is constant.*", only the words after the
   display are italic in the print, and only those are `em`.
6. **Sign** PDF 56 (p. 42): "the normal component of the field is the constant m/r²". The
   flux is said to be −4πm, but the print has no minus sign here. It is not a misprint I
   can confirm, so it is kept without comment.
7. **Footnote titles** (PDF 52): the papers of Lagrange and Gauss (italic in the print) are
   `articletitle`. The journals (roman in the print), *Oeuvres*, *Werke* and Green's
   *Essay* are `pubtitle`. Osgood's and Courant's books (PDF 49) are `pubtitle`.
8. **Personal names** in caps and small caps (Faraday, Lagrange, Gauss, George Green,
   Osgood, Courant) are written in ordinary case, as Chapter I does.
9. **Page references** inside the chapter are `xref`s with the printed words as custom text:
   "§ 9 (p. 45)" → ch2-continuity; "§ 6 (p.40)" (PDF 57) → the paragraph
   ch2-newtonian-solenoidal; "§ 4 (p. 36)" → the paragraph ch2-incompressible; "§ 6 (p. 42)" →
   ch2-ex-6; "§ 5 (p. 37)" and "§ 6 (p. 40)" → the sections; "Exercise 1, page 31" →
   ch2-ex-2-1; "Exercise 3, page 31" → ch2-ex-2-3; "Exercise 5, page 37" → ch2-ex-4-5.
   "Exercise 2, page 9" (PDF 43) → ch1-ex-5-2 in Chapter I's file.
   Following Chapter I, a § reference is a plain `xref`, so PreTeXt prints "Section 2.x".
10. **References outside the chapter**: "Chapter IV" (PDF 53, and footnote PDF 54) →
    `xref` to ch4. "Chapter X, § 9" (footnote PDF 56) → `xref` to ch10 for the chapter,
    followed by `<!-- XREF: ch10, § 9 -->`.

## Conventions to add

- **Raised decimal point** (PDF 45: −·9, ·1, ·9): written as an ordinary period in math
  (`-.9`), as Chapter I does in prose, with a comment.
- **Vector letter** (bold V in "div **V**", "the vector field **V**(X, Y, Z)"; PDF 50, 53,
  54, 62): written `\mathbf{V}`. The print's bold looks slightly slanted, and the survey
  calls it bold upright.
- **div** written `\operatorname{div}`.
- **Bold words in the text** (names of theorems as they are introduced) are written `term`.
- **The Jacobian and similar determinants**, with commas between entries as printed:
  `\begin{vmatrix} … \end{vmatrix}` with `\dfrac` entries.
- **Σ in a sum** (PDF 52, a slanted capital sigma): written `\sum`.

## Renumbered divisions

None. Sections 1–9 keep their order; PreTeXt numbers them 2.1–2.9.

## Not done

HTML and PDF builds were not run (the worker and the reviewer do that). So the `vmatrix`
and `\left. … \right]` displays (PDF 49–50) have not been seen rendered.
