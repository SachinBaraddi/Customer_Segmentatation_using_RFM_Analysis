Project Overview
This project performs RFM (Recency, Frequency, Monetary) analysis on e-commerce transaction data to segment customers into distinct groups for targeted marketing strategies.
Dataset

Source: E-commerce transaction data
Size: 541,909 transactions
Date Range: December 1, 2010 - December 9, 2011
Customers: 4,339 unique customers

Analysis Workflow
1. Data Preprocessing

Removed cancelled orders (starting with 'C')
Converted InvoiceDate to datetime format
Calculated TotalAmount for each transaction
Final dataset: 532,621 valid transactions

2. RFM Metrics Calculation

Recency: Days since last purchase
Frequency: Number of purchases
Monetary: Total amount spent

3. RFM Scoring

Customers scored 1-4 on each metric
Higher scores indicate better customer value
Combined RFM scores created for segmentation

4. Customer Segmentation
Used K-Means clustering (k=4) to identify distinct customer groups:
Segment Profiles:

Best Customers (25.9%)

Recency: 14.7 days
Frequency: 10.4 purchases
Monetary: $5,755.58
Strategy: VIP programs, exclusive benefits


Loyal Customers (23.0%)

Recency: 97 days
Frequency: 3.7 purchases
Monetary: $1,647.26
Strategy: Tiered loyalty programs, upselling


At Risk Customers (18.6%)

Recency: 23.8 days
Frequency: 1.8 purchases
Monetary: $412.85
Strategy: Re-engagement campaigns, special offers


Lost Customers (32.6%)

Recency: 190.3 days
Frequency: 1.2 purchases
Monetary: $331.77
Strategy: Win-back campaigns, surveys



Key Visualizations

Distribution of RFM scores
Customer segment sizes
Recency vs Frequency scatter plot
3D cluster visualization
Correlation heatmap

Marketing Recommendations
Best Customers

Implement VIP loyalty programs
Offer exclusive early access to products
Provide personalized premium services

Loyal Customers

Introduce tiered loyalty programs
Bundle deals on frequently purchased items
Personalized email campaigns

At Risk Customers

Targeted re-engagement emails
Win-back campaigns with special discounts
Educational content about products
Free shipping incentives

Lost Customers

Conduct feedback surveys
Significant promotional offers
"We Miss You" campaigns
Highlight new products/improvements
Referral incentives

Technologies Used

Python 3.x
Libraries:

pandas: Data manipulation
numpy: Numerical operations
matplotlib: Visualization
seaborn: Statistical plotting
scikit-learn: K-Means clustering



Files

customer_segmentation.ipynb: Main analysis notebook
data.csv: Transaction data (541,909 records)

Installation and Usage:
# Clone repository
git clone [repository-url]

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# Run analysis
jupyter notebook customer_segmentation.ipynb
