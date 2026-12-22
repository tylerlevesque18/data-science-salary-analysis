# Data science salaries by experience level

**How much did full-time data scientists earn inside and outside the U.S. at comparable career stages?** I used Python and pandas to filter 607 salary records from 2020–2022 to 140 full-time data scientists. I grouped them by employee residence and experience, then built a five-slide hiring recommendation.

## Median annual salary in USD

| Experience | U.S. residents | Records | Non-U.S. residents | Records |
| :--- | ---: | ---: | ---: | ---: |
| Entry | $95,000 | 6 | $39,958 | 14 |
| Mid | $130,000 | 21 | $47,404.50 | 38 |
| Senior | $150,000 | 51 | $89,487.50 | 10 |

U.S. residents had higher median pay at all three levels in this sample. The comparison I’d treat most cautiously for a U.S. hiring decision is entry-level pay. Just six records underpin that $95,000 figure.

These figures describe a historical sample. The non-U.S. group combines different labor markets, and an employee’s residence can differ from the employer’s location. The grouped dot plots in the analysis show how much individual salaries vary within each group.

## Original course submission

- [Hiring presentation (.pptx)](Project%201%20Power%20Point%20-%20Tyler%20Levesque.pptx)
- [Original notebook export (.pdf)](Project_1_jupyter_notebook_tyler_levesque.pdf)

## Reproduce the analysis

The [runnable notebook](salary-analysis.ipynb) was added later for the portfolio. It uses the [included CSV](project_1_data.csv) and checks how the medians change when identical rows are counted only once. For senior U.S. residents, that moves the median from $150,000 to $165,000. Identical records can represent different people, so the table above retains all observations.

From the repository root, run the following commands, then open `salary-analysis.ipynb` and choose **Run All**.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```
