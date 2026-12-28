# Notes: Preface (entry `preface`, PDF page 9)

## What was done
- Read the skill (SKILL.md, scans.md, pitfalls.md, article-elements.md) and `transcription/conventions.md`.
- Manifest written (one page, prose only: no mathematics, displays, footnotes or figures; display count 0 = 0).
- Prose transcribed from the OCR and checked line by line against the page image, with zooms of the damaged places and the dateline.
- `./scan validate`: clean; every reference has its target.

## OCR errors corrected (checked on the page image, PDF 9)
"to.the" → "to the" (speck); "Wpok" → "book"; "ral maticnn" → "mathematician"; "squarcly" → "squarely"; "numcrous" → "numerous"; "OsGoop J am" → "Osgood I am"; "A .PXANDER" → "Alexander"; "w‘th" → "with"; "codéperation" → "coöperation"; "under-/take" joined as "undertake".

## Damaged print (sensible reading kept, commented in the source; not questions)
- PDF 9, line 3 of ¶2: an ink blot covers "bo" of "book".
- PDF 9, line 4 of ¶2: an ink blot covers "th" of "mathematician".
- PDF 9, line 2 of ¶2: a blot over the end of "appealed".
- PDF 9, ¶4: "Alexander" printed with the L and E broken/faint ("A ..EXANDER").
- PDF 9, ¶4: "with" printed with the stem of the i missing (only the dot shows).
- PDF 9, ¶1: specks between "to" and "the", and below the line "literature of the day."

## Judgments for the reviewer
- Page comment written `page [v] (PDF 9)`, since no number is printed (page map).
- "Chapter IV" and "Chapter XI" are `xref`s to `ch4` and `ch11`, `text="custom"`, link text the printed numeral.
- Small-capital names (Coolidge, Osgood, Alexander Weinstein, F. E. Ulrich) set in ordinary case; "F. E." joined by a no-break space as printed (thin space).
- Closing: PreTeXt's `preface` does not allow `signature`; the signature "O. D. Kellogg." and the place and date ("Cambridge, Mass.", "*August*, 1929.") are one `attribution` with three `line`s. The original sets place/date at the left and the name at the right on the same level; the order of the lines is a typographic change. "August" is italic as printed.
- "Gauss'," and "Green's": apostrophes as typed characters (not quotation marks).

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- Names printed in small capitals in prose are written in ordinary case (no markup).
- A preface's closing signature/place/date is an `attribution` of `line`s.
