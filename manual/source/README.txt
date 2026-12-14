How to compile this manual
--------------------------
Upload the whole zip to Overleaf (New project > Upload project) and set
Menu > Compiler > XeLaTeX. Locally: latexmk -xelatex main.tex

Before publishing on Zenodo, edit the first lines of main.tex:
 - \manualdoi     : Zenodo concept DOI of the course materials (resolves to the latest version)
 - \manualaffil, \manualversion : check affiliation and version/date

Structure: main.tex (front matter, appendices), coursebook.sty (style),
chapters/*.tex (one file per chapter), figures/ (images and appendix PDFs).
