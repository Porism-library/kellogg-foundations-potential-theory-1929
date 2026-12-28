# Notes: Chapter IX, Electric Images; Green's Function (ch9)

## What was done

- Read the OCR of PDF 242-262 and every page image. Every display, and every relation sign,
  was read on a zoom (300 dpi, 600-1200 dpi where a glyph was doubtful). Prose is from the OCR,
  checked against the page images.
- Wrote `source/entries/ch9.ptx`: five sections, eight run-in heads as titled `paragraphs`, one
  remark, equations (1)-(12) numbered, Fig. 27 cropped (`assets/ch9-figure-27.pdf/.svg`), 37
  exercises, 16 footnotes, page comments for pp. 228-248.
- Display count checked page by page against the scan (p. 229: 2, 230: 3, 231: 2, 232: 5,
  233: 2, 235: 2, 236: 3, 237: 3, 239: 2, 240: 5, 241: 7, 242: 6, 243: 4, 246: 4, 247: 5,
  248: 2; none on 228, 234, 238, 244, 245).
- `./scan validate`: clean; every reference has its target.
- No macros were added to `main.ptx`.

## Structure decisions (for the reviewer)

- **Inline exercises.** Where a section goes on after a set of exercises (§ 1 Exercises 1-6,
  § 2 Exercises 1-4 and the unnumbered Exercise, § 4 Exercises 1-9), the exercises are inline
  `exercise`s and the printed head "Exercises." is not printed (PreTeXt allows an `exercises`
  division only at the end of a section). Same as ch8 and ch10.
- **§ 5 exercises** (PDF 261-262): the second set has its own head "Exercises on the
  Logarithmic Potential." PreTeXt's `exercisegroup` cannot have a title without an
  introduction, and `subexercises` cannot stand beside plain exercises. So the `exercises`
  division holds two `subexercises`: the first (1-8) untitled, the second titled, with 9-10
  and then an `exercisegroup` whose introduction is the small-type paragraph on regularity at
  infinity (list a), b)) that comes between Exercises 10 and 11 on the page.
- **Fig. 27** is placed after the first paragraph of "Induced Charge on a Sphere", which the
  page sets beside it (PDF 248).
- **Italic statements left as `em`.** The italic sentences on PDF 246 ("It follows that if
  U(x, y, z) is a harmonic function ... by the inversion"), PDF 248-249 ("a charge e at a point
  a distance c ... surface of the sphere"), PDF 252 ("in any neighborhood of any equipotential
  surface ..."), PDF 256 ("the Dirichlet problem is solved for the sphere") and PDF 259 (the
  Cauchy-Kowalevsky statement "there exists ... only one such function") all run on from the
  sentence before them inside one paragraph ("It follows that", "the desired result:",
  "hence", "Accordingly,", "Then"). I kept them as emphasis, not as `theorem` blocks. The
  reviewer may prefer a `theorem` for the PDF 246 statement or the Cauchy-Kowalevsky one.
- **Footnote on a heading**: footnote 3 on PDF 252 is on the run-in head "The Symmetry of
  Green's Function". It is attached to the first words of the paragraph, with a comment.
- **Article titles** (printed in italic: Lebesgue, Liapounoff, Potentialtheorie, Perkins,
  Bôcher) are `articletitle`. Journal and book titles are `pubtitle`. Green's "Essay" is a
  `pubtitle`.

## Readings a reviewer should check

- PDF 243, display for U: the first sign is ≧ (double bar), the second, for "x ≤ 0", has a
  **single bar** at 600 dpi. Kept as `\leq` (the book usually prints ≦), with a comment.
- PDF 243, density σ: I read the numerator as "e a" (the charge e times a) by context. The
  zoom did not separate e from c clearly at this size.
- PDF 245, Exercise 7: the factor before the sum is e/4π. The 600-dpi zoom shows the bar of
  an e.
- PDF 249, top: the charge in the italic statement is printed "−ec/a". The first letter of the
  numerator has the small eye of an italic e, the second is an open c (1200 dpi). Fig. 27
  labels the same charge −ce/a. It is written `-\frac{ec}{a}` as printed; ce and ec are equal.
- PDF 244, "(2a · c, 0, 0)": the minus sign is broken in the print (a faint dot). Kept as
  2a − c, with a comment.
- PDF 244, "bounded for sufficiently large n²": the page prints n², kept.
- PDF 246, footnote 1: "a l ft-hand system", where the e is broken. Written "left-hand", with a comment.
- PDF 248, Exercise 2 of § 2: the t of "at P₁'" is broken. Written "at".
- PDF 249, unnumbered Exercise: a speck after "shape" looks like a full stop. Not transcribed,
  with a comment.
- PDF 252, footnote 1: "1913, p. 17", where the "p." is broken in the print.
- PDF 256: the ϑ of "V(ρ, φ, ϑ)" in the display after (10) has a speck above it. Read as ϑ.
- Points not visible: after "4" and "6" (Exercises 4 and 6, § 1, PDF 244), after "point charge"
  (Ex. 5), after "planes" and "−e" (Ex. 7, PDF 245), after "11" (PDF 262), after "p" in
  "p 224" (PDF 262), after "5 Ser" (PDF 252). All recorded in comments. None changes the
  sense.
- No comma after "(0, b, c)" in Exercise 2, § 1 (PDF 243, checked at 600 dpi).
- "potentials" (PDF 248, Ex. 3 of § 2): the OCR read "potentiais". The worn l is short, but the word is
  "potentials".

## What looks wrong in the original (kept as printed)

- PDF 245, footnote: "Traité de Mécanique Rationelle", for "Rationnelle".
- PDF 252, footnote 2: "qui se ratachent", for "rattachent".
- PDF 255, footnote: "Journal de l'Ecole Polytechnique", where "Ecole" has no accent (as printed in
  1929 capitals; probably not an error).
- PDF 262, Exercise 11: "p 224" with no point.
- Exercise 3 of § 5 (PDF 261) writes G(Q, P) = 1/r + V(Q, P) and then "where V(P, Q) is
  harmonic". The order of the arguments differs. Possibly intended (symmetry is the point of
  the exercise). Kept, no comment in the text.
- None of these is marked with an "As printed" comment in the text except Rationelle and
  ratachent.

## References out of the entry

- `xref`s to ch5 (Theorem V for "p. 143"), ch7, ch8 (Theorems I, II, IV, VI, XI, I'; (III),
  (9), II; § 1; Exercise 1 of § 6 for "p 224"), ch10 (Theorem XIV, p. 276), and the
  Bibliographical Notes.
- XREF comments (no target id yet): ch12 Exercise 10, p. 363 (PDF 377); ch2 § 5 footnote,
  p. 38 (PDF 52); ch11 Exercise 10, p. 334 (PDF 348); ch8 § 3 footnote, p. 217 (PDF 231). That
  ch8 footnote has no `xml:id`.
- Other entries already point into this chapter with XREF comments. Their targets have these ids:
  § 2 ch9-inversion, § 3 ch9-greens-function, § 4 ch9-poisson-integral, (5) ch9-eq-5,
  (7) ch9-eq-7, (8) ch9-eq-8, (9) ch9-eq-9, Exercise 9 of § 4 ch9-ex-4-9, the
  logarithmic-potential exercises ch9-exercises-logarithmic, and p. 238 (Theorem XIV citation)
  ch9-symmetry.

## Renumbered divisions

None. Sections 1-5 print as 9.1-9.5.

## Conventions to add

- A non-strict inequality printed with a single bar (≤) is `\leq`, distinct from the usual ≦
  `\leqq` (one place, PDF 243).
- Italic article titles in citations are `articletitle`; journal and book titles `pubtitle`.
- A superior letter in an ordinal ("2^d Ser.", PDF 258) is written on the line ("2d"), with a
  comment.
