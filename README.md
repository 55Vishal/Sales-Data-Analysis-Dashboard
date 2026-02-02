# Sales Data Analysis Dashboard

## Project Description

A comprehensive sales data analysis system built with pandas that processes sales data, generates business insights, and creates visual reports. This project demonstrates data analysis skills for real-world business scenarios.

## What I Learned

- **Pandas Fundamentals**: Working with DataFrames and Series for data manipulation
- **Data Cleaning**: Handling missing values, duplicates, and data type issues
- **Data Analysis**: Calculating statistics, trends, and business metrics
- **Data Visualization**: Creating informative charts and graphs using matplotlib
- **Report Generation**: Exporting analysis results in multiple formats (Excel, images)
- **Object-Oriented Programming**: Designing a modular SalesAnalyzer class
- **Error Handling**: Implementing robust error handling for data processing

## Features

- ✅ Load sales data from CSV/Excel files
- ✅ Clean and preprocess data automatically (handle missing values, duplicates, data types)
- ✅ Calculate key business metrics (total sales, average order value, growth rates)
- ✅ Generate monthly sales trends and reports
- ✅ Create multiple visualization types (line charts, bar charts, histograms)
- ✅ Export analysis results to Excel/CSV formats
- ✅ Save visualizations as image files (PNG)
- ✅ Interactive analysis through command-line interface
- ✅ Comprehensive error handling and logging

## Project Structure

```
week7-sales-analysis/
│── sales_analyzer/
│ ├── __init__.py
│ ├── data_loader.py
│ ├── data_cleaner.py
│ ├── analyzer.py
│ ├── visualizer.py
│ └── reporter.py
│── notebooks/
│ ├── exploration.ipynb
│ └── analysis.ipynb
│── data/
│ ├── raw/
│ │ └── sales_data.csv
│ ├── processed/
│ └── reports/
│── tests/
│── requirements.txt
│── README.md
│── .gitignore
└── main.py
```

## How to Run

### Prerequisites

- Python 3.7+
- Required libraries (see below)

### Installation

1. Clone or download the project
2. Install dependencies:

```bash
pip install -r requirements.txt
```

### Usage

#### Command Line Interface

```bash
python salesDataAnalysis.py
```

#### Programmatic Usage

```python
from salesDataAnalysis import SalesAnalyzer

# Initialize analyzer
analyzer = SalesAnalyzer('data/sales_data.csv')

# Clean data
analyzer.clean_data()

# Get basic statistics
stats = analyzer.calculate_basic_stats()
print(stats)

# Generate visualizations
analyzer.create_visualizations()

# Create Excel report
analyzer.generate_report()
```

## Required Libraries

- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **numpy**: Numerical computations
- **openpyxl**: Excel file support

Install all dependencies:

<!-- bash
pip install pandas matplotlib numpy openpyxl -->


## Sample Data Format

The system expects CSV data with the following columns:

```csv
order_id,customer_id,product_id,category,quantity,total_amount,order_date
1,101,201,Electronics,2,299.98,2024-01-15
2,102,202,Clothing,1,49.99,2024-01-16
...
```

## Sample Output

### Console Output

```
Data loaded successfully. Shape: (60, 7)
Removed 0 duplicate rows

📊 BASIC STATISTICS:
total_sales: 14799.4
average_order: 246.65666666666667
total_orders: 60
unique_customers: 9
unique_products: 60
date_range: {'start': '2024-01-15', 'end': '2024-12-05'}

🏆 SALES BY CATEGORY:
               total_amount  quantity  order_count
category
Electronics         4499.88        24           12
Home & Garden       1799.84        24           12
Clothing            1499.87        24           12
Sports              1199.88        18           12
Books                799.92        18           12

📅 MONTHLY TRENDS:
           total_amount  quantity  unique_customers  order_count  growth_rate
month_year
2024-01          499.95         8                 5            5           NaN
2024-02          499.95         8                 5            5          0.0
2024-03          749.93        12                 5            5         50.0
2024-04          749.93        12                 5            5          0.0
2024-05          749.93        12                 5            5          0.0

Visualizations saved to output/
Report generated: sales_report.xlsx
```

### Generated Files

- **sales_report.xlsx**: Excel workbook with multiple sheets:
  - Summary: Basic statistics
  - Monthly Trends: Month-by-month analysis
  - Category Analysis: Sales by product category
  - Sample Data: First 1000 rows of processed data

- **output/** directory containing PNG images:
  - `monthly_trend.png`: Line chart of monthly sales
  - `category_sales.png`: Bar chart of top categories
  - `order_distribution.png`: Histogram of order values

## Class Documentation

### SalesAnalyzer

Main class for sales data analysis.

#### Methods

- `__init__(data_path)`: Initialize with CSV file path
- `load_data()`: Load and preprocess CSV data
- `clean_data()`: Remove duplicates and handle missing values
- `calculate_basic_stats()`: Return dictionary of key metrics
- `analyze_sales_by_category()`: Return DataFrame with category analysis
- `analyze_monthly_trends()`: Return DataFrame with monthly trends
- `create_visualizations(output_dir='output')`: Generate and save charts
- `generate_report(output_path='sales_report.xlsx')`: Create Excel report

## Data Processing Pipeline

1. **Data Loading**: Read CSV with automatic date parsing
2. **Data Cleaning**:
   - Remove duplicate rows
   - Fill missing numerical values with median
   - Fill missing categorical values with mode
3. **Analysis**:
   - Basic statistics calculation
   - Category-based aggregation
   - Monthly trend analysis with growth rates
4. **Visualization**: Generate charts using matplotlib
5. **Reporting**: Export results to Excel format

## Error Handling

The system includes comprehensive error handling for:
- File not found errors
- Data parsing issues
- Missing columns
- Visualization failures
- Report generation errors
