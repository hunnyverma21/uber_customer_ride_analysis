#  Uber Customer & Ride Analysis — Power BI

##  Project Overview

This project presents an interactive **Uber Customer & Ride Analysis Dashboard** built using **Microsoft Power BI**. The dashboard analyzes ride performance, customer behavior, revenue, vehicle usage, payment methods, locations, and ride demand patterns.

The objective is to transform raw ride-level data into meaningful business insights that can help understand customer behavior, monitor operational performance, and identify opportunities to improve ride services and customer retention.

---

##  Business Objectives

* Analyze overall ride performance
* Track total, completed, and cancelled rides
* Monitor revenue and average fare
* Understand customer behavior and loyalty
* Compare new vs returning customers
* Identify top customers by rides and revenue
* Analyze vehicle type performance
* Understand payment method usage
* Identify peak ride hours and days
* Analyze pickup and drop-off locations
* Compare performance across cities
* Track revenue and ride trends over time

---

##  Dataset

The project uses a simulated Uber ride dataset containing **2,000 ride records** and **21 columns**.

### Key Fields

| Field             | Description                  |
| ----------------- | ---------------------------- |
| Ride_ID           | Unique ride identifier       |
| Customer_ID       | Unique customer identifier   |
| City              | City where the ride occurred |
| Ride_Date         | Date of the ride             |
| Ride_Time         | Time of the ride             |
| Pickup_Location   | Ride pickup location         |
| Drop_Location     | Ride destination             |
| Vehicle_Type      | Type of Uber vehicle         |
| Customer_Type     | New or Returning customer    |
| Ride_Status       | Completed or Cancelled       |
| Payment_Method    | Payment method used          |
| Ride_Distance_km  | Ride distance                |
| Ride_Duration_min | Ride duration                |
| Base_Fare         | Base ride fare               |
| Surge_Multiplier  | Surge pricing multiplier     |
| Fare_Amount       | Final ride fare              |
| Customer_Rating   | Customer rating              |

---

##  Tools & Technologies

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **Data Modeling**
* **Interactive Visualizations**
* **CSV**

---

#  Dashboard Pages

## 1️⃣ Executive Overview

Provides a high-level summary of Uber's ride and revenue performance.

### Key KPIs

* Total Rides
* Completed Rides
* Total Revenue
* Total Customers
* Average Fare
* Average Rating

### Visualizations

* Monthly Ride Trend
* Revenue by Vehicle Type
* Rides by City
* Ride Status
* City slicer

---

## 2️⃣ Customer Analysis

Analyzes customer behavior, loyalty, spending, and ride frequency.

### Key KPIs

* Total Customers
* Returning Customers
* New Customers
* Revenue per Customer
* Average Rating

### Visualizations

* New vs Returning Rides
* Top 10 Customers by Revenue
* Top 10 Customers by Rides
* Average Rating by City
* Revenue by Customer Type

---

## 3️⃣ Ride Analysis

Focuses on operational ride performance.

### Key KPIs

* Total Rides
* Completed Rides
* Cancelled Rides
* Cancellation Rate
* Average Distance

### Visualizations

* Ride Status by Vehicle Type
* Average Distance by Vehicle Type
* Average Ride Duration by Vehicle Type
* Rides by Payment Method
* Rides by Hour
* Rides by Day of Week

---

## 4️⃣ Location & Time Analysis

Analyzes where and when Uber rides occur.

### Key KPIs

* Total Rides
* Average Distance
* Average Ride Duration
* Total Revenue
* Cancellation Rate

### Visualizations

* Rides by Pickup Location
* Rides by Drop Location
* Monthly Revenue Trend
* Hourly Ride Demand
* Rides by Day of Week

---

#  DAX Measures

Several DAX measures were created to support the dashboard.

### Total Rides

```DAX
Total Rides =
COUNTROWS(Uber_Rides)
```

### Completed Rides

```DAX
Completed Rides =
CALCULATE(
    [Total Rides],
    Uber_Rides[Ride_Status] = "Completed"
)
```

### Cancelled Rides

```DAX
Cancelled Rides =
CALCULATE(
    [Total Rides],
    Uber_Rides[Ride_Status] = "Cancelled"
)
```

### Total Revenue

```DAX
Total Revenue =
CALCULATE(
    SUM(Uber_Rides[Fare_Amount]),
    Uber_Rides[Ride_Status] = "Completed"
)
```

### Total Customers

```DAX
Total Customers =
DISTINCTCOUNT(Uber_Rides[Customer_ID])
```

### Cancellation Rate

```DAX
Cancellation Rate =
DIVIDE(
    [Cancelled Rides],
    [Total Rides],
    0
)
```

### Revenue YoY %

```DAX
Revenue YoY % =
DIVIDE(
    [Total Revenue] - [Revenue PY],
    [Revenue PY],
    0
)
```

### Rides YoY %

```DAX
Rides YoY % =
DIVIDE(
    [Total Rides] - [Rides PY],
    [Rides PY],
    0
)
```

---

#  Data Model

A dedicated date table was created for time-based analysis.

```text
DimDate
   │
   │ 1 : *
   ▼
Uber_Rides
```

The `DimDate[Date]` column is related to `Uber_Rides[Ride_Date]`.

The `_Measures` table stores the project's DAX measures separately to keep the model organized.

---

#  Key Analytical Areas

The dashboard allows users to analyze:

### Customer Performance

* New vs returning customers
* Customer spending
* Customer ride frequency
* Customer ratings

### Ride Performance

* Completed vs cancelled rides
* Ride distance
* Ride duration
* Vehicle performance

### Revenue

* Total revenue
* Average fare
* Revenue by vehicle type
* Revenue by customer type

### Operations

* Peak hours
* Peak days
* Pickup locations
* Drop locations
* Payment methods

---

#  Interactive Features

The dashboard includes interactive filtering using slicers for:

* City
* Vehicle Type
* Year

Users can select different combinations of filters to dynamically analyze the data across dashboard pages.

---

#  Time Intelligence

The project uses DAX time-intelligence calculations to compare performance across periods.

Examples include:

* Previous Year Revenue
* Revenue YoY %
* Previous Year Rides
* Rides YoY %
* Previous Month Revenue
* Revenue MoM %

---

#  Business Insights

The dashboard can help identify:

* Which cities generate the highest ride demand
* Which vehicle types generate the most revenue
* The proportion of completed and cancelled rides
* When ride demand reaches peak levels
* Which payment methods are most commonly used
* Whether returning customers contribute more revenue
* Which locations experience higher ride demand
* How ride and revenue performance changes over time

---

---

#  Skills Demonstrated

This project demonstrates practical knowledge of:

* Data Cleaning
* Power Query
* Data Modeling
* DAX
* Time Intelligence
* KPI Development
* Interactive Dashboard Design
* Slicers
* Data Visualization
* Business Analytics
* Customer Analytics
* Revenue Analysis
* Operational Analytics
* Power BI Report Development

---

#  Project Type

**Portfolio Project — Data Analytics / Business Intelligence**

Built to demonstrate an end-to-end Power BI workflow:

```text
Raw Data
   ↓
Power Query
   ↓
Data Cleaning
   ↓
Data Model
   ↓
DAX Measures
   ↓
Interactive Visualizations
   ↓
Dashboard
   ↓
Business Insights
```

---

##  Conclusion

The Uber Customer & Ride Analysis dashboard converts ride-level transactional data into an interactive business intelligence solution. It provides a consolidated view of customer behavior, ride operations, revenue performance, vehicle usage, location patterns, and time-based demand.

The project demonstrates how **Power BI, Power Query, data modeling, and DAX** can be combined to create an analytical dashboard suitable for business decision-making and a professional data analytics portfolio.
