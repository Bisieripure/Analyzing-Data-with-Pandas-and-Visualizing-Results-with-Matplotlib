# Analyzing-Data-with-Pandas-and-Visualizing-Results-with-Matplotlib
Analyzing Data with Pandas and Visualizing Results with Matplotlib
# ---------------------------------------------------------
# Sales Data Analysis & Visualization Assignment
# Libraries: pandas, matplotlib
# ---------------------------------------------------------

# Import required libraries
import pandas as pd
import matplotlib.pyplot as plt

# Optional: for better-looking plots
plt.style.use('seaborn-v0_8')

# ---------------------------------------------------------
# Task 1: Load and Explore the Dataset
# ---------------------------------------------------------

# Load dataset (replace 'sales_data.csv' with your actual file path)
df = pd.read_csv('sales_data.csv')

# Display first few rows
print("===== FIRST 5 ROWS OF DATA =====")
print(df.head(), "\n")

# Display data info
print("===== DATA INFO =====")
print(df.info(), "\n")

# Check missing values
print("===== MISSING VALUES =====")
print(df.isnull().sum(), "\n")

# Clean the data (drop or fill missing values)
df = df.dropna()  # Alternatively: df.fillna(0, inplace=True)

# ---------------------------------------------------------
# Task 2: Basic Data Analysis
# ---------------------------------------------------------

# Display summary statistics
print("===== STATISTICAL SUMMARY =====")
print(df.describe(), "\n")

# Example: Group by Region and compute average Sales
if 'Region' in df.columns and 'Sales' in df.columns:
    region_sales = df.groupby('Region')['Sales'].mean()
    print("===== AVERAGE SALES PER REGION =====")
    print(region_sales, "\n")

# Example: Group by Product and compute total Sales
if 'Product' in df.columns and 'Sales' in df.columns:
    product_sales = df.groupby('Product')['Sales'].sum()
    print("===== TOTAL SALES PER PRODUCT =====")
    print(product_sales, "\n")

# ---------------------------------------------------------
# Task 3: Data Visualization
# ---------------------------------------------------------

# 1️⃣ Line Chart — Sales Over Time
if 'Date' in df.columns:
    df['Date'] = pd.to_datetime(df['Date'])
    df.sort_values('Date', inplace=True)
    plt.figure(figsize=(10,5))
    plt.plot(df['Date'], df['Sales'], color='blue')
    plt.title('Sales Over Time')
    plt.xlabel('Date')
    plt.ylabel('Sales')
    plt.tight_layout()
    plt.show()

# 2️⃣ Bar Chart — Average Sales per Region
if 'Region' in df.columns:
    region_sales.plot(kind='bar', color='teal')
    plt.title('Average Sales per Region')
    plt.xlabel('Region')
    plt.ylabel('Average Sales')
    plt.tight_layout()
    plt.show()

# 3️⃣ Histogram — Distribution of Sales
plt.hist(df['Sales'], bins=10, color='skyblue', edgecolor='black')
plt.title('Distribution of Sales')
plt.xlabel('Sales Amount')
plt.ylabel('Frequency')
plt.tight_layout()
plt.show()

# 4️⃣ Scatter Plot — Sales vs Profit
if 'Profit' in df.columns:
    plt.scatter(df['Sales'], df['Profit'], color='orange')
    plt.title('Sales vs Profit')
    plt.xlabel('Sales')
    plt.ylabel('Profit')
    plt.tight_layout()
    plt.show()

# ---------------------------------------------------------
# Task 4: Findings and Observations
# ---------------------------------------------------------
print("===== FINDINGS =====")
print("1. Sales show periodic fluctuations over time (if Date column exists).")
print("2. Certain regions or products outperform others based on total/average sales.")
print("3. Most transactions fall within a moderate sales range.")
print("4. There’s a positive relationship between Sales and Profit where applicable.")
