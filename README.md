Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics

Supplementary material for the PhD thesis "Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics" by Pallavpreet Kaur, Deakin University, 2026.

The thesis is made up of three essays. This repository holds the analysis files supporting all three.

Contents
File	Relates to	Description
SLR_Essay1_Process_Derivation_041126.xlsx	Essay 1	Systematic literature review workbook showing how the processes and propositions in the conceptual framework were derived.
Thesis_Analysis_Scripts_291126.pdf	Essays 2 and 3	R scripts for the fsQCA analysis (Chapter 3, Scripts 1-4) and the regression analysis (Chapter 4).
Thesis_Analysis_Scripts_Addendum_231126.pdf	Essay 2 (Chapter 3)	Additional scripts: unrelated variety from two-digit industries (Script 5, Section 3.5.6), the code for Figures B1-B4, and the recipe map code.
Paper2_Homeostasis_Construction_18112026.pdf	Essay 2 (Chapter 3)	Construction of the Homeostasis index (Equation 3.3), with its R script and verification.
fsQCA_R_Output_Paper2_Main_15112026.pdf	Essay 2 (Chapter 3)	R output for the main fsQCA analysis (Tables 3.2-3.6, B3, B4, B8-B10).
Paper2_R_Output_Robustness_18112026.pdf	Essay 2 (Chapter 3)	R output for the robustness checks (Tables B1, B2, B5, B6, B7 and Section B.4).
Paper3_R_Console_Output_291126.pdf	Essay 3 (Chapter 4)	R console output: primary models, cross-effect checks, margins, pairwise comparisons, and the overlapping-window robustness specification with candidate controls.
The three essays
Essay 1 builds a conceptual framework of entrepreneurial ecosystem dynamics from a systematic literature review, drawing on Developmental Systems Theory and Coleman's framework, and sets out testable propositions.
Essay 2 tests those propositions with fuzzy-set qualitative comparative analysis (fsQCA) on 88 Australian SA4 regions, using ecosystem homeostasis and high-growth entrepreneurship as outcomes.
Essay 3 uses regression analysis to examine how interregional networks (migration and venture-capital flows) shape ecosystem homeostasis and productive entrepreneurship.
Run order (Chapter 3, fsQCA)

The scripts read FSQCA_data.csv from the working directory.

Script 0: Homeostasis index construction (builds the Homeostasis column of FSQCA_data.csv; see Paper2_Homeostasis_Construction_18112026.pdf).
Script 1: main fsQCA analysis.
Script 2: robustness to the calibration anchors and the consistency threshold. Run this before Scripts 3 and 4.
Script 3: robustness check on unicorn firms.
Script 4: robustness check on the frequency threshold of two cases.
Script 5: robustness check using unrelated variety computed from the two-digit industries (Section 3.5.6; in the Addendum).

The code for Figures B1-B4 and the recipe maps is also in the Addendum.

Software

R 4.5.3 (QCA package 3.25 for fsQCA; tidyverse and related packages for the regression analysis) and Microsoft Excel (literature review workbook).

Data

The underlying data are not included in this repository. Enquiries about the data should be directed to the author.

Maps

The maps (Figure 4.1 in Chapter 4, and the maps in Chapter 3 and Appendix B) use ABS ASGS Edition 3 (2021) SA4 boundaries. In Chapter 3, each SA4 is coloured by its membership in the fsQCA recipes (Tables 3.5 and 3.6), taken from the R output. The code that draws the Chapter 3 recipe maps is in the Addendum (section I.7); it needs the SA4 boundary files, which are not included.

Notes
Console output files contain local file paths from the author's computer.
Where the fsQCA solution has tied models, the thesis reports the main and alternative solutions, and the R output lists all tied models.
Citation

Kaur, P. (2026). Examining Multilevel Interconnectedness in Entrepreneurial Ecosystems: Within-Ecosystem and Between-Ecosystem Dynamics [Doctoral thesis]. Deakin University.

Licence

MIT License. See LICENSE.
