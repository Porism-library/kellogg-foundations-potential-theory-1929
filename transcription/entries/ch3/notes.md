# Notes: Chapter III, The Potential (ch3)

## What was done

- Read every page image of PDF 62–98 next to the OCR (`./scan pagetext`), used `./scan lines`
  to place zooms, and zoomed every dense display, the footnotes, and each doubtful word or sign.
- Transcribed from the heading "Chapter III. The Potential." (PDF 62, below the equation of
  continuity that ends Chapter II) to the end of Exercise 8 of § 12, above the heading
  "Chapter IV." (PDF 98), into `source/entries/ch3.ptx`: 12 sections, 21 numbered equations
  ((1)–(21), `ch3-eq-N`), 12 exercise groups (78 exercises), 6 figures, 2 theorem blocks,
  13 footnotes, one `paragraphs` ("Multiply connected regions"), and a page comment for each
  printed page from 48 to 84.
- Cropped Figs. 8–13 to `assets/ch3-figure-8` … `ch3-figure-13` (PDF and SVG), not redrawn.
  The printed labels "Fig. N." are left out, except in Fig. 10 (PDF 81), where the label sits
  under the drawing beside the point P and could not be cut away without losing P; the
  figure's `description` says so.
- `./scan validate`: clean, and every reference has its target.
- No macros added to `main.ptx`.

Display count by printed page (PDF): 48 (62): 3, 49: 2, 50: 5, 51: 5, 52: 2, 53: 1, 54: 2,
55: 1 (equations (2)–(4), three lines set as one `md` with three numbered `mrow`s), 56: 3,
57: 3, 58: 3, 59: 5, 60: 8, 61: 5, 62: 2, 63: 1, 64: 3, 65: 1, 66: 2, 67: 2, 68: 7, 69: 1,
70: 1, 71: 3, 72: 4, 73: 4, 74: 0, 75: 0, 76: 1, 77: 6, 78: 4, 79: 4, 80: 2, 81: 2,
82: 2 (+3 in the footnote, see judgment 6), 83: 1, 84: 3. The file has the same.

## Kept as printed (each has an `As printed` comment in the file)

- PDF 62 (p. 48): "a specific field X, Y, Z)": the opening parenthesis is missing.
- PDF 64 (p. 50): "if Δs_k and and l′, m′, n′": "and" repeated across the line end.
- PDF 71 (p. 57), Note to Exercise 5 of § 3: last term x tan⁻¹ (bx)/(x√(x²+b²+ζ²)); the
  numerator should probably be bζ (the derivative of the right side does not give the left
  otherwise). Zoomed at 600 dpi: the glyph is the same x as in the denominator.
- PDF 72 (p. 58), Exercise 14 of § 3: "Farenheit" (the same exercise has "Fahrenheit").
- PDF 73 (p. 59), footnote: "A und B" ("and").
- PDF 78 (p. 64), Exercise 8 of § 5, and PDF 83 (p. 69), Exercise 4 of § 7: "continous".
- PDF 79 (p. 65): "Couloumb" (Coulomb); "eachother".
- PDF 80 (p. 66): "a set magnetic particles" ("of" missing).
- PDF 82 (p. 68): "∂/∂ν (1/r) = −∂/∂ν (1/r) = 1/r²": the middle member should probably be
  −∂/∂r (1/r). Zoomed at 400 dpi: both denominators show the same ν.
- PDF 84 (p. 70): "but is has not yet appeared" ("it").
- PDF 86 (p. 72): "multiplied by tha area".
- PDF 87 (p. 73): "curvelinear".
- PDF 89 (p. 75): "is multiple value with two moduli" ("multiple valued" probably).
- PDF 90 (p. 76), Exercise 8 of § 9: "similiar".

Not marked (they read as the author's English): "the differences … is one and the same
constant" (PDF 89); "neither maximum or minimum" (PDF 97); "infinite distribution" for
"infinite dispersion" (PDF 93); "We saw, in the last section" at the start of § 3 (PDF 69;
the potentials were given in § 1, p. 52); "in the (x, y)-plane" for P₁ (PDF 73).

## Faint or broken marks (read at their sensible reading, each with a comment)

- A broken italic x that prints like λ: PDF 62 (dx/dt in the kinetic-energy display), 70
  (Exercise 1 of § 3), 71 (Note), 74 (a² − x²), 78 (Exercise 8 of § 5). Read as x.
- PDF 65: the lower limit of ∫ X dx is faint (prints like ι); read as x.
- PDF 66, 81, 92: i-dots and other dots fail to print in the small type. "Lehrsätze" and
  "Abstoßungskräfte" (PDF 66) written with ä, as "Lehrsätze" is printed on PDF 97.
  "Mobius" (PDF 81, twice) is kept without dots, as the page shows it; the umlaut may be lost
  with the i-dots. "coordinate" (PDF 92, Exercise 1 of § 10) written "coördinate", the
  chapter's spelling (the same sentence has "coördinate").
- PDF 69, footnote: a pencil stroke covers "sort" and the place between "Oxford" and "1892";
  written "Oxford, 1892".
- PDF 70: "dis . is" read "disk is". PDF 80: "ou: selves" read "ourselves". PDF 90: broken
  "of". PDF 85: a stray comma after "of" in "x-component of, the curl" dropped (comment).
- Points not visible where a sentence ends, supplied with a comment: PDF 72 ("holds. Use",
  "employed. Thus"), PDF 86 ("element. For": the mark looks like a comma beside a pencil
  stroke), PDF 95 ("foot pounds. Lead", "centigrade¹.", "width x₁. Show").
- PDF 95: "0 000177" and "1 4": the raised decimal points have not printed; written 0.000177
  and 1.4.
- PDF 76: a speck over the o of "Problems" in the § 5 heading (the running head reads
  "Problems").
- PDF 78, Exercise 8 answer: the minus in (y₂ − y₁) is faint.
- Exercises printed without a point after the numeral (recorded in the Original comment only):
  8 of § 1, 2 of § 3, 5 and 9 of § 5, 8 of § 9, 8 of § 12.
- Pencil marks (ticks at the headings of §§ 2, 3; strokes on PDF 67, 69, 86, 87, 88, 98) are a
  reader's, not transcribed.

## Judgments for the reviewer

1. **Theorems on PDF 97.** "a) Gauss' theorem of the Arithmetic Mean; *…*" and "b) A Second
   Average Value Theorem; *…*" are bold names with italic statements, inside a sentence that
   ends "the two following generalizations:". They are `theorem` blocks titled with the bold
   names (`ch3-theorem-arithmetic-mean`, `ch3-theorem-second-average`); the labels a), b) are
   in the Original comments, and the statements keep their printed ends (", and" / ".").
   PreTeXt will number them (Theorem 3.x), which the page does not.
2. **Stokes' theorem in words** (PDF 87) is italic inside a sentence, after the displays, with
   no heading; kept as prose with `em`, as Chapter II did for Gauss' theorem. The bold
   "Stokes' theorem" is a `term`. Other italic statements in the running text (PDF 63, 65,
   69, 75, 85, 86) are likewise `em`.
3. **ν for the normal** (PDF 81–82: "the positive normal ν", ∂/∂ν): zoomed at 423 dpi, the
   glyph has the pointed bottom of Greek ν, unlike the round italic v of mv² (PDF 62).
   Written `\nu`.
4. **The angle sign** in ψ = ∢XP₁Q (PDF 74) and ϑ₁ = ∢XQ₁P (PDF 77): written
   `\sphericalangle` (∢), the nearest standard glyph.
5. **Equation (14)** (PDF 87) is three lines with the number beside the middle one; set as
   one `md` with the number on the middle `mrow`. Equations (2)–(4) (PDF 69) are one `md`
   with three numbered `mrow`s.
6. **Displays in a footnote** (PDF 96, footnote 1, three formulas for the arithmetic mean):
   a PreTeXt `fn` holds no `md`, so they are inline `m` with `\dfrac`; recorded in a comment.
   The footnotes of PDF 81 (three paragraphs) are joined into one `fn`, as Chapter I does.
7. **The conventions summary on PDF 67** is set off by space; written as two paragraphs, the
   second with an `ol marker="a)"`. The interpretations a), b) on PDF 96–97 are an `ol` too.
   Exercise parts a), b), … run in the text stay in the text; the two displays of
   Exercise 6 of § 12 (PDF 98) begin `\text{a)}`, `\text{b)}`, as Chapter II did.
8. **Run-in head "Multiply connected regions."** (PDF 88, italic) begins a `paragraphs`
   (`ch3-multiply-connected`) running to the exercises of § 9; Fig. 13 is inside it.
9. **Bold and light V**: "div curl **V**", "curl **V**" (PDF 90) are bold, `\mathbf{V}`;
   in "∬ curl_n V dS = ∫ V_s ds" (PDF 87) the V is a light italic, written `V`. The current
   vector **i** (PDF 92) is bold: `\mathbf{i}`.
10. **Page references** are `xref`s with the printed words as custom text: "§ 9, page 74" →
    section ch3-stokes and paragraphs ch3-multiply-connected; "see page 63" → paragraph
    ch3-log-zero; "§ 2, page 55" → section and paragraph ch3-meridian-section; "§ 1 (p. 49)"
    → section and paragraph ch3-energy-equation; "(p. 56, Exercise 3)" → ch3-ex-3-3; "the
    exercise, below" (PDF 85) → ch3-ex-8. In other chapters: Exercises 4, 5 (p. 10) →
    ch1-ex-5-4, ch1-ex-5-5; § 6, page 11 → ch1-material-surfaces; Exercise 2, page 12 →
    ch1-ex-6-2; Exercise 4, (p. 12) → ch1-ex-6-4; Exercise 1, page 3 → ch1-ex-2-1;
    Exercises 3, 4, 5 (page 31) → ch2-ex-2-3…5 and ch2-exercises-2; "the exercises of § 2
    (p. 31)" (PDF 93; § 2 is Chapter II's, as p. 31 shows) → ch2-lines-of-force and
    ch2-exercises-2; Exercises 3, 4, 6 (page 37) → ch2-ex-4-3, ch2-ex-4-4, ch2-ex-4-6;
    equation (9) of Chapter II, page 39 → ch2-eq-9; Gauss' theorem / integral (p. 43) →
    ch2-gauss-integral. As in Chapters I and II, a § reference is a plain `xref`, so PreTeXt
    prints "Section 3.x" (or "Section 1.6", "Section 2.2" for the other chapters' sections,
    which the page prints as bare "§ 6", "§ 2").
11. **References not yet linkable** (XREF comments): footnote, page 123 (ch5); p. 152 (ch6);
    Green, l. c. footnote, page 38 (ch2, footnote without id); Chapter VII, § 1, page 176 and
    (p. 176) (ch7); Chapter X, § 3 (ch10); Chap. XII, § 5 (ch12, inside a display, so the
    comment follows the display); Chap. VIII, § 6 (ch8); footnote 2, page 40 (ch2). Whole
    chapters (IV, VII, VIII, X, II) are `xref`s to the chapter ids.
12. **Titles in footnotes**: journals, collected works and books (Lagrange's Mémoires,
    Oeuvres, Werke, Maxwell's Treatise, Peirce's Table, Smith's Prize Paper, Cambridge
    University Calendar, Natural Philosophy, Stars and Atoms, Collected Works, Ostwald's
    Klassiker) are `pubtitle`; Gauss's memoir titles (italic, PDF 66 and 97) are
    `articletitle`, as Chapter II did. Personal names in small capitals are in ordinary case.
13. **Exercise 4 of § 4**: the footnote mark of "modulus k¹" (PDF 76) is hung after the k.

## Conventions to add

- **Angle sign** ∢ (PDF 74, 77): `\sphericalangle`.
- **Greek ν for a normal** (PDF 81–82): `\nu`, told from v by its pointed bottom.
- **Bold vector letters other than V** (the current **i**, PDF 92): `\mathbf{}`, as for **V**.
- **A split fraction ½, ³⁄₅ in a numerator** (PDF 72, 95): `\frac{\frac{1}{2} m v^2}{g}`.
- **grad, curl** written `\operatorname{grad}`, `\operatorname{curl}` (with `\operatorname{div}`
  from Chapter II); `\operatorname{curl}_n`, `\operatorname{curl}_x` for components.
- **Raised decimal points** in prose numbers (0·5366, 32·2, 7·24): ordinary period, with a
  comment, as Chapter II.
- **Degree sign**: `<degree/>` (validation warns on the character °).
- **Overlined segment names** (PO, PB, PQ, P₁P₂): `\overline{PO}`.

## Renumbered divisions

None. Sections 1–12 keep their order; PreTeXt numbers them 3.1–3.12.

## Not done

HTML and PDF builds were not run (the worker and the reviewer do that). Constructs not yet
seen rendered: `\sphericalangle`, the sextuple integral of (20) written with six `\int`s and
negative spaces, and the `\left.\frac{…}{…}\right|_{P'}` of PDF 86.
