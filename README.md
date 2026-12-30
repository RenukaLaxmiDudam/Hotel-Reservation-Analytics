# Hotel-Reservation-Analytics
# 🏨 Hotel Reservation Analytics Dashboard
### Power BI Data Analytics Project

**Developed by:** Dudam Renuka Laxmi  
**Project Title:** Hotel Reservation Analysis  
**Technology:** Microsoft Power BI  
**Domain:** Hospitality & Data Analytics  
**Project Type:** Individual Project  

---

## 📌 1. Project Overview

Hotel Reservation Analytics is an interactive business intelligence project developed using Microsoft Power BI to analyze hotel bookings, guest behaviour, stay performance, room utilization and staff performance.

The main objective of this project is to transform hotel reservation data into meaningful business insights using data cleaning, data transformation, data modelling, DAX calculations and interactive visualizations.

The dashboard helps hotel management understand booking trends, monitor cancellations, analyze guest preferences and identify operational problems to support better business decisions.

## 🎯 2. Project Objectives

- Analyze overall hotel booking performance.
- Identify booking and cancellation trends.
- Understand guest behaviour and preferences.
- Monitor hotel stay performance.
- Analyze room availability and utilization.
- Evaluate staff performance.
- Identify operational issues and potential improvements.
- Support data-driven business decisions.

## 🛠️ 3. Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| CSV | Dataset storage |
| Data Modelling | Establishing table relationships |
| Microsoft Excel | Data inspection |

## 📂 4. Project Structure

```text
Hotel_Reservation_Analytics/
│
├── 01_Raw_Datasets/
│   ├── bookings.csv
│   ├── stays.csv
│   ├── guests.csv
│   ├── hotels.csv
│   ├── rooms.csv
│   └── staff.csv
│
├── 02_Cleaned_Datasets/
│   ├── bookings_clean.csv
│   ├── stays_clean.csv
│   ├── guests_clean.csv
│   ├── hotels_clean.csv
│   ├── rooms_clean.csv
│   └── staff_clean.csv
│
├── 03_Power_Query/
│   └── Power Query scripts
│
├── 04_DAX_Formulas/
│   ├── Date_Table.dax
│   ├── Measures.dax
│   └── DAX_Library.md
│
├── 05_Data_Model/
│   └── Data_Model.md
│
├── 06_Dashboard_Design/
│   ├── Design.md
│   └── theme.json
│
├── 07_Project_Documentation/
│   ├── Project_Report.pdf
│   ├── KPI_Validation.md
│   └── Viva_Questions.docx
│
├── 08_Presentation/
│   └── Hotel_Analytics.pptx
│
├── 09_Screenshots/
│
└── 10_Final_PowerBI/
    ├── Hotel_Reservation_Analytics.pbix
    └── Hotel_Reservation_Analytics.pbip
```

## 📊 5. Dataset Description

The project uses six datasets.

| Dataset | Number of Records |
|---|---:|
| Bookings | 2,800 |
| Stays | 3,200 |
| Guests | 350 |
| Hotels | 25 |
| Rooms | 600 |
| Staff | 70 |

### Dataset Details

- **Bookings:** Contains reservation information, booking dates, booking channels, requested room types and booking amounts.
- **Stays:** Contains check-in and check-out dates, stay status, duration and service requests.
- **Guests:** Contains guest information, preferences and loyalty details.
- **Hotels:** Contains hotel details, locations and star ratings.
- **Rooms:** Contains room types, occupancy capacity and pricing.
- **Staff:** Contains employee details, departments, ratings and employment status.

## 🧹 6. Data Cleaning and Transformation

Data cleaning and transformation were performed using Power Query.

Major activities include:

- Handling missing and inconsistent values.
- Removing duplicate records where applicable.
- Correcting data types.
- Cleaning and standardizing columns.
- Creating calculated and derived columns.
- Combining relevant information from datasets.
- Preparing data for analysis.

## 🔗 7. Data Modelling

The project uses a relational data model with seven tables and eight relationships, including a date table.

The model connects bookings, stays, guests, hotels, rooms and staff to support meaningful analysis.

A single-direction filtering approach is used for the documented relationships.

## 📐 8. DAX Measures and KPIs

A library of 32 documented DAX measures is included.

Important KPIs include:

- Total Bookings
- Completed Bookings
- Cancelled Bookings
- Cancellation Rate
- Average Nights Booked
- Total Booking Value
- Completed Booking Value
- Average Booking Value
- Total Guests
- Returning Guests
- New Guests
- Total Stays
- Completed Stays
- Average Nights Stayed
- Service Requests
- Total Rooms
- Active Rooms
- Total Staff
- Active Staff
- Average Staff Rating

## 📈 9. Dashboard Pages

The project is designed with six analytical pages.

### 1. Executive Summary
Provides an overview of important hotel reservation KPIs and overall business performance.

### 2. Booking Demand
Analyzes booking trends, booking channels, booking outcomes and reservation demand.

### 3. Guest Behaviour
Examines guest preferences, guest types, loyalty tiers and returning guest patterns.

### 4. Stay Performance
Analyzes completed stays, cancelled stays, duration and service requests.

### 5. Staff and Rooms
Provides insights into room availability, room performance and staff performance.

### 6. Booking and Stay Problems
Highlights operational issues such as room overlaps, stale stay statuses, inactive rooms and booking inconsistencies.

## 💡 10. Business Insights and Recommendations

The analysis is intended to help hotel management:

- Monitor cancellation rates and identify reasons behind booking losses.
- Improve room allocation and prevent overlapping reservations.
- Improve guest satisfaction through service request analysis.
- Encourage returning guests through loyalty programs.
- Monitor room availability and inactive inventory.
- Improve staff performance through regular monitoring.
- Identify differences between booked nights and actual stay durations.

## 🚀 11. How to Open the Project

1. Download or clone the project repository.
2. Extract the project folder.
3. Open Microsoft Power BI Desktop.
4. Open `10_Final_PowerBI/Hotel_Reservation_Analytics.pbix`.
5. Click **Home → Refresh**.
6. Wait for the data refresh to complete.
7. Explore the dashboard pages and interactive filters.

If using the PBIP file, follow the instructions in the project README and configure the data path before opening it.

## ⚠️ 12. Project Limitations

- Payment and refund information is not available.
- Booking status is derived from stay information.
- August 2026 contains partial-period data.
- Staff records do not contain a hotel-level mapping.
- Booking value represents the recorded booking amount, not confirmed collected revenue.

## 🔮 13. Future Enhancements

- Integrate real-time hotel reservation data.
- Add revenue and profitability analysis using payment information.
- Develop hotel occupancy forecasting.
- Add predictive cancellation analysis using Machine Learning.
- Implement advanced guest segmentation.
- Integrate customer satisfaction and feedback analysis.

## 👩‍💻 14. Author

**Dudam Renuka Laxmi**

B.Tech – Computer Science and Engineering (AI & ML)

Interested in Data Analytics, Artificial Intelligence and Machine Learning.

---

⭐ **If you find this project useful, feel free to explore and learn from it!**
