# 🍽️ Zomato Restaurant & Orders Analytics Dashboard

An interactive **Power BI** dashboard that analyses restaurant performance, order trends, and delivery efficiency using Zomato restaurant and order data.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Type](https://img.shields.io/badge/Type-Mini%20Project-blue)

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Dataset & Data Model](#-dataset--data-model)
4. [Dashboard Structure](#-dashboard-structure)
5. [Key Metrics (DAX Measures)](#-key-metrics-dax-measures)
6. [Key Insights](#-key-insights)
7. [Tools & Technologies](#-tools--technologies)
8. [How to Use](#-how-to-use)
9. [Project Structure](#-project-structure)
10. [Future Enhancements](#-future-enhancements)
11. [Author](#-author)

---

## 📖 Project Overview

Food-delivery platforms generate large volumes of data on restaurants, customers, and orders. This project transforms that raw data into an interactive, easy-to-read dashboard that helps stakeholders understand:

- **Where** orders and restaurants are concentrated (city / area level)
- **Which** restaurants drive the most revenue
- **How** sales change over time
- **Whether** restaurant ratings relate to delivery speed

The report contains **two pages** built on a relational data model of two tables: restaurants and orders.

---

## 🎯 Objectives

- Build a clean, interactive dashboard for Zomato restaurant and order data
- Identify top-performing restaurants and high-demand cities and areas
- Track sales trends over time
- Analyse the relationship between customer ratings and delivery time
- Provide slicers so users can filter by city, area, price range, and date

---

## 🗂️ Dataset & Data Model

The data model is made up of two related tables:

| Table | Description | Key Fields Used |
|-------|-------------|-----------------|
| **Zomato_Restaurants – updated** | Restaurant master data | `restaurant_name`, `city`, `area`, `price_range`, `avg_rating`, `total_ratings` |
| **Zomato_Orders – updated** | Transactional order data | `order_date`, order value, delivery time |

The tables are linked through the restaurant relationship, which lets order metrics be sliced by restaurant attributes such as city, area, and price range.

> 📝 *Add the data source (e.g., Kaggle link or internal source), number of rows, and date range here.*

---

## 📊 Dashboard Structure

### Page 1 – Zomato Dashboard (Overview)

| Visual | Type | Purpose |
|--------|------|---------|
| Total Orders in Each City | Pie chart | Share of orders by city |
| Restaurant Count by City | Bar chart | Restaurant presence per city |
| Top 5 Restaurants by Total Sales | Column chart | Highest revenue restaurants |
| Total Sales by Order Date | Line chart | Sales trend over time |
| **Slicers** | City, Price Range, Order Date | Interactive filtering |

### Page 2 – Detailed Analysis

| Visual | Type | Purpose |
|--------|------|---------|
| Restaurant-wise Sales Performance | Table | Total Sales, Total Orders, and Average Order Value per restaurant |
| Order Density by City | Matrix | Order volume per city |
| Total Order Value by Area | Treemap | Revenue contribution of each area |
| Restaurant Rating vs Delivery Time | Scatter chart | Rating (X) vs average delivery time (Y), sized by total ratings |
| **Slicers** | Area, Order Date | Drill-down filtering |

---

## 🧮 Key Metrics (DAX Measures)

| Measure | Description |
|---------|-------------|
| `Total Sales` | Total order value across the filtered orders |
| `total orders` | Number of orders placed |
| `Average Order Value` | Total Sales ÷ Total Orders |
| `Average Delivery Time` | Mean delivery time of orders |
| `Restaurant Count` | Number of distinct restaurants |

> 📝 *Paste the exact DAX formulas from your model here for full documentation.*

---

## 💡 Key Insights

> 📝 *Replace the placeholders below with the findings from your dashboard.*

- **Top city by orders:** _<city name, % share>_
- **Top-performing restaurants:** _<names and sales figures>_
- **Highest-revenue area:** _<area name>_
- **Sales trend:** _<peak and low periods>_
- **Rating vs delivery time:** _<observed relationship>_

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**: report design and visualisation
- **DAX**: calculated measures
- **Data Modelling**: relationships between restaurant and order tables
- **Power Query**: data cleaning and transformation *(the `-updated` tables indicate cleaned data)*

---

## 🚀 How to Use

1. **Download or clone** this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open `zomato_mini_project.pbix`.
4. Use the slicers (City, Area, Price Range, Order Date) to explore the data.
5. Switch between the two report pages using the tabs at the bottom.

---

## 📁 Project Structure

```
├── zomato_mini_project.pbix   # Power BI report file
├── README.md                  # Project documentation
└── screenshots/               # (Recommended) dashboard screenshots
```

---

## 🔮 Future Enhancements

- Add customer-level analysis (repeat customers, retention)
- Include cuisine-wise and category-wise performance
- Add year-over-year and month-over-month comparisons
- Introduce forecasting for sales trends
- Publish to Power BI Service with scheduled refresh

---

## 👤 Author

**Your Name**
📧 your.email@example.com
🔗 [LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

---

⭐ *If you found this project useful, consider giving it a star!*
