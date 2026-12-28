# Notes: Chapter XI, Fundamental Existence Theorems (ch11)

PDF pages 291–352, printed pages 277–338. The entry runs from the heading "Chapter XI." on PDF 291
(below the end of Chapter X's proof of Theorem XIV) to the end of the "Exercises on the
Logarithmic Potential" on PDF 352, and stops above the heading of Chapter XII on the same page.

## What was done

- Pass 1: I read the OCR of every page (`./scan pagetext`) for the structure, and wrote
  `manifest.md`.
- Pass 2: I looked at every page image, took the prose from the OCR and corrected it against the
  image, and read every display and dense inline formula from zooms (300 dpi, and 400–600 dpi
  where a sign, a subscript or a bar was in doubt). There are page comments for printed pages
  277–338, `Original` comments on every section, block, numbered equation, exercise and footnote,
  and every id begins `ch11-`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page (PDF 292: 3, 293: 4, 294: 2, 295: 3, 296: 7, 297: 4, 298: 2, 300: 5,
  301: 3, 302: 7, 303: 9, 304: 4, 305: 4, 306: 6, 307: 5, 308: 3, 309: 5, 310: 6, 311: 4, 312: 5,
  313: 3, 314: 5, 315: 6, 316: 6, 317: 6, 318: 3, 319: 4, 320: 5, 321: 4, 322: 5, 323: 5, 324: 5,
  325: 2, 326: 1, 327: 2, 328: 3, 329: 4, 330: 3, 333: 1, 334: 1, 335: 5, 336: 3, 338: 4, 339: 6,
  340: 1, 341: 3, 342: 3, 343: 1, 344: 2, 345: 2, 346: 4, 347: 7, 348: 5, 349: 2; none on 291 in
  this entry, 299, 331, 332, 337, 350–352). The file agrees on every page.
- One figure: Fig. 28 (PDF 316), cropped as `assets/ch11-figure-28` (box 32, 357, 102 × 107 pt),
  checked by reading the crop. It has no printed caption (empty `caption`, as in ch1).
- No new macros.

## Structure decisions for the reviewer

1. **Unheaded statements made blocks** (standing rule):
   - PDF 307: the italic statement "Given two sets of n functions each, … is a normalized
     biorthogonal set" is a `theorem` (`ch11-theorem-biorthogonal`). Exercise 6 calls it "the
     theorem".
   - PDF 321: the italic "Lemma I holds also if … any iterated kernel K_i(p, q) be substituted"
     (introduced as "the extension of Lemma I") is a `corollary` (`ch11-corollary-lemma-1`).
     It could also be a `lemma`. Please decide.
   - PDF 325–329: the italic results I.–VI. of § 12 are `theorem`s `ch11-result-1` … `-6`, with
     the Roman numeral in the `Original` comment only (book numbering). PDF 328: only the first
     sentence of IV. is italic. The two roman sentences after it are kept inside the block.
   - PDF 330–331: the numbered italic properties 1.–4. of § 13 are `proposition`s
     (`ch11-property-1` … `-4`). The text cites them as "property 2", "property 4, p. 317",
     with custom-text xrefs. Property 3 has a roman middle sentence and a roman "Conversely,".
     All of it is kept in the block. Property 5 is stated inside § 13 Exercise 2 and is left
     there, in `em`.
   - All these blocks share PreTeXt's single counter with Lemmas I–III and Theorems I–VI. So the
     printed Theorem I prints as 11.15, not as 11.1, and so on. The printed numbers are in the
     `Original` comments.
   - **Left as `em` inside paragraphs** (as ch10 did): Lebesgue's extension theorem (PDF 333),
     Weierstrass's approximation theorem (PDF 335), Wiener's criterion with its display (48)
     (PDF 344), the lemma in Wiener's proof (PDF 345–346), the lemma "Every closed bounded set of
     positive capacity contains a regular point" (PDF 351), and many italic one-sentence results
     in §§ 5, 7, 8, 10, 11, 14, 18. Each is run into a sentence ("namely the theorem of
     Weierstrass on approximation by polynomials: If F(P) is …"), so making it a block would
     break the sentence. Please check whether the book wants any of them as blocks.
2. **Theorem V (PDF 349)**: the sentences "It is understood that if T is infinite … M > 0. A
   similar result is at once inferred for the greatest lower bound." are roman, and follow the
   block as a paragraph. **Theorem VI**: its second paragraph ("Conversely, …") is italic, and is
   in the statement.
3. **Exercises in the middle of sections** (ch10's scheme):
   - § 5 (one group, then text): an `exercises` division whose `conclusion` holds the text after
     the exercises (equations (16), (17) and the result).
   - § 6 (Exercises 1–2; 3; 4; 5–6) and § 13 (1; 2): the earlier groups are inline `exercise`s.
     PreTeXt labels these "Checkpoint" and counts them with the blocks, so their printed numbers
     show only in the comments. The last group is the `exercises` division.
   - § 19: Exercises 1–8 (in the middle of the section, before the proof of Wiener's theorem)
     are inline. Exercises 9–12 are the division at the end, where PreTeXt numbers them 1–4.
     Please check. The book still needs one rule for this.
   - The "Exercises on the Logarithmic Potential" (PDF 352) are the `exercises` division of § 20,
     after the "Literature" paragraphs, as printed.
   - Answers (§ 3 Ex. 2) and "Suggestion." paragraphs are kept as text in the statement.
4. **Repeated labels (3), (4)** (PDF 302): the equations (3) and (4) are printed again in the new
   notation (∫ … dq), with the same labels. They are hand-tagged `\tag{11.3}`, `\tag{11.4}`, the
   numbers PreTeXt gives the first (3) and (4), so that a reader sees one label for one equation
   (ids `ch11-eq-3-again`, `ch11-eq-4-again`; text references point to the first ones). An
   alternative is `\tag{3}`. Please decide.
5. **Hand labels (I), (I'), (II), (II')** of the § 8 summary (PDF 312) are `\tag{I}` etc., with ids
   `ch11-eq-I`, `-I-prime`, `-II`, `-II-prime`. References to them in §§ 8 and 10 are xrefs with
   custom text.
6. Equations (1), (6), (13), (14), (20), (24), (25), (27) have two lines and one number. Each is one
   `md` with `aligned`. (2) is five lines (two of them rows of dots) in `aligned`. (28) is two lines
   in a left brace.
7. Run-in italic heads are `paragraphs`: "Relationships between the Solutions …", "The Case of a
   Simple Pole", "Poles of Higher Order" (§ 7), "Summary" (§ 8), "The Characteristics are Poles
   of the Resolvent of Order Never Greater than 1" (§ 11), "Literature" (§ 20).
8. § 15 list (PDF 337): "W₁, identical in R − R₁ with W₀, / identical in R₁ with …" is set on two
   lines on the page. Each item is one paragraph here, and the rows of dots are paragraphs of
   `\ldots`.
9. § 14 (PDF 331) and § 15 (PDF 336): the conditions (a), (b) are separate paragraphs. In § 14 the
   letters are italic, so they are `em`. In § 15 they are roman.

## Looks wrong in the original (kept as printed; each confirmed on a zoom; each has an `As printed` comment)

- PDF 297: "artifical" for "artificial".
- PDF 301: "In the equation (1)", read at 600 dpi. Equation (3) is meant. Written as plain text,
  not as an xref.
- PDF 301: "distroyed" for "destroyed" (the same slip as ch10's "distroy").
- PDF 303: § 3 Exercise 2, answer b): φ(s) = f(s) + 3/(3 − λ) s ∫ f(t) t dt. The solution has
  3λ/(3 − λ). Read at 600 dpi: the numerator is 3 alone.
- PDF 314: "∫_{S−σ} φ(q)[K(p, q) − K(p, q)] dq", read at 450 dpi. K(p₀, q) is meant, as in the
  next display.
- PDF 315: "since η < c < ½√2", where PDF 314 restricts c to less than 1/(2√2).
- PDF 317: "α < a/z": the denominator is an italic z (600 dpi). a/2 is probably meant.
- PDF 322: "multipled" for "multiplied".
- PDF 329: "(h(p)/2) ∫ ψ(p) (1/r) dq", read at 500 dpi. ψ(q) is meant.
- PDF 337: Theorem I, "harmonic in the interior or R" for "of R".
- PDF 338: G''(P) = [−M²/6], read at 400 dpi. −Mϱ²/6 is needed for G = G' − G''.
- PDF 339: "this shows that the sequence W₀', W₁', W₂', … converges uniformly in R'". The primes
  are clear on the page. The unprimed sequence is the one shown to converge.
- PDF 340: "Theorems I und II" ("und" for "and").
- PDF 345: § 19 Exercise 3, "the set of spheres of Exercise 1". The spheres are those of
  Exercise 2 (probably; the comment says so).
- **Possible mathematical slip, for a mathematician** (PDF 343): the barrier is printed
  V(P, q) = 1/r − 1/a (500 dpi). For P outside σ′ (r > a) this is negative. 1/a − 1/r would be
  positive and would vanish at q. The fix is plausible but not certain, so it is only commented.
- PDF 347: the function defined in the display "V_{m,m'} = λ(1 − λ^{k−1}) V_{m,m'} / (1 + Σ …)"
  has no prime on its left side (600 dpi), but the next sentence calls it V'_{m,m'}. Kept as
  printed, with a comment.
- Spellings in titles, as printed, each with a comment: "Encyklopadie" with no umlaut visible
  (PDF 294; "Encyklopädie" on PDF 351), "Koniglich" (PDF 295), "Théorie du Potential Newtonien"
  (PDF 297), "Atti del 4 Congresso Internazionale dei Mathematici" (PDF 299, no comment),
  "Vetenscaps Akademiens Förhandingar" (PDF 351; PDF 299 has "Vetenskaps-Akademiens
  Förhandlingar"), "Frechet" with no accent visible on the small capital (PDF 351).

## Scan defects and faint marks (kept at their sensible reading; each has a comment)

- PDF 292, footnote 1: no full stop after "1884".
- PDF 299: "case ot the impossibility" (a broken f), read "of". The same on PDF 345, Ex. 6.
- PDF 304: a speck after display (10). No punctuation is read.
- PDF 308: the left margin is cut off from "uniformly" down ("onvergent", "inuous", "ire",
  "ion-trivial", "lepend", "nany"). The words are completed.
- PDF 310: "expressed" is damaged ("e :pressed").
- PDF 314: "r̄ > η^{1/3} − η": the > is heavy and blotted (600 dpi), with no bar under it.
  M/r² on the first line of the |K(p, q) − K(p₀, q)| display shows no bar over r (its fraction
  rule is faint too). The second line prints r̄. Written M/r².
- PDF 317: in "log(a sec γ/2η)" in the running text no bar can be seen over γ. The display after
  it has γ̄.
- PDF 323: the plus of "(1 + λ)/2" is broken.
- PDF 325: the prime of J₁' is broken.
- PDF 332: "and so on" is damaged.
- PDF 335: in f(ξ̄, η), ξ has a bar and η, whose glyph is broken, shows none (600 dpi). Written as
  printed.
- PDF 338: the G of "from G(P)" is damaged.
- PDF 342: the < and > of "U < F(q) + ε", "U > F(q) − ε" are broken. Read as plain signs.
- PDF 344, 345, 352: missing full stops after "p" (205), "127", "spheres", "potential", "k",
  "applicable", "segment". PDF 351, footnote: "Vol 187 (1928), p 526" with no points.
- PDF 348, Ex. 10: in y = e^{−1/x}, 0 < x, the x of the exponent and the sign are broken. Read as
  "<" (it might be ≦; the sense does not change).
- PDF 350, footnote 1: "2√π c(E) ≥ √A" is printed with a single-barred ≥ in the small type.
  Written `\geq`, not `\geqq`.

## Glyph readings

- The normal derivative is ∂/∂ν (Greek ν) in §§ 1, 2, 11, as in ch10. On PDF 301 the simple
  distribution's derivatives are ∂/∂n, as printed.
- The boundary point p is the italic p, which this font prints with a serif (it looks like þ).
- ϱ is `\varrho` throughout (PDF 316–318, 335, 338). The capital Φ, Ψ of § 6 and Lemma I are
  `\Phi`, `\Psi`.
- "≢ 0" (PDF 310, (21)) is printed as ≡ with a vertical stroke: `\not\equiv`. "≠" is the old
  form (= with a stroke) everywhere: `\neq`. "≡" (PDF 324, 326, 341) has three bars. The "=" in
  c₁V₁ + … + c_kV_k = 0 (PDF 326) has two.
- Subscripts printed with a dotless ı (W_ı, U_ı, A_ı, K_ı, c_ı, e_ı) are written i.
- Ordinals "4th, 7th, 10th", "3d, 6th, 9th" (PDF 321) are plain text. "nth" is `n^{\text{th}}`.
  "3rd ed.", "2nd ser." are written "3rd", "2nd".

## Cross-references

- Inside the entry: equations, lemmas, theorems, properties, exercises, sections and Fig. 28 are
  xrefs. Printed page references to this chapter ("p. 322", "page 279", "p. 298", "page 286",
  "p. 300", "page 317", "p. 316", "page 328", "page 331", "page 335", "p. 334", "p. 289",
  "page 293") are custom-text xrefs to the element meant. Three paragraphs and one footnote got
  ids for this: `ch11-dirichlet-integral` (p. 279), `ch11-summary-biorthogonal` (the end of
  p. 298), `ch11-cubes` (p. 317), `ch11-fn-vasilesco` (footnote, p. 331).
- Into ch10, which is transcribed: Theorem I (and "page 248"), Theorem VIII, p. 263, Theorem XIII
  ("page 271"), Theorem XIV, p. 276, and Exercises 3 and 4, page 262 (`ch10-ex-5-3`, `-5-4`) are
  xrefs.
- Into other entries: printed words with `<!-- XREF: … -->`: ch3 (§ 11, p. 81; footnote, p. 83),
  ch4 (definition, p. 93), ch6 ((2), p. 169; Lemma II, p. 147; Lemma III, pp. 148, 149; Theorem
  VII, p. 165; Theorem X, p. 170), ch7 ((27), p. 189), ch8 (Theorem VI, p. 216; Theorem X, p. 223;
  p. 224; § 1, Theorem V, p. 214; Exercise 1, p. 222), ch9 (§ 3, p. 237; Exercise 9, p. 244).
  Whole chapters ("Chapter VI", …) are xrefs to the entry. "page 377" / "p. 377" are xrefs to
  `bibliographical-notes`.

## Renumbered divisions

None. The sections keep their printed numbers 1–20 (PreTeXt 11.1–11.20).

## Conventions to add

- **Repeated equation labels** (decision 4): this entry hand-tags a restated equation with the
  label PreTeXt gives the original (`\tag{11.3}`).
- **Unheaded numbered results** (§ 12's I.–VI., § 13's properties 1.–4.): theorem-like blocks
  with the label in the comment only.
- **Single-barred ≥ in small type**: written `\geq` where the page shows one bar.
- As ch10 proposed: ϱ as `\varrho`, ∂/∂ν with Greek ν, journal and book titles (and italic
  article titles) as `pubtitle`, names in caps and small caps in ordinary case, n-th as
  `n^{\text{th}}`.
- One rule for exercises in the middle of a section (decision 3).
