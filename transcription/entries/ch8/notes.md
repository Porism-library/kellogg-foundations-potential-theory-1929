# Notes: Chapter VIII, Harmonic Functions (ch8)

Printed pages 211-228, PDF 225-242. From the heading "Chapter VIII. / Harmonic Functions." on
p. 211 (PDF 225) to just above "Chapter IX." on p. 228 (PDF 242).

## What was done

- Pass 1: read the OCR text and the image of each of the 18 pages; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch8.ptx`. The prose comes from the OCR, checked against the page
  images. Every display was read from zooms (300-600 dpi where dense). Page comments mark each
  printed page.
- Fig. 26 (PDF 238) cropped with `./scan crop 238 28 329 90 155 26` → `assets/ch8-figure-26.{pdf,svg}`
  (label "Fig. 26." left out; no caption printed).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

Counts: 7 sections, 15 theorem blocks (I-XIII, I', and the titled "Gauss' Theorem of the
Arithmetic Mean"), 14 numbered displays (1)-(14) plus 3 hand-tagged (I), (II), (III), 19 exercises,
8 footnotes, 1 figure. I counted the displays page by page against the scan and they agree
(p. 211: 0, 212: 4, 213: 2, 214: 3, 215: 2, 216: 6, 217: 4, 218: 3, 219: 2, 220: 1, 221: 5,
222: 1, 223: 2, 224: 3, 225: 5, 226: 6, 227: 4, 228: 3).

## Looks wrong in the original (kept as printed, each with a comment)

- PDF 227, display (2): the left member is printed (∇V)², with V, although V has just been
  identified with U (the right member has U ∂U/∂n, and the text goes on with (∇U)²). This is
  harmless since V = U, so I recorded it only in a comment, without "As printed".
- PDF 235: "the results of Chapter V (Theorems IV, VI, VIII, XI)". Chapter V has only six theorems.
  The ones cited, on the jumps of surface and double-layer potentials and their normal derivatives,
  are Theorems IV, VI, VIII, XI of Chapter VI. This is probably a misprint for "Chapter VI". I
  marked it `<!-- As printed -->` and wrote an XREF comment to ch6 marked "probably".
- PDF 239, the bracket computation, third line: "h ∬_σ [V(x, y, z₂(x, y)) + V(x, y, z₁(x, y))] dσ".
  A 600-dpi zoom shows a clear "+". The sign must be "−": the line before has a difference, and
  so does the next display, [V(x, y, z₂) − V(x, y, z₁)]. Marked `<!-- As printed -->`.

## Judgments a reviewer should check

- PDF 232-237, the normal in (5), (6), (III), (7), (8), (9), and in U₂, U₃ (PDF 235): read as Greek
  ν. The text says "Here ν denotes the normal" (PDF 233), and the glyph matches the ν of the
  ellipsoidal coordinates λ, μ, ν on PDF 230. In the jump relations on PDF 235 the page has italic n
  (∂U₂/∂n₊ and so on), and I kept n there.
- PDF 233, the density (∂U/∂ν)/4π of the second term of (III): a short dash stands at the left
  end of the fraction bar. It is shorter than the minus signs of the other two densities, and level
  with the bar. I read it as a broken piece of the bar (no sign), because (III) gives this term a
  plus sign. There is a comment at the spot. If it were a minus, it would contradict (III).
- PDF 237, U(P) = (1/4πr²) ∬_S U dS: the r is damaged (only its stem prints); read as r.
- PDF 230, Exercise 4, "λ = λ₁ ≦ 0": the lower bar is faint but present; read as ≦. Exercise 3,
  region 0 ≦ x ≦ 2π, 0 ≦ y ≦ 1, 0 ≦ z ≦ 1: all read as ≦ (bars faint). PDF 239,
  (0 < ϑ₁ < 1, 0 < ϑ₂ < 1): all plain < on a 600-dpi zoom.
- PDF 230 (Exercise 3, m² ≠ n²; Exercise 4, three times ≠): the old not-equal sign, = crossed by
  a vertical stroke, written \neq (as ch4 does).
- PDF 227, the denominators of ∂U/∂x = ∂U/∂y = ∂U/∂z = 0: the y has lost its descender and looks
  like v. Read as y, by the conventions.
- PDF 229-242: in small type, several full stops did not print: after "Suggestion" and "degrees"
  (PDF 230), after the last 1 of Exercise 3's region (PDF 230), after "0" in Exercise 2 of § 3
  (PDF 232), after "R" in Exercise 1 of § 7 (PDF 242), after "p" in "p 226" (PDF 241), after "c" in
  "l. c" (PDF 226). I supplied each one, with a comment, except "p 226", which I kept as printed.
  Exercise numbers printed without a point (2, 3) need nothing, since PreTeXt sets the numbers.
- PDF 233, Theorem VII: "closed-regular region" is printed with a hyphen in mid-line; kept.
- Roman words inside italic statements: "Also," in Theorem IV (PDF 227), "(regular or not)" in
  Theorem X (PDF 237), "If" at the start of Theorem XI (PDF 241). Recorded in comments; PreTeXt sets
  the whole statement in italic.
- The footnote mark of Theorem XIII sits after the numeral of the heading (PDF 241). PreTeXt allows
  no footnote there, so it hangs on the first word of the statement.
- § 1's exercises (PDF 229) are followed by the "Remarks on Uniqueness Theorems". So they are
  inline `exercise` elements, without the printed head "Exercises." (as ch5 does), and the Remarks
  are a titled `paragraphs`.
- PDF 234, footnote: "Encyklopadie", with no dots over the a. Written "Encyklopädie", as ch7 does.
  Lichtenstein's italic article title is marked as `articletitle`.
- Theorem I' (PDF 232) is a `theorem` with no title, and PreTeXt numbers it in the run (8.7). As a
  result Theorems VII to XIII print as 8.8 to 8.14, and the titled Gauss theorem also takes a
  number. The printed label is in each `Original` comment. The reviewer may prefer a different
  treatment for I'.
- Page references to targets in other entries point at the smallest division I could find there:
  p. 113 (§ 9) → `ch4-three-variables`, "second extension principle (p. 113)" →
  `ch4-second-extension`, p. 119 → `ch4-lightening`, page 87 → `ch4-normal-regions`,
  Exercise 5 page 98 → `ch4-ex-7-5`, Exercise 4 page 94 → `ch4-ex-5-4`, § 4 p. 139 → `ch5-analytic`,
  page 197 → `ch7-analytic-continuation`, Exercise 2 p. 191 → `ch7-ex-5-2`, page 317 →
  `ch11-nested-sequence`. These have XREF comments because the target has no xml:id or the file is
  not yet written: ch2's footnote on p. 38, ch10 Theorems VI (p. 261) and XIII (p. 271), and ch9 § 4
  (p. 242).
- New ids that other entries can target: `ch8-fn-koebe` (footnote p. 226), `ch8-regular-at-infinity`
  (p. 217), `ch8-green-field` (p. 212), and `ch8-ex-3-2` (Exercise 2, p. 218, which ch11 cites as
  "Exercise 1, page 222"; that one is `ch8-ex-5-1`).

## Renumbered divisions

None. The sections are numbered 1-7, as printed.

## Conventions to add

- Normal derivative in Green's third identity and its consequences: the Greek ν (`\nu`) where the
  page prints it (Chapter VIII, PDF 232-237), distinct from the n of ∂U/∂n elsewhere.
- Old not-equal sign (= with a vertical stroke): `\neq`.

## Unreadable

Nothing.
