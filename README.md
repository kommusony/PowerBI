# 🏨 Hotel Reservation Operations Analytics | Power BI Project

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-blue)
![DAX](https://img.shields.io/badge/DAX-KPI%20Measures-orange)
![Data Analytics](https://img.shields.io/badge/Domain-Hospitality%20Analytics-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

The **Hotel Reservation Operations Analytics** project focuses on analyzing hotel booking and stay data using Microsoft Power BI.

The objective is to transform raw hotel reservation data into meaningful business insights through interactive dashboards and visualizations.

This project analyzes booking trends, guest behaviour, revenue, stay performance, room utilization, staff performance, booking channels, cancellations, and no-shows across different hotels.

Using Power Query, data modelling, DAX measures, KPI cards, charts, and interactive slicers, the dashboard provides a comprehensive view of hotel operations and supports data-driven decision-making.

## 🎯 Project Objectives

- Analyze hotel booking trends and reservation demand.
- Understand guest booking behaviour and preferences.
- Monitor total bookings and revenue performance.
- Analyze average booking value and length of stay.
- Evaluate cancellation rates and no-show patterns.
- Understand room utilization and room-type demand.
- Compare staff activity and operational performance.
- Analyze service requests and booking-related problems.
- Build interactive dashboards for business analysis.
- Provide actionable recommendations for improving hotel operations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPI creation |
| Data Modelling | Connecting related hotel datasets |
| Excel / CSV | Source data handling |
| GitHub | Project version control and documentation |

## 🗄️ Data Model and Business Entities

The report analyzes information from the following hotel reservation entities:

| Entity | Description |
|---|---|
| Guests | Guest information, guest type, city, and preferences |
| Hotels | Hotel names and locations |
| Bookings | Reservation details, booking dates, booking channels, and booking amounts |
| Stays | Stay status, nights stayed, service requests, and staff assignments |
| Rooms | Room types and room-related information |
| Staff | Staff information and department details |
| Measure | Centralized DAX measures used in dashboard KPIs |

These entities support analysis across hotel bookings, guest behaviour, room performance, and stay operations.

## ⚙️ Data Preparation and Transformation

The project includes data preparation activities to make the hotel reservation data suitable for analysis.

Key preparation areas include:

- Handling missing values.
- Identifying duplicate records.
- Addressing inconsistent data values.
- Preparing booking, guest, room, hotel, and staff information.
- Organizing related datasets for data modelling.
- Establishing relationships to support cross-table analysis.

## 📊 Dashboard Pages and Visualizations

The Power BI report contains 13 pages.

### 1. Title
Introduces the Hotel Reservation Operations Analytics project.

### 2. About Me
Provides the project author's introduction.

### 3. Objective of the Project
Explains the purpose of the analysis and the business areas covered by the dashboard.

### 4. Booking Demand Dashboard

Analyzes hotel reservation demand and booking trends.

**Key KPIs:**
- Total Revenue
- Total Bookings
- Average Booking Value
- Total Nights

**Visualizations:**
- Booking Trend Over Time
- Bookings by Hotel
- Bookings by Channel
- Revenue by Hotel

**Interactive filters:**
- City
- Booking Year
- Room Type
- Booking Channel

### 5. Guest Behaviour

Analyzes guest booking patterns and differences between individual and corporate guests.

**Key analysis:**
- Bookings by Guest Type
- Revenue by Guest
- Average Booking Value
- Bookings by City
- Average Booking Value by Guest Type
- Revenue and Booking Comparison by Guest Type and City

**Interactive filter:** City.

### 6. Stay Performance

Analyzes stay outcomes and guest duration across hotels.

**Key KPIs:**
- Cancellation Rate
- Average Length of Stay
- Total Nights Stayed

**Visualizations:**
- Stay Status Distribution
- Stay Status by Hotel
- Average Nights Stayed by Status
- Cancellation Rate by Hotel

### 7. Understand Staff and Room Performance

Focuses on staff activity and room-type usage.

**Key analysis:**
- Bookings by Staff
- Staff Activity by Staff ID
- Room Usage by Room Type
- Booking Distribution by Hotel
- Stay Status Distribution

**Interactive filter:** Staff Department.

### 8. Booking and Stay Problems

Highlights operational issues related to bookings and guest stays.

**Key KPIs:**
- Cancellation Rate
- Service Requests
- Total Bookings

**Visualizations:**
- Service Requests by Hotel
- Service Requests Over Time
- Stay Status Distribution
- Stay Status by Hotel
- Service Request Analysis
- Service Request Funnel

### 9. Executive Summary

Provides an overall view of hotel business performance.

**Key KPIs:**
- Total Bookings
- Total Revenue
- Average Booking Value
- Average Length of Stay
- Cancellation Rate

**Visualizations:**
- Revenue Trend Over Time
- Bookings Trend Over Time
- Revenue by Hotel
- Booking Status Distribution
- Bookings by Channel

**Interactive filters:**
- Hotel Name
- Guest Type

### 10. Key Insights

Summarizes the important findings from the analysis:

- Booking demand varies across hotels.
- Booking channels represent different sources of reservation demand.
- Individual and corporate guests show differences in booking activity and value.
- Booking patterns change over time.
- Stay outcomes include Checked-out, No-show, Cancelled, and In-progress.
- Stay duration provides insights into room usage.
- Staff activity can be compared based on stays handled.
- Room usage varies across room types and hotels.
- Cancellations and no-shows highlight operational issues.
- Service requests provide an additional indicator of operational workload.

### 11. Challenges

The project addresses several analytical challenges:

- **Data Quality:** Handling missing, duplicate, and inconsistent values.
- **Data Integration:** Combining booking, guest, room, staff, and stay information.
- **KPI Calculation:** Creating accurate DAX measures.
- **Booking and Stay Analysis:** Understanding booking patterns, cancellations, and no-shows.
- **Dashboard Design:** Presenting operational data through clear and interactive visuals.

### 12. Recommendations

The dashboard provides recommendations for improving hotel operations:

- Monitor booking trends regularly.
- Analyze cancellation and no-show patterns.
- Improve room allocation and utilization.
- Align staff availability with booking demand.
- Monitor booking channels and their performance.
- Improve guest experience using guest behaviour insights.
- Track important operational KPIs continuously.

### 13. Conclusion

Summarizes how Power BI dashboards transform hotel reservation data into meaningful business insights and support better operational planning and decision-making.

## 📈 Key Performance Indicators (KPIs)

The report includes the following important measures:

| KPI | Business Purpose |
|---|---|
| Total Bookings | Measures reservation volume |
| Total Revenue | Tracks booking revenue |
| Average Booking Value | Measures average booking amount |
| Total Nights | Tracks total nights associated with bookings |
| Cancellation Rate | Monitors booking cancellations |
| Average Length of Stay | Measures average guest stay duration |
| Service Requests | Tracks guest service requirements |

## 📉 DAX Measures

The report uses a centralized `Measure` entity for its principal KPI calculations.

Verified measure names include:

- `Total Revenue`
- `Total Bookings`
- `Average Booking Value`
- `Total Nights`
- `Cancellation Rate`
- `Average Length of Stay`

These measures are used across KPI cards and charts to analyze booking, revenue, and stay performance.

## 🎛️ Interactive Dashboard Features

The report includes interactive slicers and visualizations to explore hotel performance from different perspectives.

Users can filter and compare data using:

- City
- Booking Year
- Room Type
- Booking Channel
- Hotel Name
- Guest Type
- Staff Department

This helps users explore specific business segments and understand performance differences.

## 🔄 Project Workflow

1. Understand the hotel reservation business requirements.
2. Explore the source datasets.
3. Prepare and clean the data using Power Query.
4. Organize the hotel-related entities.
5. Establish relationships in the data model.
6. Create DAX measures for business KPIs.
7. Develop interactive dashboards and visualizations.
8. Analyze booking demand and guest behaviour.
9. Evaluate stay, room, and staff performance.
10. Identify operational challenges and business insights.
11. Provide recommendations based on the analysis.

## 📁 Repository Structure

```text
PowerBI/
│
├── POWER BI PROJECT WORK6395e3ea-08a0-4b50-bc81-60f19c99f214.pbix
│
└── README.md
```

## 🚀 How to Run the Project

### Prerequisites

- Microsoft Power BI Desktop
- The project `.pbix` file

### 1. Clone the Repository

```bash
git clone https://github.com/kommusony/PowerBI.git
```

### 2. Navigate to the Project Folder

```bash
cd PowerBI
```

### 3. Open the Power BI File

Open:

`POWER BI PROJECT WORK6395e3ea-08a0-4b50-bc81-60f19c99f214.pbix`

using Microsoft Power BI Desktop.

### 4. Explore the Dashboard

Navigate through the report pages and interact with the slicers, KPI cards, and charts to explore hotel reservation performance.

**Note:** If the report's original source data is not available on your computer, Power BI may require the original data source or updated source paths to refresh the report.

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing interactive dashboards using Power BI.
- Cleaning and transforming data using Power Query.
- Understanding data modelling and relationships.
- Creating DAX measures and business KPIs.
- Designing effective data visualizations.
- Analyzing hotel booking and revenue trends.
- Understanding guest behaviour and reservation patterns.
- Monitoring cancellations, no-shows, and stay performance.
- Analyzing room and staff operations.
- Converting business requirements into analytical dashboards.

## 🔮 Future Enhancements

- Add more advanced DAX calculations.
- Develop deeper room occupancy and utilization analysis.
- Introduce additional time-based comparisons.
- Improve dashboard navigation and user experience.
- Integrate refreshed or real-time hotel reservation data.
- Add more detailed revenue and operational performance analysis.

## 👩‍💻 Author

**Sony Kommu**

Artificial Intelligence and Machine Learning | Data Analytics | Power BI | SQL

- GitHub: https://github.com/kommusony
- LinkedIn: https://www.linkedin.com/in/kommu-sony-b02544335/

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**
