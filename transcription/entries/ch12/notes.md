# Notes: Chapter XII, The Logarithmic Potential (ch12)

Printed pp. 338–376 = PDF 352–390. The whole entry is transcribed, from the heading
"Chapter XII. The Logarithmic Potential." low on p. 338 to the foot of p. 376.
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the OCR of PDF 352–390 and each page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page image; every display and
  every dense inline formula read from zooms (`zoom/`), 400–600 dpi where needed. Page comments
  `<!-- page N (PDF M) -->` at every page start, a word broken over a page joined before the comment.
- Figures 29 and 30 cropped (`assets/ch12-figure-29.*`, `assets/ch12-figure-30.*`) and described;
  the crop boxes were checked by zooming the same region.
- Pass 3: `./scan validate` clean.

## Conventions followed

≦/≧ as `\leqq`/`\geqq`; the old not-equal sign (= with a vertical stroke) as `\neq` (as ch11);
∇ for the nabla before g, U; `\varrho`, `\vartheta`, `\varphi`, `\varepsilon` as printed.
Inline exercises in the middle of a section, an `exercises` division only for a group at a
section's end (as ch10, ch11). Theorems without a title; the printed Roman number in the
`Original` comment. Italic statements set without a heading are `theorem`/`definition` blocks
(p. 341 definition, p. 352 analogue of Ch. X Theorem VI, p. 367 Riemann's theorem); italic
conclusions embedded in a running sentence (pp. 344, 355, 369) are kept as `<em>` in the sentence.

## Conventions to add

- In the small type of exercises, ≤ is printed with a single bar (p. 339, Exercise 3 a): written
  `\leq` with a comment (ch11 did the same for ≥ in a footnote).
- A superscript in text ("2^d Ser.", footnote p. 370): written "2d" with a comment.
- Lettered special cases run into paragraphs (§10, A–G): kept as words of their paragraphs
  ("*A.* ζ = z + b."), each paragraph with an `xml:id` so that "types C and D", "type F" are xrefs.
- Small type (exercises, the remark on limits p. 339) is not marked.
- "arc c" (the angle of a complex number) written `\operatorname{arc}`.

## Renumbered divisions

None. Sections 1–13 are PreTeXt sections 12.1–12.13. (Theorems I–X are numbered by PreTeXt
12.n on a counter shared with the definition and the three unheaded theorems, so e.g. Theorem VI
does not print as 12.6; every reference to them in this chapter is an xref with the printed label.)

## References out of the entry

- To ch10 (transcribed, ids exist): Theorem I as Harnack's theorem p. 249 (ch10-theorem-1);
  § 5 Chapter X (ch10-continuation); Theorems IV, V, VI on pp. 351–352 (ch10-theorem-4/5/6) —
  **judgment**: in the paragraph opening § 7 (pp. 351–352) "Theorem IV", "Theorem V", "Theorem VI"
  are read as Chapter X's (the harmonic-continuation theorems of § 5 there; the paragraph begins
  "The theorems of § 5, Chapter X"), while "Theorem VI, below" is this chapter's. "Theorem IV,
  page 259" (p. 352) is ch10's. "§ 9, page 273" and "page 276" (p. 364) → ch10-equipotential-surfaces
  (no smaller id exists there; page 276 also carries an XREF comment).
- To ch11: Exercise 5, page 338 (p. 362) → ch11-ex-log-5.
- To the Bibliographical Notes: "page 377" (pp. 354) → xref bibliographical-notes.
- XREF comments (targets not transcribed yet): ch3 Exercise 9, p. 64; ch4 Exercise 2, p. 88;
  ch4 footnote p. 110 (Jordan theorem); ch5 p. 135, ch5 § 2 p. 125; ch6 § 7 p. 172; ch7 p. 206
  (the books referred to — probably on spherical harmonics); ch9 p. 236 (end of § 2), p. 237
  (Green's integral), p. 248 (exercises at the close of the chapter).

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- p. 339 (PDF 353): "this chapter will be devoted a study" (to missing).
- p. 341 (PDF 355): "complex varible".
- p. 342 (PDF 356): Exercise 5 "show if that" for "show that if".
- p. 346 (PDF 360): "real postitve z"; "the domain obtained from I by warping the cut" — an upright
  I where T is meant (zoomed; the glyph is a roman I).
- p. 354 (PDF 368): second vanishing integral "u[1, ϑ)" (square bracket for parenthesis).
- p. 356 (PDF 370): s_m defined as "the sum of the first n + 1 terms", with cos nγ and n throughout — m and n mixed, kept.
- p. 359 (PDF 373): arithmetic means "s_0, (s_0+s_1)/2, (s_0+s_1+s_2)/2" — the third denominator is printed 2 (zoomed at 600 dpi), 3 is meant.
- p. 364 (PDF 378): "contradition".
- p. 366 (PDF 380): "peiod"; "within R at which f(z) vanishes" (R where T is used) — kept, no comment needed beyond this note.
- p. 370 (PDF 384): "Incidentially".
- p. 373 (PDF 387): footnote "Abbildungssatzes fur Polygone" (no umlaut).
- p. 374 (PDF 388): "the region outside a a closed polygon" (a repeated at the line break).
- p. 376 (PDF 390): σ = **2**/(2π|sin ϑ|) = e/(2π√(1 − x²)): the first numerator is a clear 2 at
  600 dpi; the display before it and the second fraction require e.
- p. 350 (PDF 364): |R_n| ≦ |z − a|^{n+1}/ϱ^n · …: the denominator is printed ϱ^n; kept (not obviously a misprint; noted only).
- p. 352 (PDF 366): "w(z) is analytic in R'" (R' though the theorem says R) — kept, noted only.

## Faint or broken marks (kept at the sensible reading, commented)

- p. 341 (PDF 355): |η| = (η₁Δx + η₂Δy)/√((Δx)²+(Δy)²) — the fraction bar and surd bar are broken; no bars on the numerator.
- p. 348 (PDF 362): √(1 − k²) printed short (no visible vinculum); read as covering 1 − k².
- p. 350 (PDF 364): the bars of |z − a|^{n+1} are not visible, only gaps; supplied.
- p. 357 (PDF 371): exponent of (φ − φ₀) read as 2/3 (flat-topped 3, could be taken for 8).
- p. 358 (PDF 372): Exercise 1 integrand — only the right absolute-value bar visible; left supplied.
- p. 362 (PDF 376): "ard" (broken n) in the display defining R, read "and".
- p. 370 (PDF 384): "Matematica" with a damaged e.
- Missing full stops after: "(written arc c)" and "2π" (p. 339); exercise numbers "2" (p. 342), "3", "5" (p. 361), "9" (p. 375); "de^w/dw = e^w" (p. 347); "circles" (p. 359); "straight line", "ζ-plane" (p. 361); "p" in "p 236" (p. 363); "∞" (p. 375).
- Specks left of displays on pp. 339, 344, 350: not part of the text.
- Reader's pencil marks crossing the section numbers "1" (p. 338) and "2" (p. 340): ignored.

## Judgments for the reviewer

- Small-type paragraph "If w = f(z) is a complex number …" (p. 339) between Exercises 4 and 5 of § 1: kept as an ordinary paragraph between inline exercises.
- p. 344: "The Point ∞." is placed in § 4 (it precedes the § 5 heading on the same page).
- p. 360/361: "T" printed upright in "simply connected domain T" (p. 366) — written as math T.
- Greek/Latin: v in Euler's formulas (p. 347, e^{iv} = cos v + i sin v) read as Latin v (shape, and the book's convention); γ_i in Exercise 8 (p. 375) read as gamma (descending loop).
- Fig. 29 width 48 %, Fig. 30 width 37 % of the 313-pt text block; empty captions (the original prints only the label).
- Theorem III (p. 345), Theorem IV (p. 350): "Conversely," roman inside the italic statement; Theorem VII (p. 364): second sentence roman — all inside the one statement, noted in comments.

## Display count

Every display on each page was transcribed as an `md` (several-line displays as `mrow`s or one
numbered `aligned` block when the original gives one number to several lines: (7), (8), (15)).
