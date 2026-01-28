Build a comprehensive sales data analysis system that loads sales data, performs various analyses, generates insights, and creates visual reports. This project introduces data analysis skills using pandas for real-world business scenarios.

🛠️ Technical Requirements:
Load sales data from CSV/Excel files
Clean and preprocess the data (handle missing values, correct data types)
Perform exploratory data analysis (EDA)
Calculate key metrics: total sales, average sale, top products
Generate monthly sales trends and reports
Create visualizations: bar charts, line graphs, pie charts
Export analysis results to multiple formats
Create a command-line interface for different analyses
📋 Step-by-Step Guide:
Step 1: Project Setup
• Install required packages: pandas, matplotlib, numpy
• Create project structure with data and notebooks folders
• Download or create sample sales dataset
Step 2: Data Loading and Exploration
• Create function to load sales data from CSV
• Display basic information about the dataset
• Check for missing values and data quality issues
• Identify data types and convert as necessary
Step 3: Data Cleaning
• Handle missing values appropriately
• Remove duplicate records
• Fix data type issues (dates, numbers, categories)
• Create cleaned dataset for analysis
Step 4: Basic Analysis
• Calculate total sales by product category
• Find top selling products and categories
• Analyze sales trends over time
• Calculate average order value
• Identify peak sales periods
Step 5: Advanced Analysis
• Calculate monthly sales growth rates
• Analyze customer purchase patterns
• Perform cohort analysis (optional)
• Calculate customer lifetime value metrics
• Generate sales forecasts (simple moving average)
Step 6: Visualization
• Create sales trend line chart
• Generate product category pie chart
• Create monthly sales bar chart
• Visualize geographical sales distribution
• Create dashboard with multiple charts
Step 7: Reporting
• Generate summary statistics report
• Create executive summary with key insights
• Export analysis results to Excel/CSV
• Save visualizations as image files
• Create interactive HTML report (optional)
💻 Sample Code:
# analyzer.py - Sales Data Analysis
import pandas as pd
import matplotlib.pyplot as plt
from datetime import datetime
import numpy as np

class SalesAnalyzer:
    """Analyzes sales data and generates insights"""
    
    def __init__(self, data_path):
        self.data_path = data_path
        self.df = None
        self.load_data()
    
    def load_data(self):
        """Load sales data from CSV file"""
        try:
            self.df = pd.read_csv(self.data_path)
            # Convert date column to datetime
            if 'order_date' in self.df.columns:
                self.df['order_date'] = pd.to_datetime(self.df['order_date'])
            print(f"Data loaded successfully. Shape: {self.df.shape}")
        except Exception as e:
            print(f"Error loading data: {e}")
    
    def clean_data(self):
        """Clean the sales data"""
        if self.df is None:
            print("No data loaded")
            return
        
        # Remove duplicates
        initial_rows = len(self.df)
        self.df = self.df.drop_duplicates()
        removed = initial_rows - len(self.df)
        print(f"Removed {removed} duplicate rows")
        
        # Handle missing values
        missing_values = self.df.isnull().sum()
        if missing_values.sum() > 0:
            print("Missing values found:")
            print(missing_values[missing_values > 0])
            # Fill numerical columns with median
            numeric_cols = self.df.select_dtypes(include=[np.number]).columns
            for col in numeric_cols:
                if self.df[col].isnull().sum() > 0:
                    self.df[col].fillna(self.df[col].median(), inplace=True)
            # Fill categorical columns with mode
            categorical_cols = self.df.select_dtypes(include=['object']).columns
            for col in categorical_cols:
                if self.df[col].isnull().sum() > 0:
                    self.df[col].fillna(self.df[col].mode()[0], inplace=True)
    
    def calculate_basic_stats(self):
        """Calculate basic sales statistics"""
        if self.df is None:
            return {}
        
        stats = {
            'total_sales': self.df['total_amount'].sum(),
            'average_order': self.df['total_amount'].mean(),
            'total_orders': len(self.df),
            'unique_customers': self.df['customer_id'].nunique(),
            'unique_products': self.df['product_id'].nunique()
        }
        
        # Add date range if available
        if 'order_date' in self.df.columns:
            stats['date_range'] = {
                'start': self.df['order_date'].min().strftime('%Y-%m-%d'),
                'end': self.df['order_date'].max().strftime('%Y-%m-%d')
            }
        
        return stats
    
    def analyze_sales_by_category(self):
        """Analyze sales by product category"""
        if 'category' not in self.df.columns:
            return pd.DataFrame()
        
        category_sales = self.df.groupby('category').agg({
            'total_amount': 'sum',
            'quantity': 'sum',
            'order_id': 'count'
        }).rename(columns={'order_id': 'order_count'})
        
        category_sales = category_sales.sort_values('total_amount', ascending=False)
        return category_sales
    
    def analyze_monthly_trends(self):
        """Analyze monthly sales trends"""
        if 'order_date' not in self.df.columns:
            return pd.DataFrame()
        
        # Extract month-year
        self.df['month_year'] = self.df['order_date'].dt.to_period('M')
        
        monthly_sales = self.df.groupby('month_year').agg({
            'total_amount': 'sum',
            'quantity': 'sum',
            'customer_id': 'nunique',
            'order_id': 'count'
        }).rename(columns={
            'customer_id': 'unique_customers',
            'order_id': 'order_count'
        })
        
        # Calculate month-over-month growth
        monthly_sales['growth_rate'] = monthly_sales['total_amount'].pct_change() * 100
        
        return monthly_sales
    
    def create_visualizations(self, output_dir='output'):
        """Create visualizations of sales data"""
        import os
        os.makedirs(output_dir, exist_ok=True)
        
        # 1. Monthly sales trend
        monthly_data = self.analyze_monthly_trends()
        if not monthly_data.empty:
            plt.figure(figsize=(12, 6))
            monthly_data['total_amount'].plot(kind='line', marker='o')
            plt.title('Monthly Sales Trend')
            plt.xlabel('Month')
            plt.ylabel('Total Sales ($)')
            plt.grid(True, alpha=0.3)
            plt.tight_layout()
            plt.savefig(f'{output_dir}/monthly_trend.png')
            plt.close()
        
        # 2. Sales by category
        category_data = self.analyze_sales_by_category()
        if not category_data.empty:
            plt.figure(figsize=(10, 6))
            category_data.head(10)['total_amount'].plot(kind='bar')
            plt.title('Top 10 Product Categories by Sales')
            plt.xlabel('Category')
            plt.ylabel('Total Sales ($)')
            plt.xticks(rotation=45, ha='right')
            plt.tight_layout()
            plt.savefig(f'{output_dir}/category_sales.png')
            plt.close()
        
        # 3. Order value distribution
        plt.figure(figsize=(10, 6))
        plt.hist(self.df['total_amount'], bins=30, edgecolor='black', alpha=0.7)
        plt.title('Order Value Distribution')
        plt.xlabel('Order Value ($)')
        plt.ylabel('Frequency')
        plt.grid(True, alpha=0.3)
        plt.tight_layout()
        plt.savefig(f'{output_dir}/order_distribution.png')
        plt.close()
        
        print(f"Visualizations saved to {output_dir}/")
    
    def generate_report(self, output_path='sales_report.xlsx'):
        """Generate comprehensive sales report"""
        try:
            with pd.ExcelWriter(output_path, engine='openpyxl') as writer:
                # Basic stats sheet
                stats = self.calculate_basic_stats()
                stats_df = pd.DataFrame([stats])
                stats_df.to_excel(writer, sheet_name='Summary', index=False)
                
                # Monthly trends sheet
                monthly_data = self.analyze_monthly_trends()
                if not monthly_data.empty:
                    monthly_data.to_excel(writer, sheet_name='Monthly Trends')
                
                # Category analysis sheet
                category_data = self.analyze_sales_by_category()
                if not category_data.empty:
                    category_data.to_excel(writer, sheet_name='Category Analysis')
                
                # Raw data sample sheet
                self.df.head(1000).to_excel(writer, sheet_name='Sample Data', index=False)
                
            print(f"Report generated: {output_path}")
            return True
        except Exception as e:
            print(f"Error generating report: {e}")
            return False
📊 Sample Output:
📊 SALES DATA ANALYSIS REPORT
===============================

📅 Analysis Period: Jan 2024 - Dec 2024

📈 BASIC STATISTICS:
- Total Sales: $1,245,678.90
- Total Orders: 4,567
- Average Order Value: $272.84
- Unique Customers: 1,234
- Unique Products: 567

🏆 TOP PRODUCT CATEGORIES:
1. Electronics: $456,789 (36.7%)
2. Clothing: $234,567 (18.8%)
3. Home & Garden: $198,765 (16.0%)
4. Books: $123,456 (9.9%)
5. Sports: $98,765 (7.9%)

📅 MONTHLY TRENDS:
- Highest Sales Month: November ($145,678)
- Lowest Sales Month: February ($89,012)
- Average Monthly Sales: $103,806.58
- Best Growth Month: April (+15.3%)

👥 CUSTOMER INSIGHTS:
- Repeat Customers: 345 (27.9%)
- Average Customer Value: $1,009.47
- Top 10% Customers Generate: 45.6% of revenue

💰 RECOMMENDATIONS:
1. Focus marketing on Electronics category
2. Improve customer retention programs
3. Consider seasonal promotions in Q4
4. Expand product range in high-performing categories
📤 Submission Requirements:
GitHub Structure:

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
Documentation Requirements
Complete guidelines for your project submission
Sales Data Analysis Dashboard
Project Description
A comprehensive sales data analysis system built with pandas that processes sales data, generates business insights, and creates visual reports. This project demonstrates data analysis skills for real-world business scenarios.

What I Learned
Pandas Fundamentals: Working with DataFrames and Series
Data Cleaning: Handling missing values, duplicates, and data type issues
Data Analysis: Calculating statistics, trends, and business metrics
Data Visualization: Creating informative charts and graphs
Report Generation: Exporting analysis results in multiple formats
Features
✓- Load sales data from CSV/Excel files
✓- Clean and preprocess data automatically
✓- Calculate key business metrics (total sales, average, growth rates)
✓- Generate monthly sales trends and reports
✓- Create multiple visualization types
✓- Export analysis results to Excel/CSV/Images
✓- Interactive analysis through Jupyter notebooks
✓- Comprehensive error handling
How to Run
bash Copy
# Install dependencies
pip install -r requirements.txt

# Run the analyzer
python main.py

# Or use Jupyter notebooks
jupyter notebook notebooks/exploration.ipynb
Required Libraries
pandas: Data manipulation and analysis
matplotlib: Data visualization
numpy: Numerical computations
openpyxl: Excel file support
jupyter: Interactive notebooks
Sample Output
Code Copy
📊 SALES DATA ANALYSIS REPORT
===============================

📅 Analysis Period: Jan 2024 - Dec 2024
💰 Total Sales: $1,245,678
📈 Average Monthly Sales: $103,806
🏆 Top Product Category: Electronics ($456,789)

📈 Monthly Sales Trend:
- Jan: $98,765
- Feb: $102,345
- Mar: $115,678
- ...

📦 Top 5 Products:
1. Laptop Pro: $123,456
2. Smartphone X: $98,765
3. Wireless Headphones: $67,890
4. Tablet Air: $56,789
5. Smart Watch: $45,678

📊 Customer Insights:
- Total Customers: 1,234
- Average Order Value: $256.78
- Repeat Customers: 345 (27.9%)