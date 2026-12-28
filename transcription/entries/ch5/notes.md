# Notes: Chapter V (ch5), PDF 135–160

## What was done

- Read the skill, scans.md, pitfalls.md, the book's conventions.md, and ch2/ch3/ch10/ch11 for house practice (inline exercises where a section's exercise groups have text between them; unheaded italic statements as `theorem`; displays in footnotes set inline; small capitals in ordinary case; superscript ordinals as "2d", "4th" with a comment).
- Pass 1: manifest.md. Pass 2: the whole chapter in `source/entries/ch5.ptx`, prose from the OCR checked against the page images, all mathematics read from zooms (600 dpi where a mark was in doubt). Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan; the file has the same number on every page (0, 2, 1, 4, 3, 7, 9, 4, 5, 5, 9, 7, 8, 7, 5, 4, 4, 4, 5, 4, 5, 6, 2, 5, 5, 2 for PDF 135–160).
- Fig. 19 cropped: `assets/ch5-figure-19.pdf/.svg` (PDF 138, box 36, 204, 86 × 80 pt, the "Fig. 19" label left out). Check the crop's edges: the labels O and P sit close to the bottom edge.
- No macros added to main.ptx.

## Renumbered divisions

None. (Theorems and equations take PreTeXt's chapter numbering, as the book rules say; printed labels are in the `Original` comments.)

## Conventions to add

- Bold vectors (u, v, V in the footnote of PDF 137) are `\mathbf{}`, as ch2 and ch3 already write the field V.
- The small type of this chapter prints "coordinates" without the diaeresis (PDF 137 fn, 155, 157, 158; checked at 600 dpi on PDF 158), while the body prints "coördinates" (PDF 138, 156). Kept as each prints it.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 141: "the polynomials other then P_n(u)": "then" for "than".
- PDF 144: "A similiar situation": "similiar".
- PDF 150: "we can chose N": "chose" for "choose".
- PDF 152: "If ϱ ≦ λ(1 − √2)a": (1 − √2) is negative; the argument needs (√2 − 1).
- PDF 157, § 7 Exercise 1: "7Ma/(60ϱ⁹)": no exponent on a (600 dpi); dimensions need Ma⁴. This may be the author's, so it is not for silent correction.
- PDF 158, § 7 Exercise 2: "principle axes of inertia": "principal".
- PDF 158, § 8: "H₁(a, y, z)/ϱ³" (600 dpi): a for x.
- PDF 158: "differentation".
- PDF 158: the theorem of § 8 is headed "Theorem V." again (the theorem of § 7 is also V); it should be VI. The page 145 reference "does not impair Theorem V" means this theorem and is linked to it (ch5-theorem-6) with the printed text "Theorem V".
- PDF 159: "inifinite".
- No display of the chapter is labelled (1): the numbering starts at (2) on PDF 138. Laplace's equation (PDF 137), the only earlier display, has no label (zoomed).

## Judgments for the reviewer (each with its PDF page)

1. PDF 150: the bar of ū. The text substitutes ū for u, but no bar can be seen in (21) or in "Now |u| is not greater than 1, since |u| …" (600 dpi). The bar is visible in P_n(iū) of the display after it and faintly in |iū| ≦ 1. Transcribed as the page shows (u without a bar where none prints). A reviewer may decide that the bars were meant throughout. This changes the notation, not the argument.
2. PDF 159, § 8 Exercise 4: "(n ≧ 1)". The sign is worn: the angle of > is clear, with only broken traces of bars under it. Read as ≧ (two independent harmonic polynomials exist for order 1 as well). If the reviewer sees a plain >, it should be `\gt`.
3. PDF 153: ∂/∂ν (derivative in the direction with cosines l, m, n) is read as Greek ν. The glyph is the v/ν shape that conventions.md says shape cannot settle; context (normal derivative) settles it.
4. PDF 152: "the cube c: |x| ≦ ·2a": read as .2a (a decimal 0.2a, raised point). This is what makes ϱ ≦ √3 · 0.2a < (√2 − 1)a work. Written `.2a`.
5. PDF 152: "met for Q(ξ, η, ζ)": the tail of Q is faint and looks like O; read as Q.
6. PDF 139 fn 2: "sphéroïdes". The page shows "sphéroıdes", but no i-dot in this footnote has printed, so a diaeresis would not show either. Read as ï.
7. PDF 137 fn: the missing points after "p. 362", "p" (252), "E" and "B" (E. B. Wilson), "given" and "place" are not visible on the page. They are kept absent with comments, following ch11's practice for a lost point. The "=" of P_n(1) = 1 (PDF 140), the signs in § 3 Exercise 11 (PDF 147) and the "=" of cos ϑ = u (PDF 155) are broken. Each is read as =, with a comment.
8. PDF 151–152: the three italic statements on power series have no heading. They are marked `theorem` (ids ch5-theorem-uniform, -termwise, -vanishing), so PreTeXt prints a "Theorem" heading the book does not have (standing rule).
9. `paragraphs` for the italic run-in heads contain inline exercises (§ 3) and theorems (§ 4). Validation accepts this. In § 3 the exercise headings "Exercise."/"Exercises." are not printed, as in ch10.
10. PDF 147, § 3 Exercise 13: the small-type paragraph "As it can be shown …" follows Exercise 13 and is kept as a second paragraph of that exercise. No point is visible at the end of the exercise's first sentence ("Legendre polynomials"). The middle integral of Exercise 14 has no dφ, as printed.
11. PDF 137: the footnote's two paragraphs are joined, and its six displayed formulas are set inline, since a PreTeXt `fn` holds neither (precedent: ch3). The footnote of PDF 148 is also two paragraphs, joined.
12. PDF 157 fn: "Chapter VIII (p. 211)" is the start of Chapter VIII. "Exercise 4, at the end of Chapter VIII, page 228" has an XREF comment, since ch8 is not transcribed yet. "Chapter XII, § 6" (PDF 139, two footnotes), "§ 4 Chapter X" (PDF 143), "Chapter X, § 2" (157), "page 52" (ch3, PDF 135–136, twice) and "Chapter VII, page 183" (155) are XREF comments. "page 40" links to `ch2-newtonian-solenoidal`.
13. Theorem IV (PDF 156): the parenthesis "(which may be taken at any point of free space)" is in roman inside the italic statement. This is recorded in a comment; PreTeXt sets the whole statement italic.
14. PDF 141, (12) and PDF 142, (13): the printed label stands beside the second line of (12) and the first line of (13). The number is put on that mrow. For (2) (PDF 138) it is on the second of four lines, as printed.

## Faint marks kept at their sensible reading (no question raised)

PDF 142 "ar d" (and); PDF 142 speck before "i. e."; PDF 145 speck right of a display; PDF 145 dxⁿ and PDF 152 ∂xⁱ whose x looks like λ; PDF 147 speck after "that" in Exercise 11; PDF 150 "tc" (to); PDF 155 speck over the final point of § 5 Exercise 2; PDF 158 "ot" (of), with its f broken; PDF 158 ϱ³ broken to look like Q³; PDF 158 the ≦ of |R_n| broken. The italic P of P_n(u) at the start of a sentence on PDF 149 is printed upright.
