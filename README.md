# A7 — Trust and Reliance on AI Advice

A final research project for HCDE 410. This study asks whether participants who reported higher trust in AI advice were more likely to change an initially correct answer to an incorrect one after receiving incorrect advice.

## What this notebook is

[A7 final report.ipynb](./A7%20final%20report.ipynb) contains the full research report, Python code, figures, and results. It covers five main parts.

1. **Introduction and background** — Explain what motivated the study, review prior work, and state the research question and hypothesis. An interview with a programmer helped motivate the question.
2. **Data and methods** — Use the Human–AI Interactions Dataset to select trials where participants started with a correct answer, received incorrect advice labeled as coming from AI, and gave a valid final answer. Calculate a switching rate for each participant within each task.
3. **Findings** — Use three figures to show trust ratings, switching rates, and how the two vary together. Table 1 reports the number of participants, Spearman’s rank correlation coefficient (ρ), and the p-value for each task.
4. **Discussion and conclusion** — Interpret the findings, discuss how the study design limits what can be concluded, and consider how interfaces might help users check advice before revising an answer.
5. **References and AI use** — Document the research sources, dataset, and ways ChatGPT assisted with the project.

## Deliverable & workflow

- Read the report and view the figures and results in [A7 final report.ipynb](./A7%20final%20report.ipynb).
- Keep the notebook, dataset, README, and license together in the project repository.
- Commit revisions as you work, push the final version to GitHub, and submit the repository link on Canvas.

## How to run

1. Open `A7 final report.ipynb` in UW JupyterHub or JupyterLab with a Python 3 kernel.
2. Make sure `haiid_dataset.csv` is in the same folder as the notebook. If you need a copy, get it from the [original dataset repository](https://github.com/kailas-v/human-ai-interactions/blob/main/haiid_dataset.csv).
3. Install the required packages if they are missing.

   `python -m pip install pandas matplotlib scipy jinja2`

4. In JupyterLab, select **Kernel → Restart Kernel and Run All Cells**.

The notebook reads the local CSV and should report 1,813 eligible trials, display three figures, and produce a correlation table.

## License

The project is released under the MIT License. See [LICENSE](./LICENSE).

The Human–AI Interactions Dataset is credited to Vodrahalli et al. (2022). See the [original study](https://doi.org/10.1145/3514094.3534150), [dataset documentation](https://github.com/kailas-v/human-ai-interactions), and [upstream MIT license](https://github.com/kailas-v/human-ai-interactions/blob/main/LICENSE.txt).

