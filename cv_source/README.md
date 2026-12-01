# CV and résumé sources

LaTeX sources for the PDFs in `assets/pdf/` (also kept on Overleaf).

| File | Output on the site |
| --- | --- |
| `main_cv.tex` | `assets/pdf/Niranjan_Rajesh_CV_Nov26.pdf` (3-page academic CV) |
| `main_corporate.tex` | `assets/pdf/Niranjan_Rajesh_Resume_Nov26.pdf` (1-page résumé) |
| `main.tex` | older résumé template, not published |

Build with `pdflatex main_cv.tex` (run twice), then copy the PDF into `assets/pdf/`.
This folder is excluded from the Jekyll build.
