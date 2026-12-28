# Notes: Bibliographical Notes (printed pp. 377–378, PDF 391–392)

## What was done
- Read both pages' OCR (`./scan pagetext 391 392`) against the page images, then checked every line against zooms at 286 dpi, with the doubtful words at 500–600 dpi (zooms in `zoom/`).
- Pass 1: `manifest.md`. Pass 2: `source/entries/bibliographical-notes.ptx`. Pass 3: `./scan validate` is clean, and every reference has its target.
- Structure: four introductory sentences, each a `p`, and each reference a `p` of its own, as printed. All italic titles are `pubtitle`. There is no mathematics, no display, no footnote and no figure. The running head and page number "378 Bibliographical Notes." are left out. PDF 391 prints no page number, so 377 comes from the page map.
- The text on PDF 392 ("in addition to Appell and Riemann-Weber, cited above") is written as `xref`s with `text="custom"` to the two entries on PDF 391 (`bibliographical-notes-appell`, `bibliographical-notes-riemann-weber`). This is a judgment: the reviewer may prefer plain text.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)
- PDF 391: "Théorie du potential" twice (Mathieu, Poincaré 1899), for "potentiel"; "magnétism" for "magnétisme"; "Funf Abhandlungen" (Korn), with no umlaut although the print is clean there; "Traité de mécanique rationelle" (Appell), for "rationnelle". (ch1's reviewers corrected "rationelle" with a footnote, `ch1-corrected-7`. Here it is only kept as printed, since corrections are the review's job.)
- PDF 392: "Hydrodynamic" (Wien), for "Hydrodynamik"; "Théorie analytic" (Fourier), for "analytique"; "Helmholz", for "Helmholtz"; "Love, A E. H :" and "Fourier, J. B. J :", with points missing; "Vol II" and "L Lichtenstein", with no points.

## Faint or worn marks, read at the sensible reading (with comments, not questions)
- PDF 391, "dcs Quadrats": the e is broken, read "des".
- PDF 392: the print is worn on this page (the i-dots fail throughout, e.g. "Leıpzıg"). On that ground I read "Körper" (Clebsch), "höheren" (Helmert) and "über" (Helmholz) with their umlauts, although none is visible on the first two and the third is barely visible. "Föppl": the umlaut is worn to one stroke and looks like an acute. Encyklopädie: the ä is read through worn print. A reviewer may want to compare these with "Funf" on PDF 391, which I kept without its umlaut because that page's print is clean.
- Specks on the page are left out as noise: a dot to the right of the Green entry (PDF 391), and a dot and a tick around "Cam-bridge" in the Jeans entry (PDF 392).

## Judgments for the reviewer
- Surnames printed in small capitals (and "von", "St.") are written in ordinary case, as ch1 does for names in its footnotes. If the book wants `<sc>`, it applies to every reference here.
- The series names printed in roman type, "Colloquium Publications of the American Mathematical Society" and "Mémorial des sciences mathématiques", are marked `pubtitle` because they are serial titles (each has a comment).
- The encyclopedia article titles ("Potentialtheorie", "Neuere Entwickelungen der Potentialtheorie. Konforme Abbildung") are printed in italic without quotation marks. I used `pubtitle`, not `articletitle`, which would add quotation marks the page does not have.
- Year and page ranges printed with a short dash (1885-86, pp. 464-503) are `<ndash/>`, as in ch1.
- Words broken at a line end are joined: "Cam-bridge" twice, "Geome-trische". The hyphens kept are real ones: "Riemann-Weber", "Hurwitz-Courant", "Lejeune-Dirichlet", "Differential- und".

## Renumbered divisions
None.

## Conventions to add
- Small-capital surnames in references are written in ordinary case, with no `<sc>`.
- Ranges of years and pages are written with `<ndash/>`.
