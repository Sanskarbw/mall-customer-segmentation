# Online Retail Customer Segmentation using Machine Learning

A complete customer analytics and segmentation project built on the UCI Online Retail dataset. This project transforms raw transaction-level data into meaningful customer behavior profiles and applies unsupervised machine learning techniques to identify distinct customer segments for targeted business strategies.

---

## Overview

Customer segmentation is one of the most valuable applications of data science in retail and e-commerce. By analyzing purchasing behavior, businesses can better understand their customers, improve retention, increase revenue, and create personalized marketing campaigns.

This project develops an end-to-end machine learning pipeline that:

* Cleans and validates raw retail transaction data
* Engineers customer-level behavioral features
* Applies robust preprocessing techniques
* Reduces dimensionality using PCA
* Discovers customer groups through K-Means clustering
* Visualizes and interprets customer segments for business decision-making

---

## Business Problem

Retail businesses often struggle to answer critical questions such as:

* Which customers generate the highest revenue?
* Who is likely to stop purchasing soon?
* Which customers frequently return products?
* What purchasing patterns differentiate customer groups?
* How can marketing campaigns be personalized for maximum impact?

This project addresses these challenges through data-driven customer segmentation.

---

## Dataset Information

**Dataset:** UCI Online Retail Dataset

**Description:** Transactional data from a UK-based online retail company.

### Dataset Statistics

* 541,909 transaction records
* 4,338 unique customers
* One year of purchase history
* Product-level invoice transactions
* Includes returns, quantities, pricing, and customer information

### Key Attributes

| Feature     | Description               |
| ----------- | ------------------------- |
| InvoiceNo   | Unique invoice identifier |
| StockCode   | Product identifier        |
| Description | Product description       |
| Quantity    | Number of items purchased |
| InvoiceDate | Transaction timestamp     |
| UnitPrice   | Product price             |
| CustomerID  | Customer identifier       |
| Country     | Customer location         |

---

## Project Workflow

### 1. Data Cleaning

* Removed missing customer IDs
* Filtered invalid transactions
* Handled cancelled orders and returns
* Validated transaction records

### 2. Customer Feature Engineering

Transaction-level data was aggregated into customer-level behavioral metrics including:

#### RFM-Based Features

* Recency
* Frequency
* Monetary Value

#### Advanced Behavioral Features

* Average Basket Value
* Average Invoice Size
* Purchase Consistency
* Return Rate
* Product Diversity
* Customer Lifetime
* Purchase Velocity
* Revenue per Transaction

### 3. Data Preprocessing

* Outlier treatment
* Log transformations
* RobustScaler normalization
* Feature correlation analysis

### 4. Dimensionality Reduction

Principal Component Analysis (PCA) was applied to:

* Reduce feature dimensionality
* Remove noise
* Improve clustering performance
* Enable cluster visualization

### 5. Customer Segmentation

K-Means clustering was used to identify customer groups.

Model selection included:

* Elbow Method
* Silhouette Score Analysis
* Cluster Stability Evaluation

### 6. Business Interpretation

Each cluster was analyzed to identify:

* High-value customers
* Loyal repeat buyers
* Occasional shoppers
* At-risk customers
* Low-engagement customers

---

## Technologies Used

### Programming & Analysis

* Python
* Pandas
* NumPy

### Machine Learning

* Scikit-Learn
* PCA
* K-Means Clustering

### Visualization

* Matplotlib
* Seaborn

### Development Environment

* Jupyter Notebook

---

## Repository Structure

```text
online-retail-customer-segmentation/
│
├── data/
│   └── Online_Retail.csv
│
├── notebook/
│   └── online_retail_customer_segmentation.ipynb
│
├── outputs/
│   ├── customer_segmentation_output.csv
│   ├── pca_clusters.png
│   ├── silhouette_analysis.png
│   ├── silhouette_scores.png
│   ├── cluster_boxplots.png
│   ├── cluster_radar.png
│   ├── segment_overview.png
│   ├── rfm_distributions.png
│   ├── monthly_revenue_trend.png
│   ├── feature_correlation_heatmap.png
│   ├── pca_loadings.png
│   ├── log_transform_effect.png
│   └── distributions_after_clipping.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Key Visualizations

The project generates several analytical and business-focused visualizations:

### Customer Segmentation

* PCA Cluster Visualization
* Silhouette Analysis
* Cluster Distribution Analysis
* Cluster Comparison Boxplots

### Customer Behavior Analysis

* RFM Distributions
* Revenue Trends
* Feature Correlation Heatmaps
* Segment Overview Dashboards

### Feature Engineering Insights

* Log Transformation Effects
* PCA Component Loadings
* Outlier Distribution Analysis

---

## Results

The final clustering model successfully grouped customers into distinct behavioral segments that can support:

* Customer Retention Programs
* Personalized Marketing Campaigns
* Loyalty Program Design
* Revenue Optimization Strategies
* Customer Lifetime Value Analysis
* High-Value Customer Identification

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Sanskarbw/online-retail-customer-segmentation.git
cd online-retail-customer-segmentation
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

```bash
jupyter notebook notebook/online_retail_customer_segmentation.ipynb
```

---

## Future Improvements

Potential enhancements include:

* Hierarchical Clustering
* DBSCAN-Based Segmentation
* Customer Lifetime Value Prediction
* Churn Prediction Modeling
* Real-Time Customer Segmentation
* Interactive Dashboards using Streamlit or Power BI

---

## Author

**Sanskar Bhardwaj**

Data Science | Machine Learning | Artificial Intelligence

GitHub: https://github.com/Sanskarbw

Passionate about building machine learning solutions that transform data into actionable business insights.
