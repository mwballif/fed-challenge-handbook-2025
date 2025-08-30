# BYU College Fed Challenge Macro Handbook

A comprehensive handbook for the Federal Reserve Challenge competition, featuring modern formatting and professional design.

## Overview

This handbook provides essential macroeconomic concepts, policy frameworks, and analytical tools for Federal Reserve Challenge participants. It emphasizes dual-mandate reasoning, disciplined reaction functions, and evidence-based policy under uncertainty.

## Features

- **Modern Design**: Clean, professional layout with BYU blue color scheme
- **Comprehensive Content**: Covers inflation, labor markets, growth, financial conditions, banking, communication, and forecasting
- **Practical Tools**: Includes coach's checklists, drill sheets, and Q&A sections
- **Professional Typography**: Uses Latin Modern fonts with microtype for superior readability

## Structure

- **Title Page**: Professional BYU-branded cover
- **Table of Contents**: Clean navigation
- **Main Chapters**:
  1. Executive Summary & Policy-Making Playbook
  2. Foundations of Monetary Policy
  3. Inflation Diagnosis & Measurement
  4. Labor Market & Wages
  5. Growth & Real Activity
  6. Financial Conditions
  7. Banking & Credit
  8. Communication Strategy
  9. Forecasting Framework
  10. Policy Recommendations
  11. Q&A Preparation
- **Appendices**: Glossary, Drill Sheet, and Sources

## Building the Document

To compile the LaTeX document:

```bash
pdflatex main.tex
pdflatex main.tex  # Run twice for cross-references
```

## Requirements

- LaTeX distribution (TeX Live, MiKTeX, etc.)
- Required packages: xcolor, geometry, lmodern, microtype, booktabs, hyperref, and others (see Functional/Packages.tex)

## File Structure

```
├── main.tex                    # Main document file
├── Functional/                 # LaTeX configuration files
│   ├── Packages.tex           # Package imports
│   ├── Preamble.tex           # Document formatting
│   ├── Title_Page.tex         # Title page design
│   └── New_Page_Numbers.tex   # Page numbering setup
└── Content/                   # Chapter content files
    ├── 1-Preliminary.tex
    ├── 2-Foundations.tex
    ├── 3-Inflation.tex
    ├── 4-Labor.tex
    ├── 5-Growth.tex
    ├── 6-Financial.tex
    ├── 7-Banking.tex
    ├── 8-Communication.tex
    ├── 9-Forecasting.tex
    ├── 10-Recommendation.tex
    ├── 11-QA.tex
    ├── Appendix-Glossary.tex
    ├── Appendix-DrillSheet.tex
    └── Appendix-Sources.tex
```

## License

This handbook is created for educational purposes for the Federal Reserve Challenge competition.

## Contributing

To contribute to this handbook:
1. Fork the repository
2. Make your changes
3. Test compilation
4. Submit a pull request

---

*2025 Edition - Emphasizes dual-mandate reasoning, disciplined reaction functions, and evidence-based policy under uncertainty.*
