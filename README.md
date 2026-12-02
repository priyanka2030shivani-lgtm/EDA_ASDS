# EDA_ASDS
# 📊 Exploratory Data Analysis on Amazon Sales Dataset

<img width="795" height="415" alt="Screenshot 2026-12-02 234628" src="https://github.com/user-attachments/assets/3dc1653b-cb4f-4029-b7ab-8abc12734ac0" />


An exploratory data analysis (EDA) of Amazon sales data covering orders, customers, products, brands, categories, cities and revenue. The goal is to understand ordering patterns and revenue drivers, as groundwork for a model that estimates customer purchase amounts across products.

---

## 📁 Repository Structure

```
├── EDA _ASDS.ipynb     # Jupyter notebook with full analysis
├── images/             # Charts used in this README
└── README.md
```

## 🗂️ Dataset

- **Source:** [Amazon Sales Dataset on Kaggle](https://www.kaggle.com/datasets/rohiteng/amazon-sales-dataset)
- **Size:** 99,922 rows × 13 columns
- **Time span:** 2020 – 2024

| Column | Description |
|---|---|
| OrderID, OrderDate, OrderStatus | Order identifier, date and status |
| CustomerID, CustomerName | Customer details |
| ProductID, ProductName, Category, Brand | Product details |
| Quantity, UnitPrice | Units ordered and price per unit |
| City, State | Order location |

**Data quality checks**
- No missing values in any column
- No duplicate rows and no duplicate OrderIDs
- Quantity ranges 1–5 (mean ≈ 3.0); UnitPrice ranges 5–599.99 (mean ≈ 302.91)

## 🛠️ Tools & Libraries

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## 🔍 Analysis Performed

1. Dataset overview and data cleaning checks
2. Customer IDs per city
3. Orders per brand
4. Order status distribution
5. Top-selling products
6. Orders per category
7. Order trend over time
8. Revenue by product (`Revenue = Quantity × UnitPrice`)

## 📈 Visualizations & Findings

### Customer IDs per City
![Customer IDs per city]<img width="856" height="572" alt="image" src="https://github.com/user-attachments/assets/e3c3a03b-f7e3-45c7-aaf9-00eb1e559f79" />


All 20 cities have 200 unique customer names but roughly 4,600–4,900 unique Customer IDs each, so the same name appears under many IDs.

### Orders per Brand
![Orders per brand]<img width="1013" height="620" alt="image" src="https://github.com/user-attachments/assets/9a9a6cbb-f19b-4fc9-996e-0ddaccb805a2" />


ReadMore has the most orders, but all brands are close (roughly 9,800–10,200 orders each).

### Order Status Distribution
![Order status]<img width="685" height="542" alt="image" src="https://github.com/user-attachments/assets/36a1da7c-eb33-4382-b202-3e5ce03ab314" />


| Status | Share |
|---|---|
| Delivered | 74.6% |
| Shipped | 15.2% |
| Pending | 4.1% |
| Returned | 3.0% |
| Cancelled | 3.0% |

### Top 10 Products by Order Count
![Top products]<img width="842" height="610" alt="image" src="https://github.com/user-attachments/assets/574858d3-50ae-4954-b143-fa06a8d5d267" />


Product `P00019` is the most frequently ordered, though the top 10 are very close.

### Orders per Category
![Category orders]<img width="833" height="617" alt="image" src="https://github.com/user-attachments/assets/1412b7cc-eb70-4094-9050-04f96da2ae8b" />


Orders are spread almost evenly across Books, Clothing, Electronics, Home & Kitchen, Sports & Outdoors and Toys & Games.

### Orders Over Time
![Orders over time]<img width="793" height="621" alt="image" src="https://github.com/user-attachments/assets/d9fc8857-314f-488f-a056-45d6b68a1277" />


Daily orders stay in a stable range of about 40–70, with no strong long-term growth or decline.

### Top 10 Products by Revenue
![Top revenue products]<img width="1040" height="631" alt="image" src="https://github.com/user-attachments/assets/d26225e4-22ff-43d1-a20e-a9d7a712cfdd" />


Memory Card 128GB generates the highest revenue (~1.9M), followed closely by LED Desk Lamp and Electric Kettle.

## 💡 Key Takeaways

- The dataset is clean: no nulls and no duplicates.
- Orders, brands, categories and revenue are distributed fairly evenly, with no single dominant product or brand.
- About 75% of orders are delivered, and cancellations and returns are each about 3%.
- Order volume is steady from 2020 to 2024.

## 🚀 How to Run


git clone https://github.com/priyanka2030shivani-lgtm/EDA_ASDS.git
cd EDA_ASDS
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook "EDA _ASDS.ipynb"


Download the CSV from Kaggle and update the file path in the notebook's `pd.read_csv(...)` cell.

## 🔮 Future Work

- Revenue analysis by category, state and month
- Exclude cancelled and returned orders from revenue
- Correlation analysis and outlier detection
- Build a model to estimate customer purchase amounts for personalized offers and targeted marketing

## 👤 Author

**Priyanka** · [GitHub](https://github.com/priyanka2030shivani-lgtm)

