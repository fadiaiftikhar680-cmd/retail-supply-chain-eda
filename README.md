# Exploratory Data Analysis — Retail Supply Chain Sales Dataset

An Exploratory Data Analysis (EDA) project on a Retail Supply Chain sales dataset, using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn to analyze patterns, detect outliers, and present meaningful insights through statistics and visualizations.

## 📌 Objective

To perform a complete EDA workflow on a retail dataset — understanding its structure, cleaning it, analyzing individual variables and relationships between them, and summarizing key insights and trends.

## 📊 Dataset

`Retail-Supply-Chain-Sales-Dataset.csv` contains 9,994 retail order records with columns including:

| Column | Description |
|---|---|
| `Order ID`, `Order Date`, `Ship Date`, `Ship Mode` | Order and shipping details |
| `Customer ID`, `Customer Name`, `Segment` | Customer information |
| `Country`, `City`, `State`, `Postal Code`, `Region` | Location details |
| `Product ID`, `Category`, `Sub-Category`, `Product Name` | Product details |
| `Sales`, `Quantity`, `Discount`, `Profit` | Order performance metrics |
| `Returned` | Whether the order was returned |

## 🛠️ Tech Stack

- Python 3
- [pandas](https://pandas.pydata.org/) & [numpy](https://numpy.org/) – data loading & manipulation
- [matplotlib](https://matplotlib.org/) & [seaborn](https://seaborn.pydata.org/) – data visualization

## 📦 Installation

Clone the repository and install the required dependencies:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install pandas numpy matplotlib seaborn
```

## 🚀 Usage

1. Make sure `Retail-Supply-Chain-Sales-Dataset.csv` is in the same folder as the notebook, and update the file path in the data-loading cell to point to it (e.g. `pd.read_csv("Retail-Supply-Chain-Sales-Dataset.csv")`).
2. Open the notebook in Jupyter Notebook or Jupyter Lab:

```bash
jupyter notebook EDA.ipynb
```

3. Run the cells in order from top to bottom.

## 🔍 Project Workflow

### 1. Dataset Selection
Retail Supply Chain Sales Dataset (CSV file).

### 2. Import Required Libraries
Pandas, NumPy, Matplotlib, and Seaborn.

### 3. Load the Dataset
- View the first 5 rows
- View the last 5 rows

### 4. Understand the Dataset
- Check dataset shape
- Check column names
- Check data types
- Display dataset information

### 5. Data Cleaning
- Check for missing values
- Remove/fill missing values
- Check for duplicate records

### 6. Single Variable Analysis
- Histogram of Sales distribution
- Count plot of Ship Mode frequency
- Box plot of Profit to detect outliers

### 7. Relationship Analysis
- Scatter plot of Sales vs Profit
- Bar plot comparing Sales across Categories
- Line plot showing Sales trend

### 8. Correlation Analysis
- Correlation matrix of numerical columns
- Heatmap for correlation visualization

### 9. Data Visualization
Additional visualizations including line plots, heatmaps, bar plots, scatter plots, box plots, violin plots, and a pair plot — covering more than 5 different chart types in total.

### 10. Insights and Conclusion
- Sales and profit performance varied across different categories and regions
- Some categories generated higher sales and profits than others
- Outliers were detected, indicating unusual values in the dataset
- Correlation analysis revealed relationships between key variables
- Data cleaning improved the dataset by handling missing and inconsistent values

## 📂 Project Structure

```
.
├── Retail-Supply-Chain-Sales-Dataset.csv   # Dataset
├── EDA.ipynb                                 # Main notebook with the full EDA workflow
└── README.md                                  # Project documentation
```

## 📄 License

This project is open source and available for personal or educational use.
