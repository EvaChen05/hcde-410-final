# Trust and Reliance on AI Advice

a human-centered data research project for HCDE 410 at the University of Washington.

## Overview

This project examines whether people who report higher trust in AI advice are more likely to change an initially correct answer to match an incorrect recommendation.

Trust is a self-reported attitude. Correct-to-incorrect switching is used as one behavioral indicator of overreliance. Higher trust alone does not mean overreliance.

## Research Question

Is higher self-reported trust in AI advice associated with a higher rate of switching from a correct answer to an incorrect AI recommendation?

## Data

This project uses the Human–AI Interactions Dataset by Vodrahalli et al. (2022).

- [Dataset and documentation](https://github.com/kailas-v/human-ai-interactions)
- [Original study](https://doi.org/10.1145/3514094.3534150)
- Data repository license: MIT

The analysis focuses on advice presented as coming from AI. This label does not necessarily mean an AI model generated the advice.

## Methods

The planned study combines:

- Quantitative analysis of trust ratings and correct-to-incorrect switching rates, analyzed separately by task.
- One semi-structured interview exploring experiences of accepting, checking, and rejecting AI advice.

The study examines associations and cannot establish causation.

## Notebook and Running Instructions

The working report is `A7 final report.ipynb`.

Open the notebook in UW JupyterHub or JupyterLab with a Python 3 kernel. The project is in progress; analysis code, package requirements, and data-loading instructions are not yet complete.

## Privacy and Ethics

Results will be reported at the group level. Identifiable interview materials will be kept out of the public repository. Interview excerpts will only be shared with permission and after checking anonymity.

## License

Project materials are released under the [MIT License](LICENSE). Reused materials must retain their original copyright and license notices.

## AI Assistance
My everyday use of AI made me curious about when people trust and follow AI advice. I discussed possible research directions with ChatGPT and wrote an initial proposal. I then used ChatGPT to assess the proposal’s feasibility, search for public datasets, and explore methods for answering my research question. I reviewed the datasets myself and chose one that let me compare self-reported trust ratings with changes in participants’ answers after receiving advice. I initially planned to combine an interview with quantitative analysis. After discussing the scope with my instructor, I used the interview to explain the motivation for the study and based the analysis and findings on the public dataset.

A7 — Writing the Analysis Code
I mainly used ChatGPT to help write Python code. I first explained the study design, including how I wanted to select records where the advice was labeled as coming from AI, the participant initially answered correctly, the advice was incorrect, and the final answer was valid. I then explained how to calculate each participant’s incorrect switching rate and what I wanted each figure to show. ChatGPT helped me turn those steps into code, create the figures, and generate Table 1, which reports Spearman’s rank correlation coefficient (ρ) and the p-value for each task.

Example prompt for filtering the data in Findings
Use Python and the dataset I provided to prepare the data for Figure 1, which shows the distribution of self-reported trust ratings across five tasks. Keep records where the advice was labeled as coming from AI (advice_source == "ai"), the participant initially answered correctly (response_1 > 0), the advice was incorrect (advice < 0), and the final answer was neither zero nor missing. Keep only records with a participant ID, a task name, and a trust rating between 0 and 1, inclusive. A trust rating of 0 is valid.

A participant can have multiple records within the same task. Check that their trust rating is consistent across those records, then use one rating per participant per task in the histograms.

Example prompt for data prepare
Use Python to prepare the data for my analysis. Keep records where the advice was labeled as coming from AI, the participant’s first answer was correct, the advice was wrong, and the final answer was recorded and nonzero. Keep records with a participant ID, a task name, and a trust rating between 0 and 1, including both endpoints.
For each participant in each task, show their trust rating, how many records met those conditions, and how many of those records ended with a wrong answer. Divide the number of wrong final answers by the number of eligible records to get the switching rate. Put these results in one row per participant per task.
Example prompt for Figure 1
Plot five histograms in this order: art, census, cities, dermatology, and sarcasm. Use 10 equal-width bins in each panel. The x-axis should show self-reported trust from 0 to 1, and the y-axis should show the number of participants. Use the same y-axis scale for all panels. Include the sample size (n) in each panel title and label the dermatology panel dermatology (experts).
Example prompt for Figure 2
Plot one histogram per task in this order: art, census, cities, dermatology, and sarcasm. Use 10 equal-width bins from 0 to 1. The x-axis should show the switching rate, and the y-axis should show the number of participants. Use the same y-axis scale across panels, include the participant count (n) in each title, and label the dermatology panel dermatology (experts).
Example prompt for Figure 3
Create five scatterplots in the same order as the histograms: art, census, cities, dermatology, and sarcasm. Use a range of 0 to 1 on both axes for every panel so readers can compare the plots. Make the points partly transparent so overlapping observations are easier to see. Include the participant count (n) in each title and label the dermatology panel dermatology (experts).
Example prompt for Table 1
Help me create a table in Python using the trust ratings and switching rates from Figure 3. I want to see whether participants who reported higher trust were more likely to switch to an incorrect answer. Use one row per task and include the task name, the number of participants, Spearman’s correlation coefficient (ρ), and the p-value. If a result can’t be calculated, show N/A and explain why.

A7 — Reviewing and Revising the Report
After finishing my first draft, I installed and used data-analysis-report-writer. I asked ChatGPT to review the report’s methods, figures, conclusions, and limitations against the course rubric. I paid particular attention to whether my conclusions went beyond what the data could support. I decided which suggestions fit my project and revised the report accordingly.

Example prompt for reviewing the report
Here is my A7 report. Use data-analysis-report-writer to review it against the course rubric. Focus on whether the methods answer the research question, whether the figures are easy to understand, and whether the data support the conclusions. Point out specific passages that need work and suggest how I could improve them. If you cannot tell something from the report, ask me to clarify.

Finally, I used clear-writing to check the report’s tense, grammar, and wording. In particular, I revised future-tense statements carried over from the A5 proposal so they reflected what I did in A7. I also asked ChatGPT to identify repetitive or unclear sentences while keeping as much of my original wording as possible.

Example prompt for editing the writing
Use clear-writing to review the entire report. Correct tense and grammar, and simplify repetitive or unclear sentences while preserving the original meaning, data, and conclusions. If you are unsure what a sentence means, ask me before changing it.