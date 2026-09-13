# Seamoon Pandey: Résumé

LaTeX source for my résumé: one A4 page, single column, so applicant-tracking systems can read it.

**[Download the PDF](resume.pdf)** · [GitHub](https://github.com/seamoonpandey) · [LinkedIn](https://www.linkedin.com/in/seamoonpandey/)

## Build

```bash
pdflatex -interaction=nonstopmode resume.tex
```

No second pass is needed, because the document uses no cross-references.

- **Tectonic** (self-contained, fetches packages on demand): `tectonic resume.tex`
- **Overleaf:** upload `resume.tex` and compile with pdfLaTeX.

## Fonts: read before changing

The résumé uses **Nimbus Sans** via `\usepackage[scaled=0.92]{helvet}`.

It previously declared `\usepackage{lato}`. That was silently broken: MiKTeX installs `lato.sty` and `lato.map` but **not** the Lato TFM/Type 1 font files, so LaTeX fell back to Computer Modern and rendered the body text as bitmaps (Type 3 fonts). Bitmaps print poorly and extract badly, and application portals read the text of submitted PDFs.

Check after any font change:

```bash
pdffonts resume.pdf
```

Every row should read **Type 1** (or Type 0/TrueType). **Type 3** means the font did not load.

To use Lato on a distribution that has the real font files (Overleaf, TeX Live full), swap the `helvet` lines for `\usepackage{lato}`.

## Layout notes

- Section headings use `titlesec`. `\MakeUppercase` belongs in the *before-code* (4th) argument of `\titleformat`. In the *format* (2nd) argument, `\uppercase` swallowed the rule code after it and raised `Undefined color 'RULEGRAY'`.
- The text is tuned to fit one A4 page. If you add content, reclaim space through `\parskip`, the `\titlespacing` of `\section` or the `geometry` margins before cutting content.

## Files

| File | Purpose |
|------|---------|
| `resume.tex` | Source |
| `resume.pdf` | Compiled output (tracked) |
| `.gitignore` | Ignores LaTeX build artifacts |
