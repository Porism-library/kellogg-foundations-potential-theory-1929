# Notes: Chapter I, The Force of Gravity (ch1)

PDF pages 15–42, printed pages 1–28. The entry runs from the chapter heading (PDF 15) to the end of
exercise 3 of § 11 (PDF 42), and stops before the heading of Chapter II on the same page.

## What was done

- Pass 1: I read every page image beside the OCR text (`./scan pagetext 15 42`) and wrote the
  manifest (`manifest.md`).
- Pass 2: I took the prose from the OCR and checked it against the page images. I read every
  display and every inline formula in the exercises from zooms (300 dpi, and 600 dpi where a sign
  or subscript was in doubt). There are page comments for printed pages 1–28, `Original` comments
  on every section, exercise, equation, figure and footnote, and ids prefixed `ch1-`.
- Figures 1–5 are cropped with `./scan crop` (`assets/ch1-figure-1` … `5`). Each has an empty
  caption, since the original prints only "Fig. N.", and a description.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: each page's displays were counted against the file (PDF 16: 1, 18: 3, 19: 5, 20: 3,
  21: 6, 22: 4, 23: 4, 25: 4, 26: 1, 27: 3, 28: 5, 29: 2, 30: 4, 31: 1, 32: 3, 33: 3, 34: 3, 35: 8,
  36: 3, 37: 2, 38: 5, 39: 3, 40: 2, 41: 3, 42: 1). They all agree.

## Structure decisions for the reviewer

1. **Ellipsoidal Homoeoid (PDF 36).** § 9 goes on after its exercises with a passage under the
   italic run-in head "Ellipsoidal Homoeoid." PreTeXt allows nothing after a section's `exercises`
   division except other specialised divisions, and a section `conclusion` is refused there. The
   passage is therefore the `conclusion` of § 9's exercises division (`ch1-ellipsoidal-homoeoid`),
   titled with the run-in head. The order is as printed, but the passage now renders inside the
   Exercises division. Please check whether this is acceptable.
2. **Newton's law (PDF 15)** is set as its own italic paragraph with no heading. I made it a
   `principle` (`ch1-principle-gravitation`), following the rule that an unheaded theorem-like
   statement is still marked up as a block. PreTeXt will print "Principle 1.1.1".
3. **The result on PDF 39** ("In accordance with the amplified statement …", italic, holding (9) and
   (10)) is introduced by "We arrive at the result:". I made it a `theorem`
   (`ch1-theorem-amplified-law`). The roman words "or, of course, any equivalent system" after (10)
   are kept outside it.
4. The italic sentences inside paragraphs (PDF 17, 19, 21, 24, 25, 31, 41) are `em`, not blocks.
   This includes the whole-paragraph italic sentence on PDF 19 beginning "Thus the wire attracts …":
   it begins with "Thus", reads as the conclusion of the text before it, and is not set apart the
   way the statement on PDF 39 is. A reviewer may prefer a block.
5. **Exercises** are `exercise`s in an `exercises` division titled "Exercises" in each section that
   has them. The answers, printed inline ("Answer, …"), stay in the statement. Exercise 18 of § 9
   ((a), (b)) and exercise 3 of § 11 (a), b), c)) use `task`s, so PreTeXt letters them "(a)".
   Exercises 4 and 11 of § 9 and exercise 4 of § 7 letter a), b), c) inline in the sentence; those
   letters are kept as text.
6. **Exercise 5 of § 8 (PDF 31).** The quotation runs into a display, and the closing quote and full
   stop are printed on the display's line. A `q` cannot hold a display, so the marks are `<lq/>` …
   `<rq/>`, with `<rq/>.` after the display.
7. **Footnote on PDF 16** has a second paragraph ("The value of γ there given …"). A `fn` holds no
   `p`, so the two paragraphs are joined.
8. **Equation numbers.** Book numbering: (1)–(10) print as (1.1)–(1.10). The three-line displays (1),
   (2) and (9), (10) carry the number on the middle row; on the page it is centred on the group.
   (6) has it on the first of its two rows.
9. **Cross-references.** References to sections (§ 4, § 8, …) are plain `xref`s, so they print as
   "Section 1.4". References to exercises keep the printed number as custom text
   (`Exercise <xref text="custom">4</xref>`). Page references keep the printed words as custom text,
   pointing to: p. 7 → the "Homogeneous solid sphere" paragraphs; p. 22 → § 10; page 27 → the
   paragraph defining specific force; page 3 → the paragraph with the amplified statement; page 4 →
   § 4; p. 10 and page 16 → the exercise named. Outside the entry:
   - PDF 20, footnote: "Chapter VII" is an `xref` to `ch7` with custom text, and "(page 176)" has
     `<!-- XREF: ch7, § 1, page 176 (PDF 190), the paragraph Conductors -->`.
   - PDF 32, footnote 1: "Chapter IV, § 8, p. 100" has
     `<!-- XREF: ch4, § 8, page 100 (PDF 114), regular regions -->`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 15: "Newtons Law of Universal Gravitation" has no apostrophe.
- PDF 17: "eachother" is printed as one word.
- PDF 20: ΔF_k = σΔS_k/r_k² **+** σΔS_k/(a² + z² − 2az cos ϑ'_k). The sign between the fractions is a
  plus sign, checked at 600 dpi. The sense calls for "=".
- PDF 22: "a unit particle at P (z, 0, 0)" (the attracted point is on the z-axis).
- PDF 23: ΔF = λ'_k ΔS_k / r_k², with a capital S, where the text has Δs_k before and after.
- PDF 23: "The results will be the the components".
- PDF 24: "Couloumb's law" (the book spells it so in Chapter VII too).
- PDF 25: "Let the (y, x)-plane coincide with that of the disk" (the axis of the disk is the x-axis).
- PDF 34, § 9 exercise 7: the first answer line has log[(h − x + 2a + d)/(2a(x − a))] for x ≦ 0, as
  printed.
- PDF 37, footnote: "Traité de mécanique rationelle".
- PDF 34, footnote: "Eotvos" in the text but "The Eotvös Torsion Balance" (umlaut on the second o
  only) in the title.

## Unreadable / supplied

- PDF 34, § 9 exercise 7, second answer line: the letter before "− h" inside the bracket is broken,
  and only its right half shows. I read it as x (x − h, the counterpart of h − x in the line above),
  with an `UNREADABLE` comment. Please confirm.

## Faint marks kept at their sensible reading (each has a comment in the source)

- Raised decimal points that are faint or lost: PDF 17 (1·070, 30·46, 453·6, ·0000046, 5·5) and PDF 34
  (1·6). The point after "U S." and after "pp" in the footnote on PDF 16.
- Final full stops not visible: PDF 17 ex. 2 ("lb."), PDF 24 ex. 5 ("from it."), PDF 29 ex. 8
  ("constant."), PDF 34 ex. 4 and 8, PDF 35 ex. 12, 13, 15, 16 ("edge."), PDF 41 ex. 1 ("vector.").
- PDF 32: the left bar of |ζ − z| in the bound for I is barely visible; the right bar is printed.
- PDF 19: the radical in c = √(x(l − x)) has a faint bar. It is read as covering x(l − x), the only
  reading that makes c the geometric mean that the next sentence describes.
- PDF 26, § 6 exercise 4: the numerator subscript of the first fraction of Z is the font's 4 (as in
  d₄ + c' of Y), giving (d₄ + b)/(d₁ + b). Checked at 600 dpi.

## Glyph readings

- y / ν: cos β = (η_k − y)/r_k (PDF 23) and the (x, y)-plane (PDF 27) look like ν, as the conventions
  predict; I read them as y by context.
- ρ is printed as ϱ throughout (PDF 22, 25, 30, 33, 34, 35, 36), written `\varrho`.
- Δ is the italic capital delta of increments, written `\Delta`.
- PDF 20: "z ≠ a" is the old sign (= with a vertical stroke), written `\neq`.
- \overline is kept where printed: r_k = \overline{PQ_k} (PDF 23, 25) and \overline{PA}, \overline{PB}
  (PDF 23). On PDF 41, r₀ = P₀Q shows no bar.

## Conventions to add

- **Raised decimal point** (6·664): written with an ordinary point (6.664), the plain standard form.
  Numbers with no leading zero keep it off (.00000006664, .0000046).
- **Page-range dash** (pp. 25—67, printed as a long dash): `<ndash/>`.
- **Personal names in caps-and-small-caps** (NEWTON, KEPLER, ZENNECK, CAUCHY, OSGOOD, …): written in
  ordinary case with no markup, since PreTeXt has no small-caps element.
- **ρ is printed as ϱ** throughout: `\varrho`.
- **Slanted fractions** in the prose of exercises (¹/₂, ¹/₄): `<m>1/2</m>`.
- **Integral limits** set above and below the sign: written `\int_a^b`, `\iint_S`, `\iiint_V`.
- **Titles in footnotes**, books, journals and the one italic article title (PDF 16, Heyl's
  "A Redetermination of the Constant of Gravitation"): all `pubtitle`.

## Renumbered divisions

None. Sections 1–11 are PreTeXt's 1.1–1.11, in the printed order.
