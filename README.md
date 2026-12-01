# Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics

Supplementary material for the PhD thesis "Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics" by Pallavpreet Kaur, Deakin University, 2026.

The thesis is made up of three essays. This repository holds the analysis files supporting all three.

## Contents

| File | Relates to | Description |
|---|---|---|
| `SLR_Essay1_Process_Derivation_041126.xlsx` | Essay 1 | Systematic literature review workbook showing how the processes and propositions in the conceptual framework were derived. |
| `Thesis_Analysis_Scripts_Essay2_011226.pdf` | Essay 2 (Chapter 3) | R and Python scripts for the fsQCA analysis: main analysis and robustness checks (Scripts 1-4), unrelated variety from two-digit industries (Script 5, Section 3.5.6), the code for Figures B1-B4, and the recipe map code. |
| `Thesis_Analysis_Scripts_Essay3_011226.pdf` | Essay 3 (Chapter 4) | R scripts for the regression analysis. |
| `Paper2_Homeostasis_Construction_18112026.pdf` | Essay 2 (Chapter 3) | Construction of the Homeostasis index (Equation 3.3), with its R script and verification. |
| `fsQCA_R_Output_Paper2_Main_01122026.pdf` | Essay 2 (Chapter 3) | R output for the main fsQCA analysis (Tables 3.2-3.6, B3, B4, B8-B10). |
| `Paper2_R_Output_Robustness_01122026.pdf` | Essay 2 (Chapter 3) | R output for the robustness checks (Tables B1, B2, B5, B6, B7 and Section B.4). |
| `Paper3_R_Console_Output_291126.pdf` | Essay 3 (Chapter 4) | R console output: primary models, cross-effect checks, margins, pairwise comparisons, and the overlapping-window robustness specification with candidate controls. |

## The three essays

- **Essay 1** builds a conceptual framework of entrepreneurial ecosystem dynamics from a systematic literature review, drawing on Developmental Systems Theory and Coleman's framework, and sets out testable propositions.
- **Essay 2** tests those propositions with fuzzy-set qualitative comparative analysis (fsQCA) on 88 Australian SA4 regions, using ecosystem homeostasis and productive entrepreneurship as outcomes.
- **Essay 3** uses regression analysis to examine how interregional networks (migration and venture-capital flows) shape ecosystem homeostasis and productive entrepreneurship.

## Run order (Chapter 3, fsQCA)

The scripts read `FSQCA_data.csv` from the working directory.

1. Script 0: Homeostasis index construction (builds the Homeostasis column of `FSQCA_data.csv`; see `Paper2_Homeostasis_Construction_18112026.pdf`).
2. Script 1: main fsQCA analysis.
3. Script 2: robustness to the calibration anchors and the consistency threshold. Run this before Scripts 3 and 4.
4. Script 3: robustness check on unicorn firms.
5. Script 4: robustness check on the frequency threshold of two cases.
6. Script 5: robustness check using unrelated variety computed from the two-digit industries (Section 3.5.6).

The code for Figures B1-B4 and the recipe maps is in the same file (sections I.6 and I.7).

## Run order (Chapter 4, regression)

The Chapter 4 scripts read their source files from a data folder in the working directory; the file names are given at the top of each script. Heteroskedasticity-robust (HC1) standard errors are used throughout.

1. Script 1 is run first in a new R session.
2. Scripts 2-5, 7-10 and 12-14 are then run in the same session. Script 2 must be run before Scripts 3 and 4.
3. Script 6 is self-contained and is run in a separate, new session.
4. Script 11 is run after Script 6.

| Script | Thesis tables and figures |
|---|---|
| `Paper3_Script1_Primary_Specification.R` | Tables 4.4-4.6 |
| `Paper3_Script2_Cross_Effects_TablesC1_C2.R` | Tables C1, C2 |
| `Paper3_Script3_Predicted_Margins_Figures4.2_4.3.R` | Figures 4.2, 4.3 |
| `Paper3_Script4_Pairwise_Comparisons_Tables4.7_C9.R` | Tables 4.7, C9 |
| `Paper3_Script5_Robustness_Diagnostics_TableC7.R` | Table C7; Section 4.4.5 |
| `Paper3_Script6_Robustness_Specification_TablesC3_C6.R` | Tables C3-C6 |
| `Paper3_Script7` to `Script14` | Table C8; Section 4.4.5 |

The scripts are reproduced in `Thesis_Analysis_Scripts_Essay3_011226.pdf`; the console output is in `Paper3_R_Console_Output_291126.pdf`.

## Software

R 4.5.3 (QCA package 3.25 for fsQCA; tidyverse and related packages for the regression analysis) and Microsoft Excel (literature review workbook).

## Data

The underlying data are not included in this repository. Enquiries about the data should be directed to the author. In Essay 2 the second outcome is Productive Entrepreneurship (Crunchbase-listed firms per capita); in `FSQCA_data.csv` it is the column "Productive entrepreneurship".

## Maps

The maps (Figure 4.1 in Chapter 4, and the maps in Chapter 3 and Appendix B) use ABS ASGS Edition 3 (2021) SA4 boundaries. In Chapter 3, each SA4 is coloured by its membership in the fsQCA recipes (Tables 3.5 and 3.6), taken from the R output. The code that draws the Chapter 3 recipe maps is in `Thesis_Analysis_Scripts_Essay2_011226.pdf` (section I.7); it needs the SA4 boundary files, which are not included.

## Notes

- Console output files contain local file paths from the author's computer. In the two Essay 2 output files, the second outcome's label was updated to "Productive entrepreneurship" in the text after the run (a note on each cover page says so); no results were changed.
- Where the fsQCA solution has tied models, the thesis reports the main and alternative solutions, and the R output lists all tied models.

## Citation

Kaur, P. (2026). *Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics* [Doctoral thesis]. Deakin University.

## Licence

MIT License. See `LICENSE`.
