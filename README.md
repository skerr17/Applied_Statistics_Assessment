# Applied Statistics Assessment

**Author:** Stephen Kerr  
**Module:** Applied Statistics, HDip in Computing and Data Analytics, ATU  
**Lecturer:** Ian McLoughlin

## Purpose

This repository contains my assessment for the Applied Statistics module.
It is a statistical analysis of the classic Iris dataset (Fisher, 1936), covering
distributions, correlation, t-tests and one-way ANOVA.

The full analysis is in the Jupyter notebook [`problems.ipynb`](problems.ipynb).

## Contents of the Notebook

| Problem | Topic |
|---|---|
| 1 | Exploring the distribution of petal length and fitting normal distributions |
| 2 | Pearson correlation between petal length and petal width, overall and by species |
| 3 | Independent-samples t-tests comparing the three species |
| 4 | One-way ANOVA and the multiple-comparisons problem |

## Repository Structure

```text
.
├── data/
│   └── iris.csv          # Iris dataset (see Data Source below)
├── img/
│   └── iris_species.png  # Image used in the notebook introduction
├── AGENTS.md             # Guidance for AI coding assistants
├── problems.ipynb        # Main assessment notebook
├── requirements.txt      # Python packages required to run the notebook
└── README.md
```

## How to Run

Requires Python 3.10 or later.

1. Clone the repository:

   ```bash
   git clone https://github.com/skerr17/Applied_Statistics_Assessment.git
   cd Applied_Statistics_Assessment
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

The notebook runs top to bottom in well under three minutes and needs no internet
connection, because the dataset is stored locally in `data/`.

## Data Source

`data/iris.csv` is the version of the Iris dataset distributed with the
[seaborn-data repository](https://github.com/mwaskom/seaborn-data), as specified in
the assessment brief. It contains 150 flowers (50 of each of *setosa*, *versicolor*
and *virginica*) with four measurements in centimetres.

Original source: Fisher, R. A. (1936). *The use of multiple measurements in taxonomic
problems.* Annals of Eugenics, 7(2), 179–188. Also available from the
[UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris).

## Use of AI

AI tools were used as a learning and programming aid in line with the guidance in
[`AGENTS.md`](AGENTS.md).

## Assessment Brief

The assessment brief and marking scheme are in the module repository:
[Applied Statistics assessment brief](https://github.com/ianmcloughlin/applied-statistics/blob/main/assessment.md)

---
**End**