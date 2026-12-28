# Notes: Chapter VII (ch7), Potentials as Solutions of Laplace's Equation; Electrostatics

Printed pages 175-211, PDF 189-225. File: `source/entries/ch7.ptx`.

## What was done

- Pass 1: OCR text of PDF 189-225 read whole, every page image looked at, manifest written
  (`manifest.md`): 9 sections, equations (1)-(44) numbered through the chapter, Figs. 23-25,
  exercises numbered within each section.
- Pass 2: every page transcribed from the OCR checked against the page image; every display
  read from zooms (300 dpi, and 400-600 dpi where a sign, a sub- or superscript or a letter
  was in doubt). Page comments for every printed page 175-211.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Figures cropped: `assets/ch7-figure-23`, `-24`, `-25` (pdf and svg), each checked by
  viewing the crop.
- No macros added to `main.ptx`.

## Structure and markup choices

- Sections 1-9 as `section`, ids `ch7-homogeneous-media`, `ch7-spherical-conductor`,
  `ch7-general-coordinates`, `ch7-ellipsoidal-coordinates`, `ch7-ellipsoid-conductor`,
  `ch7-solid-ellipsoid`, `ch7-analytic-continuation`, `ch7-further-examples`,
  `ch7-nonhomogeneous-media`.
- Italic run-in heads as `paragraphs` with the head as title: Conductors (190); Expressions for
  Gradient, Divergence, Curl and Laplacian in General Coördinates (195); Numerical Computation
  (209); Steady Flow of Heat in an Infinite Strip (212); Flow of Heat in a Circular Cylinder
  (215); Special Spherical Harmonics (218); Lamé Functions (219).
- Equations (1)-(44): `number="yes"`, ids `ch7-eq-1` ... `ch7-eq-44`; PreTeXt prints them
  (7.1)-(7.44). In a display of several lines with one number, the number is on the `mrow`
  the label stands beside: the middle line for (4) and (42), the first line otherwise
  ((5), (12), (13), (14), (19), (20), (22), (26), (27), (40)). (36) is one numbered line
  with a brace (`aligned`).
- Exercises: mid-section groups are inline `exercise` blocks (as in ch6), groups ending a
  section are an `exercises` division. Where a section has two groups, the printed numbering
  continues (§ 3: 1-2 then 3-5; § 6: 1-6 then 7-9; § 8: 1-3 then an unnumbered one); PreTeXt
  numbers the inline ones as blocks and the division's ones afresh, so the printed numbers
  are only in the `Original` comments. Exercise 5 of § 3 keeps its italic title "Ring
  Coordinates" as `title`.
- The italic recapitulation at the end of § 1 (PDF 190) has no heading and states physical
  facts: kept as an italic paragraph, not a theorem. The four physical assumptions (I)-(IV)
  of § 9 are paragraphs beginning with the label, with ids `ch7-assumption-1` ... `-4`, the
  later references "(I)", "(II)", "(III)" being `xref`s to them.
- The conditions a)-d) of §§ 2 and 5 are `ol marker="a)"`.
- Figures 23-25 with empty captions (the original prints only "Fig. N."), the label left out
  of the crop. Fig. 23 (PDF 193): a thin sliver of the top of the printed "Fig 23." remains
  at the bottom edge, since the label of the q₁-curve reaches down beside it.

## References to other entries (comments `XREF` or `xref`)

- `xref` to targets already in the book: ch2-eq-11 (Gauss' theorem, p. 43); ch2-ex-5-3,
  ch2-ex-5-5, ch2-ex-5-6 and ch2-divergence-theorem (Exercises 3, 5, 6, § 5, Chapter II,
  p. 39); ch3-ex-3-11 (Exercise 11, § 3, Chapter III, p. 57); ch3-ex-3-1 (Exercise 1,
  page 56); ch1-ellipsoidal-homoeoid (Newton's theorem, Chapter I, p. 22); ch5-figure-19
  (fig. 19, p. 124); ch3-magnetic-particles (the doublet potential, p. 66; the page lies in
  that section); ch2-exercises-2 (the exercises of page 31); ch12-fourier-convergence
  (Chapter XII, § 9).
- `XREF` comments: ch3 p. 53 (PDF 190, sign conventions; the paragraph has no id);
  ch8 p. 218, Ex. 1 (PDF 191, "probably § 3"); Theorems VI and XIII of ch10 (PDF 203-204);
  ch8 p. 222 (PDF 211, section not settled).
- Within the entry: § 3, § 9, Exercise 2 § 3 (p. 180), "the exercise, to follow" (§ 7), the
  footnote of p. 200 cited twice as "l. c. footnote p. 200" (id `ch7-fn-fourier-integral`).

## Kept as printed: what looks wrong in the original (each with an `As printed` comment)

- PDF 189, 190: "Couloumb", "Couloumb's" for Coulomb.
- PDF 192, (1): z = ϱ cos ϑ (read at 600 dpi). With x = ϱ sin φ cos ϑ, y = ϱ sin φ sin ϑ
  this should be cos φ; but the later use (Exercise 1, PDF 194; ds² on PDF 197) makes ϑ the
  polar angle, so perhaps x and y are the ones misprinted. Reviewer to decide.
- PDF 197: "faces in the q₂-surfaces and the q₃-surfaces" after the q₃-faces have been
  treated; expected q₁- and q₂-surfaces.
- PDF 200: q₃² = c₂ + ν (600 dpi) for c² + ν.
- PDF 204: "identy" for "identity".
- PDF 205, § 5 Exercise 2: nothing printed before "=" in the density formula (σ expected),
  read at 450 dpi.
- PDF 206: "on the ellipsoid u = u, p = ū p₀" — no bar visible over the second u (500 dpi);
  ū meant. Also "the ellipsoid u = u" on PDF 206-207 (twice more), and ΔV = (1/u) p̄ ΔS Δu.
  Kept without bars.
- PDF 208: in the second line of the computation of U_i, dv/√φ(t) (600 dpi) for dv/√φ(v).
- PDF 210, § 6 Exercise 7: D(λ) = −2F(k, ϑ)/(a² − c²)^{1/2}: the page shows "=" followed by
  a separate minus sign (500 dpi). D(λ) is a positive integral; probably a misprint, but it
  could be a broken double rule. Reviewer to check the scan.
- PDF 210, footnote: "B. O. Pierce" for Peirce.
- PDF 212, § 7 Exercise: λ = (r₁ + r₂)²/2 − a²; the denominator 2 is clear (4 would make
  the dimensions agree). Not marked As printed; listed for the reviewer.
- PDF 212, 216: "Bernouilli" (three times) for Bernoulli.
- PDF 213: "The first does not vanish for x = 0" — the first has just been rejected; the
  second, e^{-cy} cos cx, is meant.
- PDF 215, (36) second equation and (38): the first term keeps 1/ϱ without the factor ϱ²
  that the multiplication by ϱ² requires. Possibly the author's; kept.
- PDF 218: ∫[P_n^n(u)]² du (600 dpi: the superscript is the narrow n, not m) for P_n^m.
- PDF 219: √φ(−μ) twice (600 dpi), where (22), (25) have √(−φ(μ)).
- PDF 221: "allowing a to approach O": an italic capital O, not the figure 0.
- PDF 222, (44): U = 1/(εr), with r where the potentials are written in ϱ (400 dpi).

## Faint or broken marks kept at their sensible reading (comment at the place)

- PDF 192 Ex. 1, 198 Ex. 5 (twice), 210 Ex. 8: no full stop visible at a sentence end.
- PDF 192 Ex. 2: "(p 57)" — the full stop after p has not printed.
- PDF 194 Ex. 1: the four signs of 0 ≦ ϑ ≦ π, 0 ≦ φ ≦ 2π are broken (a < with a short bar
  below); all read ≦ by their common shape. The last may be meant as <; a reviewer may wish
  to look (PDF 194, small type).
- PDF 198 Ex. 5: faint + and = in x² + z² − 2x coth λ + 1 = 0.
- PDF 200, (19): the second "=" broken into two short dashes.
- PDF 200, (21): the 1 of the label broken.
- PDF 202, 211: "Encyklopadie"/"Holder" with the umlaut dots lost in small type: ä, ö.
- PDF 209 Ex. 6, 210 Ex. 7: faint minus signs inside the spheroid formulas and in
  A(λ), B(λ); the minus inside (a² − c²) of D(λ) has not printed and is supplied.
- PDF 210 Ex. 7: the first sign of 0 ≦ ϑ ≦ π/2 shows only as a dot; read ≦.
- PDF 216, Bessel footnote: the word "der" before "Bewegung" is blotted.

## Judgments for the reviewer

- PDF 198, (15): c² < b² < a². Each sign has a small stroke at its upper right, unlike the
  clear ≦ of (18); read as strict <. If the reviewers read ≦, change both.
- PDF 215: in the cylindrical-coördinate displays the φ of ∂φ², dφ² is a small upright form
  like q; read as φ (Exercise 3 of § 3, Φ = cos nφ).
- PDF 217: the footnote mark is printed "number¹)." — kept the ")" after the footnote.
- PDF 191, 207: the radial coördinate written ϱ (`\varrho`) as in other entries; interior and
  exterior potentials U_i, U_e (the i printed dotless).
- PDF 208, first line of U_i: the evaluation bar with limits 0 and u₀ written with
  `\Bigg|_0^{u_0}`.
- Fig. 23's crop keeps a sliver of its printed label (see above).

## Renumbered divisions

None.

## Conventions to add

- Interior/exterior subscripts of potentials (printed U_ı with a dotless i, U_e): written
  `U_i`, `U_e`.
- A display printed with one equation number for several lines: the number goes on the
  `mrow` beside which the label is printed.
