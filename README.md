# Making Sense of AI

**How AI Works, How It Is Changing, and How to Evaluate It**  
*A Primer for Faculty, Students, and Staff*

Gregory Anderson  
Department of Physics, Northeastern Illinois University  
ORCID: [0000-0003-0346-7258](https://orcid.org/0000-0003-0346-7258)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25507003.svg)](https://doi.org/10.5281/zenodo.25507003)

## Download

- **[Download the PDF (Version 1.0, December 21, 2026)](making_sense_of_ai.pdf)**
- Archived copy on Zenodo: [doi.org/10.5281/zenodo.25507004](https://doi.org/10.5281/zenodo.25507004)

## Abstract

This document introduces artificial intelligence to faculty, students, and staff across academic disciplines. It explains how contemporary AI systems are trained and generate responses, and distinguishes AI models from the applications and agents built on them. It examines why AI capabilities are advancing rapidly but unevenly, how progress is measured, and why capability does not guarantee reliability. Two recurring examples—a historian's question about the French Revolution and an environmental scientist's question about ozone trends in Chicago—illustrate the document's central point: the important question about an AI response is not whether it sounds convincing, but what information and methods produced it and how its conclusions can be checked. The document supports AI literacy training and serves as a reference, focusing on foundational understanding rather than classroom pedagogy or institutional policy.

## Contents

1. What Is Artificial Intelligence?
2. How Do AI Models Work?
3. AI Models, Applications, and Agents
4. How AI Capabilities Are Advancing
5. Limitations and Critical Evaluation
6. Further Reading and Resources
7. Afterword: Reflections on Writing with AI

Appendix A: Glossary

The document also includes learning outcomes, an introduction built around two recurring queries, and references. The glossary gives a one-sentence definition of each key term and points to the section where it is explained.

## Files

| File | Description |
|------|-------------|
| `making_sense_of_ai.pdf` | Compiled document |
| `making_sense_of_ai.tex` | Main LaTeX source |
| `ai.bib` | Bibliography (BibTeX) |
| `glossary.tex` | Glossary entries (`glossaries` package) |
| `optimization_figure.tex` | TikZ source for Figure 2 |
| `images/` | Supporting figure files |

To build from source, use a LaTeX distribution with support for tagged PDF output and the `glossaries` package:

```sh
pdflatex making_sense_of_ai
biber making_sense_of_ai
makeglossaries making_sense_of_ai
pdflatex making_sense_of_ai
pdflatex making_sense_of_ai
```

`makeglossaries` requires Perl. On systems without Perl (for example, some MiKTeX installations on Windows), use `makeglossaries-lite` instead.

## Accessibility

The PDF includes tagged document structure, language metadata, figure alternative text, and semantic table headers. Accessibility review is ongoing. Automated PDF/UA-2 validation of the current version reports two issues associated with decorative footnote separator lines; omitting those lines produces a passing automated validation result. Automated validation does not replace manual reading-order and screen-reader testing.

## Status

Version 1.0 was published on December 21, 2026. Because the field changes quickly, the document will be revised periodically; each revision will receive its own version number and DOI on Zenodo. Comments and corrections are welcome; please [open an issue](https://github.com/gregorywanderson/making_sense_of_ai/issues).

## AI Assistance

AI applications (ChatGPT, Claude, Gemini, and DeepSeek) assisted with brainstorming, drafting, editing, and developing illustrations. Google Research's Deep Review provided an automated review of a late draft. The document's conceptual framing, selection of examples, fact checking, and substantive revisions were directed by the author, who retains responsibility for all of its content. Further reflections on the writing process appear in Section 7.

## Citation

> Anderson, G. (2026). *Making Sense of AI: How AI Works, How It Is Changing, and How to Evaluate It* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25507004

The DOI above identifies Version 1.0. To cite the document without specifying a version, use the all-versions DOI, [10.5281/zenodo.25507003](https://doi.org/10.5281/zenodo.25507003), which always resolves to the latest version.

BibTeX:

```bibtex
@techreport{Anderson2026MakingSenseAI,
  author      = {Anderson, Gregory},
  title       = {Making Sense of {AI}: How {AI} Works, How It Is Changing, and How to Evaluate It},
  institution = {Northeastern Illinois University},
  address     = {Chicago, Illinois},
  year        = {2026},
  month       = dec,
  note        = {Version 1.0},
  publisher   = {Zenodo},
  doi         = {10.5281/zenodo.25507004},
  url         = {https://doi.org/10.5281/zenodo.25507004}
}
```

## License

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). You may share and adapt the material, including for commercial purposes, provided you give appropriate credit and distribute adaptations under the same license.
