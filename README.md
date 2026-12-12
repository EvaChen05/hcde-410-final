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
- [Dataset license (MIT)](https://github.com/kailas-v/human-ai-interactions/blob/main/LICENSE.txt)

The analysis focuses on advice presented as coming from AI. This label does not necessarily mean an AI model generated the advice.

## Methods

I calculated each participant’s correct-to-incorrect switching rate and used Spearman’s rank correlation to compare it with self-reported trust within each task. The interview helped motivate the research question.

The study examines associations and cannot establish causation.

## Notebook and Running Instructions

1. Open the [final report notebook](A7%20final%20report.ipynb) in UW JupyterHub or JupyterLab with a Python 3 kernel. The notebook uses pandas, matplotlib, scipy, and jinja2. If needed, install them with `python -m pip install pandas matplotlib scipy jinja2`.
2. Place `haiid_dataset.csv` beside the notebook. If the file is missing, download it from the [original dataset repository](https://github.com/kailas-v/human-ai-interactions/blob/main/haiid_dataset.csv).
3. In JupyterLab, select **Kernel → Restart Kernel and Run All Cells**. The notebook should report 1,813 eligible interaction records and display three figures and a task-level correlation table.

## Privacy and Ethics

The notebook reports results by task and uses the interview only as motivation.

## License

Project materials are released under the [MIT License](LICENSE). Reused materials must retain their original copyright and license notices.

## AI Assistance

I used ChatGPT to help draft and revise text, suggest plotting code, and review the report. The final notebook includes the AI assistance disclosure.