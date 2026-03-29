# MSCS_634_Lab_6: Association Rule Mining using Apriori and FP-Growth

## Lab Purpose
The purpose of this lab is to understand and apply association rule mining techniques to transactional data. The lab focuses on identifying patterns and relationships between items using Apriori and FP-Growth algorithms. It also emphasizes data preprocessing, visualization, and interpretation of results to gain meaningful insights from real-world datasets.

---

## Brief Description
In this lab, a transactional retail dataset is analyzed to discover hidden patterns in customer purchasing behavior. The data is cleaned, transformed into a basket format, and then processed using Apriori and FP-Growth algorithms to generate frequent itemsets and association rules. Visualizations such as bar plots and heatmaps are used to better understand item frequency and co-occurrence. The results help demonstrate how association rule mining can be applied in real-world scenarios like recommendation systems and market basket analysis.

---

## Objectives
- Understand the concept of association rule mining  
- Preprocess transactional datasets for analysis  
- Implement Apriori and FP-Growth algorithms  
- Generate frequent itemsets and association rules  
- Visualize item frequency and co-occurrence patterns  
- Compare the performance of Apriori and FP-Growth  

---

## Dataset Description
The dataset used in this project is a transactional retail dataset containing:

- **InvoiceNo** → Transaction ID  
- **StockCode** → Product code  
- **Description** → Product name  
- **Quantity** → Number of items purchased  
- **InvoiceDate** → Date of transaction  
- **CustomerID** → Customer identifier  
- **Country** → Customer location  

## Data Adjustment
Initially, the dataset contained only one item per transaction, which prevented association rule mining. To address this issue, multiple rows were grouped into a single transaction to simulate real-world market basket scenarios.

---

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- mlxtend  

---

## Methodology

### 1. Data Loading
The dataset is loaded into a pandas DataFrame and inspected.

### 2. Data Cleaning
- Removed missing values  
- Removed duplicate rows  
- Selected relevant columns  

### 3. Data Transformation
Converted dataset into **basket format**:
- Rows → Transactions  
- Columns → Items  
- Values → 0/1 (absence/presence)  

### 4. Data Visualization
- Bar plots → Most frequent items  
- Heatmaps → Item co-occurrence  

### 5. Apriori Algorithm
- Identifies frequent itemsets  
- Uses support threshold  

### 6. Association Rules
Generated using:
- Support  
- Confidence  
- Lift  

### 7. FP-Growth Algorithm
- Faster alternative to Apriori  
- Efficient for large datasets  

### 8. Rule Visualization
Scatter plot:
- X-axis → Support  
- Y-axis → Confidence  
- Color/Size → Lift  

### 9. Comparison
Compared:
- Number of itemsets  
- Number of rules  
- Efficiency  

---

## Results and Findings
- Identified frequently purchased items  
- Discovered item relationships  
- Generated meaningful association rules  
- FP-Growth showed better efficiency  

---

## Challenges Faced
- Dataset initially had one item per transaction  
- Required restructuring for proper analysis  
- Needed tuning of support and confidence thresholds  

---

## Key Insights
- Items frequently purchased together can be identified  
- Strong rules help in recommendation systems  
- Visualization improves interpretability  
- FP-Growth is more scalable than Apriori  

---

## Real-World Applications
- Product recommendation systems  
- Retail analytics  
- Cross-selling strategies  
- Customer behavior analysis  
- Inventory optimization  
- Market basket analysis