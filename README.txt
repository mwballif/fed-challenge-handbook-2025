College Fed Challenge Macro Handbook (2025 Edition)
---------------------------------------------------
How to compile:
1) Ensure you have a LaTeX distribution (TeX Live / MiKTeX).
2) Compile main.tex with pdfLaTeX:
     pdflatex main.tex
     pdflatex main.tex
   (run twice for ToC)

Notes:
- Uses your custom chapter/section macros, continuous section numbering,
  and page-number reset via Functional/New_Page_Numbers.tex.
- If your TeX installation lacks 'xhfill', install it or replace the
  SectionTitle rule with a standard \rule.
