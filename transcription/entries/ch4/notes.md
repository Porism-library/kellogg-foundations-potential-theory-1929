# Notes: Chapter IV, The Divergence Theorem (ch4)

## What was done

- Read every page image of PDF 98–135 next to the OCR (`./scan pagetext`). Zoomed every dense
  display, the footnotes, and each doubtful word or sign; `./scan lines` gave the boxes.
- Transcribed from the heading "Chapter IV. The Divergence Theorem." (PDF 98, below Exercise 8
  of Chapter III § 12) to the end of § 12, above "Chapter V." (PDF 135), into
  `source/entries/ch4.ptx`: 12 sections, 4 `paragraphs` (italic run-in heads), 14 numbered
  equations plus the hand-labelled pair (a), (b), 7 numbered theorems (I–VII), 5 unnumbered
  theorems and 1 lemma, 19 exercises (9 inline, 10 in 4 `exercises` divisions), 9 figures,
  9 footnotes, and a page comment for every printed page from 84 to 121.
- Cropped Figs. 14, 15a–d, 16a, b, 17, 18 to `assets/ch4-figure-*` (PDF and SVG), not redrawn;
  printed labels "Fig. N." left out. The crop tool also left `assets/ch4-figure-15a.json`.
- `./scan validate`: clean, every reference has its target.
- No macros added to `main.ptx`.

Display count by printed page (PDF): 84 (98): 0, 85: 0, 86: 3, 87: 6, 88: 1, 89: 2, 90: 6,
91: 0, 92: 0, 93: 3, 94: 1, 95: 4, 96: 2, 97: 1, 98: 2, 99: 2, 100: 1, 101: 2, 102: 0, 103: 1,
104: 3, 105: 2, 106: 6, 107: 5, 108: 6, 109: 7, 110: 1, 111: 4, 112: 2, 113: 0, 114: 4,
115–118: 0, 119: 1, 120: 1, 121: 0. The file has the same.

## Kept as printed (each has an `As printed` comment in the file)

- PDF 101 (p. 87): "Δσ = cos γ′ Δσ", with no bar on either side (600 dpi); from the equation
  before it, Δσ̄ = cos γ′ Δσ is probably meant.
- PDF 103 (p. 89): "with a field X, Y, Z)": no opening parenthesis (as in Chapter III, p. 48).
- PDF 103 (p. 89): "Stokes theorem holds", without the apostrophe.
- PDF 104 (p. 90): "in according to the convention".
- PDF 107 (p. 93): "Similary".
- PDF 111 (p. 97): "continous in I"; PDF 124 (p. 110): "the correspondence is continous".
- PDF 125 (p. 111): "Similarly, interior points of σ correspond to interior points of τ" —
  repeats what was just shown; τ → σ is probably meant. Zoomed: the page has σ … τ.
- PDF 127 (p. 113): "continuously differentiable in F," — a comma ends the paragraph; and F has
  no bar here although § 2 writes F̄ (500 dpi).
- PDF 133 (p. 119): "unecssential".

Not marked: "faces S with points in that sphere" (PDF 130; elsewhere "faces of S") has a
plain comment only; "the projection of all the edges … divide that plane" (PDF 99).

## Faint or broken marks (read at their sensible reading, each with a comment)

- PDF 100, equation (3): the double integrals carry the subscript σ; no bar visible at 464 dpi
  (the differentials are dσ̄). Written σ as seen. PDF 101: the subscript of ∬ in the area
  formula likewise shows Δσ without a bar. **Reviewer: check whether the bars are lost in the
  small subscripts or were never printed.**
- PDF 108, Exercise 1 b), h): "coordinates" without the diaeresis, in small type where i-dots
  also fail; written "coördinates" as in a), c).
- PDF 108, footnote: "Annaherung" written "Annäherung"; PDF 109 footnote: "fur" written "für"
  (the dots fail with the i-dots of the same footnotes).
- PDF 114, Exercise 1 of § 8: the last part's letter prints like "c)"; read as e).
- PDF 111: subscript in (a_i, a_{i+1}) broken; read i. PDF 101: y_k in the lim display partly
  broken. PDF 123: f_r, f_{x₁} broken letters read f_x.
- PDF 118: a speck after "a/2," in display b). PDF 102: a speck left of Exercise 2's display.
  PDF 126: a speck before "Show" in Exercise 2.
- Raised decimal points 0·1c, 1·2c, 1·8c, 1·5c (PDF 118–119) written with a period (as in
  Chapter III).
- Exercises without a point after the numeral (Original comment only): 4 of § 7, 2 of § 8
  (PDF 126). Exercise 4 of § 5 and Exercise 1 (p. 106) of § 8 have no final point.
- Pencil ticks at the chapter title and § 4 heading, a bracket on PDF 98, a stroke on PDF 100:
  a reader's, not transcribed.

## Unreadable

- PDF 122 (p. 108), equation (9): the subscript of the first f has not printed (a blank after
  the f at 800 dpi). Supplied as x₂, which the second term and the use of (9) on p. 109 force;
  `UNREADABLE` comment kept. **Reviewer: confirm.**

## Judgments for the reviewer

1. **Unheaded statements as blocks.** Italic statements set as paragraphs of their own are
   `theorem` blocks with no title: the divergence theorem for normal regions with (1) (PDF 100),
   the divergence theorem for regular regions (PDF 132), Stokes' theorem for regular surfaces
   (PDF 135). PreTeXt numbers them in the theorem run, which the page does not. Italic
   statements inside a sentence stay `em` (PDF 102, 105, 106, 110, 123, 127, 129, 130), as
   Chapter III did. The italic hypothesis of § 11 (PDF 133) is `em` around a display (14) —
   it is a hypothesis, not a result.
2. **Named blocks.** "The Heine-Borel Theorem¹:" (bold, PDF 109) → `theorem` titled; its
   footnote is hung on the first word "Let" (no `fn` in a title). "Schwarz' Inequality."
   (bold, PDF 121) → `lemma` titled (the text calls it a lemma). "Second Extension Principle:"
   (italic head, roman statement, PDF 127) → `theorem` titled; the statement starts lower-case
   as printed, and PreTeXt sets it in italic.
3. **Theorems I–VII** carry no title; the printed numeral is in the Original comment (book
   numbering, as Chapter X). The arguments after them are plain paragraphs (no "Proof" printed).
4. **Exercises in mid-section** (headed "Exercise." / "Exercises." with text following) are
   inline `exercise` blocks; the trailing groups are `exercises` divisions. § 8 prints
   Exercise 1 twice and Exercise 2 twice (PDF 114, 120, 126); ids ch4-ex-8-100-1,
   ch4-ex-8-106-1, ch4-ex-8-106-2, ch4-ex-8-112-2.
5. **Display with "where"** (PDF 117, type a)) and the labels a), b) of the region types are
   `\text{}` inside the display (`mrow`s with `\amp`). Type c) (PDF 118) is a short paragraph.
6. **Bars.** Projections σ̄, S̄, F̄ are `\bar{}`; the segments QP, PQ (PDF 109), printed with
   overbars, are `\overline{}` (Chapter III's convention).
7. **r, not γ,** for the normal region on PDF 130, 131, 134 ("let r denote the portion of R in
   one of the cubes"): the glyph sits on the baseline without a descending loop.
8. **ϱ** (PDF 108, 114, 121) is `\varrho` (Chapter X's form). The not-equal sign of PDF 114 is
   the old crossed form, written `\neq`.
9. **Page references** are `xref`s with the printed words: "page 85" → ch4-normal-conditions;
   "page 89" → ch4-ex-3-3; "page 98, Exercise 5" → ch4-ex-7-5; "Exercises 3 and 4, p. 98" →
   ch4-ex-7-3, -4; "§ 9, page 72" → ch3-stokes; "(14), page 73" → ch3-eq-14; "(9), page 39"
   → ch2-eq-9; "Exercise 6, page 37" → ch2-ex-4-6. "(see the footnote, p. 67)" (ch3, PDF 81)
   has no id there: XREF comment. § references are plain `xref`s (PreTeXt prints
   "Section 4.x"), as in Chapters I–III; "In section 4" (PDF 135) is a custom xref.
10. **Figures 15a–c and 16a, b**, printed side by side, are separate `figure`s.
11. **Footnote titles**: Osgood's *Advanced Calculus*, *Funktionentheorie*, *Lehrbuch der
    Funktionentheorie*, Courant's *Differential- und Integralrechnung*, *Annales de l'Ecole
    Normale Supérieure*, *Journal für Mathematik und Physik* are `pubtitle`; Heine's *Die
    Elemente der Funktionentheorie* is `articletitle`. Superscript "th", "d" (4th, 3d) written
    on the line. Names in small capitals in ordinary case.

## Conventions to add

- **Projection bar** on a single letter (σ̄, S̄, F̄): `\bar{}`.
- **Hand labels (a), (b)** on lines of a display: `\tag{a}` per `mrow`.

## Renumbered divisions

None. Sections 1–12 keep their order (4.1–4.12).

## Not done

HTML and PDF builds were not run (the worker and the reviewer do that). Constructs not yet seen
rendered: `vmatrix` (PDF 125), `\dfrac` in a numerator (PDF 104), `\displaystyle` inside a
numerator's `\left|…\right|` (PDF 123).
