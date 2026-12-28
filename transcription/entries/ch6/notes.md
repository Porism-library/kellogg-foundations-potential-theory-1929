# Notes: Chapter VI, Properties of Newtonian Potentials at Points Occupied by Masses (ch6)

## What was done

- Read every page image of PDF 160–189 next to the OCR (`./scan pagetext`), placed zooms with
  `./scan lines`, and zoomed every display (300–800 dpi where a sign or subscript was in doubt),
  the footnotes, and each doubtful word.
- Transcribed from the heading "Chapter VI." (PDF 160, below Exercise 5 of Chapter V) to the
  paragraph "For further information …" above the heading "Chapter VII." (PDF 189), into
  `source/entries/ch6.ptx`: 7 sections, 6 lemmas, 11 theorems, 1 definition, 4 numbered
  equations, 10 exercises, 3 figures, 6 footnotes, 7 `paragraphs` (run-in heads), a chapter
  `conclusion`, and a page comment for each printed page 146–175.
- Cropped Figs. 20–22 (`assets/ch6-figure-20` … `-22`, PDF and SVG), not redrawn; checked each
  crop region by a zoom of the same box.
- `./scan validate`: clean, and every reference has its target. No macros added.

Display count by PDF page (printed page = PDF − 14); page and file agree: 160: 0, 161: 6,
162: 4, 163: 4, 164: 5 (Lemma IV's three formulas as one `md` of three rows, plus four), 165: 4,
166: 3, 167: 5, 168: 5, 169: 8, 170: 3, 171: 0, 172: 4, 173: 6, 174: 2, 175: 7, 176: 5, 177: 6,
178: 4, 179: 3, 180: 5, 181: 4, 182: 3, 183: 4 (the block D′, I₁…I₄, A₁…A₄ is one `md` of five
rows), 184: 3, 185: 5, 186: 1, 187: 5, 188: 4, 189: 1. The formula F(P) = 2xy/(x² + y²) in footnote 1, p. 165 (PDF 179) is inline
(`\dfrac`), as a footnote holds no display.

## Kept as printed (each has an `As printed` comment in the file)

1. PDF 164 (p. 150), Lemma IV (c): Σ from 1 to 4 of 1/(r^{4−i} r₀^i); the identity needs
   i = 0 to 4, so the lower limit should be 0. Zoomed at 800 dpi: the lower limit is a clear 1.
   (The exponent 4 − i is itself broken in the print; read as 4 − i.)
2. PDF 164 (p. 150): "occurence".
3. PDF 168 (p. 154): "using Lemma III (c) and (b)": the identities are Lemma IV (b), (c).
4. PDF 170 (p. 156), Theorem III: "Poissons' equation".
5. PDF 174 (p. 160): U = ∬_S σ/r³ dS = ∬_{S′} σ sec γ (1/r³) dS′; the potential should have 1/r.
   Zoomed at 500 dpi: the exponent 3 is clear in both integrands.
6. PDF 178 (p. 164): "for the limits of ∂U′/∂z", but the limits displayed are those of ∂U/∂z.
7. PDF 185 (p. 171): the volume integral over V − v printed with two integral signs (600 dpi
   zoom); the corresponding display below has three.

Not marked (author's English or punctuation as printed, each with a plain comment where useful):
"If neither σ or v have" (PDF 164); "the difference between the value of F(P) … differs from"
(PDF 180); "as P, approaches p" in Theorem V (PDF 176); "U … unless the density happens to
vanish" for a double layer (PDF 181); "Chapters I, and III" (PDF 160); "by theorem II" with a
small t (PDF 167); Exercise of § 6 speaks of "the term − 4πμ(P)" where formula (4) has
+ 4πμ(P) (PDF 186; may be the author's way of naming the term, left without comment).
Missing points kept with a comment: "points in Σ not in V" (PDF 163); end of Exercise 3
(PDF 170); "at P₀ Verify" (PDF 170). "0 < |z₂| < δ. |J(z₂) − J(z₁)|" (PDF 175) has a full
stop where a comma is expected; kept, with a comment.

## Faint or broken marks (read at their sensible reading, each with a comment)

- PDF 161: the minus sign of the subscript V − v under lim is barely visible.
- PDF 162: in the first and third subscripts of the Cauchy-test display only "V v" and "σ v"
  printed; read V − v′ and σ − v′, the pattern of the right hand member.
- PDF 164: the r of 1/r₀ in Lemma IV (b) lacks its left stroke.
- PDF 166, 167, 170: dots of i and ö missing in the small type ("Holder", "Beitrage",
  "sphéroides", "Gottingen"). Written Hölder everywhere, and "Beiträge" (Hölder's title);
  "sphéroides" and "Gottingen" kept as the page shows them, since the é's of that footnote
  printed and the missing marks may or may not be the print's.
- PDF 167, Exercise 2: the minus of the exponent (n − 1)/n is faint; x printed like v and ı.
- PDF 169: the 5 of the first r₀⁵ in the Laplacian display is blotted; read as 5 (as in J).
- PDF 173: "linear terms" damaged ("lineaı t-rms").
- PDF 177: the mean-value bars over σ sec γ and σ(q) sec γ are broken; each read as one bar.
- PDF 183: the second minus of D′ = I₁ − 3I₂ − 3I₃ − 3I₄ is faint; φ_η printed like φ_n.
- PDF 184: the bar over the first μ of the bound for |I₁| is faint; read μ̄.
- PDF 189, Exercise 1: subscripts of the curve integrals print as ι and c; read C.
- Short radicals: √1 + f_x² + f_y² (PDF 172), and √a² + r′² twice (PDF 188) are printed
  without a bar; each covers the whole sum (the same expressions are barred elsewhere on the
  page, or the meaning requires it), with a comment.
- Pencil mark round the "3" of the § 3 heading (PDF 164): a reader's, not transcribed.

## Judgments for the reviewer

1. **Definition of convergence** (PDF 161), italic, no heading, with two displays: a
   `definition` block (PreTeXt adds "Definition 6.x"), following the rule for unheaded blocks.
2. **Mid-section exercises.** § 3 prints "Exercises." with Exercises 1, 2 in the middle of the
   section (PDF 167) and Exercises 3, 4 near its end (PDF 170); § 5 prints an unnumbered
   "Exercise." in mid-section (PDF 176). PreTeXt's `exercises` division can only close a
   section, so these are inline `exercise` blocks (numbered by PreTeXt with the theorems); the
   printed heads and numbers are in comments. The exercises closing §§ 6 and 7 are `exercises`
   divisions, as in the other chapters.
3. **Closing paragraph** (PDF 189) after the § 7 exercises: a chapter `conclusion`, since nothing
   may follow an `exercises` division in a section. Its "bibliographical indications at the end
   of the present volume" is an `xref` to `bibliographical-notes`.
4. **Two-line numbered displays** (1) and (3): the number is on the first `mrow` (the page sets
   (1) between its two lines and (3) beside the first).
5. **Mean values and bars**: μ̄ `\bar{\mu}`, ϰ̄ `\bar{\varkappa}`, `\overline{\sigma\sec\gamma}`,
   `\overline{\varphi}_{\xi\xi}` (Taylor remainder, PDF 173), S̄ `\bar{S}` (PDF 185). Two μ's on
   PDF 185 (the middle member μ∬ dΩ and "as μ approaches μ(P)") are printed without the bar the
   argument suggests; kept without it (comment).
6. **ν and n**: § 5 writes the normal n (∂/∂n, ∂U/∂n₊), § 6 writes ν (∂/∂ν); both as printed.
   The ν glyph is pointed at the bottom as in Chapter III.
7. **ϱ** (PDF 175–176, 183–184) written `\varrho`, as Chapter X does.
8. **Lemma IV** is a lemma whose statement is three labelled formulas only; written as one `md`
   with `\text{(a)}`, `\text{(b)}`, `\text{(c)}` rows, as Chapter III did with lettered displays.
9. **Figures 21, 22**: their printed labels "Fig. 21.", "Fig. 22." sit inside the drawing
   between axis labels and could not be cut away; the descriptions say so. Fig. 20's label is
   left out of the crop.
10. **"cofactor"** (PDF 172) is divided "co-/factor" at a line end and does not occur elsewhere in
    the chapter; written as one word.
11. **References into other entries**:
    - `xref` with custom text: Chapter I, § 9 and p. 17 → `ch1-interior-points`; Chapter I, § 9
      (p. 19, Z = −(4/3)πϰz) → section `xref`, page as XREF comment; Exercise 4, § 7, Chapter III
      (p. 69) → `ch3-ex-7-4`; "(p. 63)" logarithmic convention → `ch3-log-zero`; Chapters I, III,
      IV → chapter ids.
    - XREF comments (targets not transcribed or without an id): Cauchy test (p. 18) and
      "Chapter I, page 18" (`ch1`, § 9, PDF 32, paragraph without id); Chapter IV, § 11 (p. 119);
      p. 105 (standard representation); Chapter IV, Theorems IV and VII (pages 101, 108);
      Chapter IV, Theorem VII (p. 108); p. 113 (continuously differentiable), all in `ch4`.
    - Own lemmas and theorems: `xref text="custom"` with the printed numeral; "§ 3", "§ 4" are
      plain `xref`s (PreTeXt prints "Section 6.3"), as the other chapters do; "(see the
      Exercise, below)" → `ch6-ex-5`. "Lemma III (c) and (b)" (PDF 168, misprint) is left as
      text without an `xref`.
12. **Titles in footnotes**: *Beiträge zur Potentialtheorie*, *Nouveau Bulletin de la Société
    philomathique de Paris*, *Geschichte der Potentialtheorie*, *Advanced Calculus*, *Lehrbuch
    der Funktionentheorie*, *Mathematische Abhandlungen H. A. Schwarz gewidmet* (the name in
    small capitals inside the italic title taken as part of it), *Potentiel Newtonien* are
    `pubtitle`; Poisson's *Remarques sur une équation …* is `articletitle`. Names in small
    capitals in ordinary case.

## Conventions to add

- **Old not-equal sign** (= crossed by a vertical stroke, PDF 165, 167, 168, 174, 176): `\neq`.
- **Mean values**: `\bar{}` over a single letter, `\overline{}` over a product.
- **Overlined segment names**: `\overline{PQ}`, `\overline{P_0Q}`, `\overline{pq}` (as Chapter III).
- **ϱ**: `\varrho`.
- **Degree sign**: `<degree/>` in prose, `^\circ` in mathematics (sec 30°, PDF 173).
- **Mid-section exercise groups**: inline `exercise` blocks with the printed head and number in
  comments (no precedent in the chapters done so far).

## Renumbered divisions

None. Sections 1–7 keep their order (PreTeXt 6.1–6.7).

## Not done

HTML and PDF builds were not run. Constructs not yet seen rendered: `vmatrix` with `\dfrac`
entries (PDF 180), `\substack` under `\lim` (PDF 187), `\biggl[`/`\biggr]` split across two
`mrow`s (PDF 183).
