# Notes: Chapter X, Sequences of Harmonic Functions (ch10)

PDF pages 262–291, printed pages 248–277. The entry runs from the heading "Chapter X." on PDF 262
(below the end of Chapter IX's Exercises on the Logarithmic Potential) to the end of the proof of
Theorem XIV on PDF 291, and stops above the heading of Chapter XI on the same page.

## What was done

- Pass 1: I read every page image beside the OCR text (`./scan pagetext 262 291`) and wrote
  `manifest.md`.
- Pass 2: I took the prose from the OCR and corrected it against the page images. I read every
  display and every dense inline formula from zooms (300 dpi, and 500–600 dpi where a sign or a
  letter was in doubt), with boxes found by `./scan lines`. There are page comments for printed
  pages 248–277, `Original` comments on every section, theorem, numbered equation, exercise and
  footnote, and all ids have the prefix `ch10-`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page (PDF 263: 2, 264: 4, 265: 5, 266: 5, 267: 3, 268: 5, 269: 6, 270: 4,
  271: 3, 272: 6, 273: 3, 275: 3, 276: 2, 277: 4, 278: 4, 279: 2, 280: 6, 281: 4, 282: 4, 283: 3,
  284: 1, 285: 5, 286: 3, 287: 3, 288: 3, 289: 3, 290: 3, 291: 3; none on 262, 274). The file
  agrees on every page.
- No figures, no new macros.

## Structure decisions for the reviewer

1. **Exercises followed by more text.** PreTeXt allows only one `exercises` division per
   section, and only at its end.
   - § 7 (PDF 281–282) and § 9 (PDF 290–291): the text after the exercises (§ 7: convergence in
     the mean, Theorem X and its proof; § 9: Theorem XIV and its proof) is the `conclusion` of the
     exercises division, following ch1's precedent (§ 9 there). The order is as printed, but this
     text renders inside the Exercises division.
   - § 8 has three groups: "Exercise." 1 (PDF 284), "Exercises." 2–4 (PDF 285), and a final
     "Exercise." (PDF 287), with text and Theorems XII and XIII between them. The first two
     groups are **inline `exercise`s** in the section body (PreTeXt labels these "Checkpoint" and
     numbers them with the blocks, so the printed numbers 1–4 and the headings "Exercise." /
     "Exercises." are not shown). Only the last group is an `exercises` division. Please check
     whether this is acceptable, or whether the book should settle on another markup.
2. **Unheaded statements made blocks.** PDF 265: "we may state the theorem as follows: *let R be
   any closed region …*" is a `theorem` (`ch10-theorem-many-valued`), and it begins with a
   lowercase "let", as printed. PDF 276: "As a corollary, we may state the following: *If U is
   harmonic in a closed region R …*" is a `corollary` (`ch10-corollary-vanishing`). Page 274
   refers back to it as "the corollary to Theorem VI". The italic sentences inside paragraphs
   (PDF 266, 267, 269, 271, 272, 287, 289) are `em`.
3. **Theorem of Ascoli (PDF 279)** is unnumbered in print, with the bold heading "Theorem of
   Ascoli" and a footnote on the heading. It is a `theorem` titled "Theorem of Ascoli", so PreTeXt
   numbers it. The footnote hangs on the first word of the statement, since a title holds no
   footnote. Because PreTeXt counts corollaries and the unnumbered theorems in one run, the
   book's Theorem IX does not print as 10.9. The printed numerals are in the `Original` comments.
4. **Theorem VI (PDF 275)**: the italic stops after "the harmonic continuation of the other,", and
   "that is, the two together form … interior points of E." is roman. It stays inside the
   statement (it is the same sentence), so it now renders in italic.
5. **Theorem XIV (PDF 290)**: "finite number" is printed in roman inside the italic statement. It
   is marked `em`, which sets it upright in the theorem.
6. **Theorem X (PDF 282)**: "Let" is roman and the rest italic. This is typography only, and
   nothing is marked.
7. **Equation (6)** (PDF 266) is three lines in one left brace with one number. It is one `md`
   with `aligned` inside `\left\{ … \right.`. The reference "(6₂)" in § 2 Exercise 8 is an xref
   to it, with custom text `(<m>6_2</m>)`. **Equation (7)** has its number on the first of its
   two lines (as printed).
8. **Exercise 2 of § 8 (PDF 285)**: the conclusions "a)" and "b)" are run into the paragraph,
   each with its display, as printed.
9. Remarks / Convergence in the Mean / Isolated Singular Curves (italic run-in heads) are
   `paragraphs`. The theorem statements that follow them stand outside, because a `paragraphs`
   cannot hold a theorem.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 263: the bound reads (4/(3a)) · 2 max|U_n − U|. On p. 267 (PDF 281) the same bound from
  Theorem XII of Chapter VIII is printed 3/(4a) · 2B, and Theorem XII (PDF 241) says "three
  fourths". 4/(3a) is probably a misprint for 3/(4a). There is an `As printed` comment.
- PDF 275: "distroy" for "destroy".
- PDF 285: "needed in Chapter VIII, § 5 (p. 190)". p. 190 is in Chapter VII, and p. 259 (PDF 273)
  cites the same place as "Chapter VII, § 5 (p. 189)". The XREF comments point to ch7, § 5,
  marked "probably".
- PDF 286: "whose nearest point to P is as the same distance": probably "at the same distance".
- PDF 286: "U − U* is O on S" prints an italic capital O where the digit 0 is meant.
- PDF 290, footnote: "Treatise on Electricity and Magnestism".
- Possibly the author's and not the printer's, so no comment in the source: PDF 270, "in place of
  the function U(a, ϑ', φ')" (the order of the arguments is reversed against U(a, φ', ϑ')
  elsewhere). PDF 283, the right-hand integral has its limits as 2π then π, where the left has π
  then 2π (a comment is in the source). PDF 284, "for n > 1, S_n ≡ 0". PDF 290,
  "S_n = A sin(φ − φ₀)" with no factor n. PDF 265, eq. (4), "… − 3P₂(u)ϱ²/a⁴ ⋯" with no sign
  before the dots. PDF 279, "an infinite sequence culled from the sequence … which converge". PDF
  289, "for small φ". All are as printed.

## Scan defects and faint marks (kept at their sensible reading; each has a comment)

- PDF 262, Theorem I: the word "an" before "infinite" is blotted (an "a" and a smudge). Read
  "an".
- PDF 272: the right margin is cut off in the scan, and the last letter or two of several lines
  are missing ("bounded ir", "rememberin", "tha", "thi", "wher", "func", "continuoush",
  "establishec"). I completed the words. The full stop after "independent of φ" is lost there too,
  and the capital "Writing" that follows forces it, so it is supplied. Commas, if any, after
  "Thus, as stated" and "Moreover" at the cut-off line ends cannot be seen, and none is supplied.
- PDF 270, § 3 Exercise 3: no full stop is visible after "temperature 0". It is supplied before
  "Determine". "0·5" (raised point) is written 0.5.
- PDF 273, § 4 Exercise: the four signs in "−1 ≦ x ≦ a, … a ≦ x ≦ 1" are broken (read ≦). The
  equals sign after c_r is broken. The "<" at the start of the second line of the bound for
  |P_n(a)| is broken, with only its lower stroke clear (read <, like the sign before it).
- PDF 278: the first subscript in c[U_{n+p}(O) − …] has a broken plus sign. In f_n(x) = 2nx/(1 +
  n²x²), the x of the denominator is broken.
- PDF 280: "continuous" is damaged ("cc atinuous").
- PDF 281, § 7 Exercise 1: "n = 1, 2, 3, . ." shows two dots clearly, written `\dots`.
- PDF 282, footnote: no point is visible after "pp".
- PDF 289: the absolute-value bars in |ϑ − π/2| ≦ cϱ and in |z| = … are faint.
- PDF 290, footnote 1: no full stop is visible after "are wrong".
- PDF 288: the H of one "H_n(x, y, z)" looks upright. It is written as the italic H_n like the
  others.

## Glyph readings

- Normal derivative ∂/∂ν: Greek ν (zoomed on PDF 264 at 600 dpi). It is the book's normal
  variable in Green's formulas.
- PDF 275: the regions are a small italic r with subscripts, r₁ and r₂ (zoomed at 600 dpi), the
  same letter as the distance r in V = 1/r. Their boundaries are s₁, s₂.
- PDF 272: α (Greek, fish-shaped) in 0 < α < 1, √(1 − α²), cos⁻¹α, and in αV on PDF 286.
  Italic a in P_n(a) on PDF 273.
- PDF 278: the subscript in [U_i(O)] is a dotless i, written i.
- PDF 284: "except at O" (not 0; the OCR's "0" was wrong).
- k ≠ n (PDF 266) and the other ≠ signs (PDF 287–289) are the old sign (= with a stroke),
  written `\neq`.

## Cross-references

- Inside the entry: theorems, corollaries, equations and exercises are `xref`s ("Theorem I"
  prints as "Theorem 10.1"; "(5)" prints as "(10.5)"). "Exercise 9, above" and "Exercises 2 and 3"
  keep their printed numbers as custom text.
- Whole chapters ("Chapter VIII", "Chapter IX", …) are `xref`s to the entry, with custom text.
- References into other chapters keep the printed words with `<!-- XREF: … -->` comments, page
  references with their PDF page (printed + 14). Targets: ch3 (§ 4, p. 58; Exercise 2, p. 56;
  Exercise 3, p. 62), ch4 (§ 5, Exercise 4, p. 94), ch5 (eq. (18), p. 135; eq. (11) and (12),
  p. 127; § 3, p. 129; Exercises 11 and 12, p. 133; Laplace's formula, p. 133; Exercise 15, p.
  134), ch7 (§ 5, p. 189 and p. 190), ch8 (Theorems X, XI, XII; § 2 Exercise 2, p. 216; § 4
  identity III, p. 219; identity II, p. 215; (9), p. 223; p. 224), ch9 (eq. (5), p. 237; eq. (9) and
  (7), p. 241; (8), § 4; p. 238), ch11 (§ 14, p. 317; § 20). I could not check the targets' own
  labels. "Exercise 2, page 56" is marked "probably" for its section. "Theorem XII, Chapter
  VIII (p. 227)" is cited twice (PDF 263, 281).

## Renumbered divisions

None. The sections keep their printed numbers 1–9 (PreTeXt 10.1–10.9).

## Conventions to add

- **ϱ / ρ**: this chapter prints ϱ throughout, written `\varrho` (as ch1 proposed).
- **Normal derivative**: ∂/∂ν with Greek ν.
- **"n-th"**: the raised "th" of "nᵗʰ" is written `n^{\text{th}}`.
- **"3rd ed."** (raised "rd") is written "3rd".
- **Journal and book titles in footnotes**, roman or italic, are `pubtitle` (ch1 did this
  too). This includes Kellogg's italic article title "Singular Manifolds among those of an
  Analytic Family".
- **Exercises in the middle of a section**: see structure decision 1. The book needs one rule
  for a section with more than one group of exercises.
- **Personal names in caps-and-small-caps** (Harnack, Osgood, Walsh, Ascoli, Fischer, Schwarz,
  Evans, Maxwell, Kellogg) are written in ordinary case (as ch1).
- **Raised decimal point**: 0·5 → 0.5 (as ch1).
