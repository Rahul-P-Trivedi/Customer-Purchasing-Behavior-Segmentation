# Customer Purchasing Behavior Segmentation

An exploratory analysis and K-Means clustering project that groups customers based on purchasing behavior, income, purchase frequency, and loyalty score.

## Project Overview

`MLTask5(tab_2).ipynb` explores a customer purchasing dataset, cleans and visualizes the data, scales selected numeric features, and applies K-Means clustering to identify four customer segments.

## Dataset

The project uses `Customer Purchasing Behaviors.csv`, which contains 238 rows and seven columns:

- `user_id`
- `age`
- `annual_income`
- `purchase_amount`
- `loyalty_score`
- `region`
- `purchase_frequency`

Place the CSV in the same folder as the notebook. The notebook includes customer IDs; confirm the data's source, license, and sharing permission before publishing the CSV to a public repository.

## Analysis and Method

- Check dataset dimensions, data types, summary statistics, missing values, and duplicates
- Plot distributions for age, income, and purchase amount
- Explore purchase amount versus income, and loyalty versus purchase frequency
- One-hot encode region for descriptive analysis
- Standardize annual income, purchase amount, purchase frequency, and loyalty score
- Use the elbow method to inspect cluster counts, then fit K-Means with four clusters
- Visualize the clusters and compare their average characteristics

The K-Means model uses the four standardized numeric features. Although region is one-hot encoded in the notebook, it is not included in the scaled feature matrix used for clustering. `user_id` is also excluded from the clustering features.

## Recorded Cluster Profiles

The notebook's four clusters can be summarized from their recorded averages:

| Cluster | Average age | Average annual income | Average purchase amount | Average loyalty score | Average purchases |
|---|---:|---:|---:|---:|---:|
| 0 | 51.6 | 71,558 | 610 | 9.14 | 25.7 |
| 1 | 26.8 | 41,915 | 230 | 4.09 | 13.5 |
| 2 | 35.3 | 55,137 | 397 | 6.42 | 19.0 |
| 3 | 43.8 | 63,778 | 500 | 8.00 | 22.1 |

These are descriptive groups from this dataset, not externally validated customer categories. Cluster numbers are arbitrary labels and can change between runs or data versions.

## Requirements

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install packages with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Run the Notebook

1. Clone this repository and change into its folder:

   ```bash
   git clone [repository URL]
   cd [repository folder]
   ```

2. Place `Customer Purchasing Behaviors.csv` beside `MLTask5(tab_2).ipynb`.
3. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook
   ```

4. Run the cells from top to bottom.

## Repository Contents

```text
.
├── MLTask5(tab_2).ipynb
├── Customer Purchasing Behaviors.csv
└── README.md
```


