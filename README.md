
<img width="1436" height="866" alt="project_overview" src="https://github.com/user-attachments/assets/681c5b09-7b9b-40eb-8040-8dd1e4c0e210" />



# Scala Project Analysis

Exploratory analysis of the open-source **Scala** repository, using its GitHub pull-request history (Dec 2011 – Jan 2018) to answer: *Is the project healthy, and who should a new contributor ask for help?*

## Dataset

| File | Contents |
|---|---|
| `pulls_2011-2013.csv` | Pull requests, 2011–2013 (`pid`, `user`, `date`) |
| `pulls_2014-2018.csv` | Pull requests, 2014–2018 (same columns) |
| `pull_files.csv` | Files changed by each pull request (`pid`, `file`) |

In total: **6,200 pull requests**, **467 contributors**, **85,588** (PR, file) pairs.

## Approach

1. Combined the two pull-request files and converted dates to UTC datetimes.
2. Merged pull requests with the files they changed.
3. Counted activity by month and by user.
4. Identif![Uploading project_overview.png…]()
ied recently changed files and the top contributors to one of them.
5. Compared two candidate experts by yearly activity.

## Key Findings

- **The project is still active.** Pull requests peaked in 2012–2013 (up to ~230 per month) and have held steady at about 50–70 per month since 2014.
- **A small core does most of the work.** About half of all contributors submitted only one pull request, while the top contributor (`retronym`) submitted 1,030.
- **Recent work is concentrated in the compiler, library and test folders.** The 10 latest pull requests touched 34 files.
- **Best contact for `Calculate.scala`: `xeno-by`.** They made the most changes to the file (11) and the most recent one (2014). `soc` is the better choice for general, recent project questions, as they stayed active through 2016.

![Monthly pull requests](images/fig1.png)

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## How to Run

```bash
pip install pandas matplotlib jupyter
jupyter notebook Scala_Project_Analysis.ipynb
```

Place the three CSV files in a `datasets/` folder next to the notebook.

## Limitations

The data was collected in January 2018. Pull-request counts measure activity, not code quality, and only the PR author is recorded (not reviewers).
