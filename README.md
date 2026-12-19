# Data Science Salary Analysis: U.S. vs. Non-U.S.

**Does the U.S. pay premium hold up when comparing data scientists at the same experience level?**

This graduate data science project uses Python, pandas, and Jupyter to compare reported compensation by experience level and turn the results into a short hiring presentation.

## What I analyzed

- Filtered the 2020–2022 dataset to 140 full-time records with the job title **Data Scientist**.
- Compared salaries in USD for U.S. and non-U.S. residents within entry, mid, and senior levels. Geography refers to employee residence, not employer location.
- Used grouped dot plots to show the spread of salaries, not just the averages.

## Key takeaway

Median U.S. pay was higher at every experience level represented in this sample. At the mid level, the median was **$130,000 for U.S. residents** (21 records) versus **about $47,400 for non-U.S. residents** (38 records).

This is a historical sample, not a current compensation benchmark. Sample sizes vary, and pooling non-U.S. countries obscures differences between markets.

## Project materials

- [Hiring presentation (.pptx)](Project%201%20Power%20Point%20-%20Tyler%20Levesque.pptx)
- [Runnable Jupyter notebook](salary-analysis.ipynb)
- [Notebook export (.pdf)](Project_1_jupyter_notebook_tyler_levesque.pdf)
- [Analysis dataset (.csv)](project_1_data.csv)

To reproduce the analysis, run `python -m pip install -r requirements.txt`, then open `salary-analysis.ipynb` in JupyterLab and choose **Run All**. The notebook uses the CSV already in this repository. The PDF shows the original analysis outputs.
