# SMart Inventory LEarning: reader data

Companion repository to the second edition of two books by Antonio Stagno (STAGNO&CO, 2026):

- *SMart Inventory LEarning in principle: Governing Inventory as a Strategic and Financial Asset*
- *SMart Inventory LEarning in practice: Exercises and Worked Solutions on a Single Case*

**Print edition reference: tag `v2.0.0`.** Use that tag to find the figures printed in the second edition. The main branch may move ahead of the books.

To get the files, use the green **Code** button and choose **Download ZIP**, or open a file and download it alone.

---

## What CycloPlus is, and what it is not

CycloPlus SA is a constructed company. Its figures were built for the books so that every chapter draws on the same case. It is a demonstration, and it describes no real company.

## The data behind the diagnosis

`SMILE_Modeling_Base_EN.xlsx` holds the 64 raw-material items of CycloPlus with their parameters and their targets. Both books refer to it in the section "The running case: CycloPlus SA".

| Sheet | Content |
|---|---|
| 0. Items | The parameters of each item. Blue cells are hypotheses, and every other sheet is computed from them. |
| 1. Targets | The target coverage of each item: cycle, safety and anticipation. |
| 2. Segments | Raw materials read by segment. |
| 3. Levels | The three levels of the chain: raw materials, semi-finished goods and finished goods. |
| 4. Ties | The checks that tie the items to the cost chain and to the stock tables of the case. |

The formulas are live. If you change a blue cell, the targets, the segments and the levels follow, and the figures stop matching the printed books.

## The exercise files of *in practice*

The folder `exercises` holds the companion Excel file of each exercise that uses one.

| File | Chapter of *in practice* |
|---|---|
| `02-SMILE_Data_Three_Natures_EN.xlsx` | Chapter 2, The Three Natures of Inventory |
| `07-SMILE_Data_Demand_Classification_EN.xlsx` | Chapter 7, Demand Classification |
| `08-SMILE_Data_Stock_Policies_EN.xlsx` | Chapter 8, Stock Policies |
| `09-SMILE_Data_Target_Coverages_EN.xlsx` | Chapter 9, Target Coverage |
| `10-SMILE_Data_Operating_Loop_EN.xlsx` | Chapter 10, The Operating Loop |
| `11-SMILE_Data_Improvement_Loop_EN.xlsx` | Chapter 11, The Improvement Loop |

The exercises of Chapters 1 and 3 to 6 are worked on paper, from the tables printed in the book. The worked solutions are in the book, in the part "Solutions to exercises".

## Conventions

- Amounts are in Swiss francs (CHF).
- A year counts 48 weeks.
- Coverages are in weeks.

## Terms of use

© 2026 XTENSO SARL. All rights reserved. You may use these files for your own study and for teaching with the books. Any other use, and any redistribution, requires the written permission of the publisher. See `LICENSE`.

SMart Inventory LEarning® and SMILE® are registered trademarks of XTENSO SARL. STAGNO&CO SARL publishes this work under license and maintains this repository.

## Citing this

> Stagno, A. (2026). *SMart Inventory LEarning in principle* and *SMart Inventory LEarning in practice*, second edition: reader data (version 2.0.0). STAGNO&CO.

See `CITATION.cff` for the machine-readable form.

## Errata and questions

Open an issue. A correction that affects a printed figure is recorded here and folded into the next edition, so that a reader who holds the printed book can always tell which numbers moved and why.
