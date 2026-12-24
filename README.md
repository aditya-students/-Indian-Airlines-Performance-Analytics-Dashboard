# ✈️ Indian Airlines Performance Analytics Dashboard

### An Interactive Power BI Dashboard for Airline Performance, Passenger Analytics, Operational Efficiency & Business Intelligence

---

## 📌 Project Overview

The **Indian Airlines Performance Analytics Dashboard** is an end-to-end Business Intelligence project developed using **Microsoft Power BI** to analyze and compare the operational and business performance of major Indian airlines.

The project focuses on transforming raw flight data into meaningful business insights through interactive visualizations, DAX calculations, data modeling, and dynamic filtering.

The dashboard provides a consolidated view of five major Indian airlines:

- Air India
- Akasa Air
- IndiGo
- SpiceJet
- Star Air

It enables users to explore passenger traffic, customer satisfaction, aircraft capacity, fuel efficiency, carbon emissions, average flight duration, and estimated profit contribution.

Rather than simply presenting charts, this project emphasizes **business storytelling and data-driven decision-making**, helping identify performance trends, operational inefficiencies, and opportunities for improvement.

---

## 🎯 Project Objectives

- Analyze and compare the performance of major Indian airlines.
- Understand passenger traffic distribution and demand patterns.
- Evaluate customer satisfaction through airline ratings.
- Monitor aircraft seat capacity and operational efficiency.
- Calculate fuel consumption efficiency and CO₂ emissions per passenger.
- Analyze monthly passenger trends and identify demand fluctuations.
- Compare estimated profit contributions across airlines.
- Develop an interactive dashboard supporting airline-level and route-level analysis.
- Convert analytical findings into meaningful business recommendations.

---

---

## 🖥️ Dashboard Screenshots

The following screenshots demonstrate the dashboard's dynamic airline selection and route-level filtering capabilities.

### Air India

![Air India Dashboard](uploads/Screenshot%202026-12-24%20225905.png)

### Akasa Air

![Akasa Air Dashboard](uploads/Screenshot%202026-12-24%20225919.png)

### IndiGo

![IndiGo Dashboard](uploads/Screenshot%202026-12-24%20225936.png)

### SpiceJet

![SpiceJet Dashboard](uploads/Screenshot%202026-12-24%20225953.png)

### Star Air

![Star Air Dashboard](uploads/Screenshot%202026-12-24%20230005.png)

### Route and Destination Filtering – Star Air

![Star Air Route Analysis](uploads/Screenshot%202026-12-24%20230025.png)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Business calculations and KPI development |
| Data Modeling | Establishing relationships between datasets |
| Excel / CSV | Source data management |
| Power BI Visualizations | KPI cards, bar charts, line charts, donut charts and slicers |

---

## 📂 Dataset Description

The project uses two primary datasets.

### 1. Flight Data (`flight_data`)

Contains flight-level information used for operational and performance analysis.

**Key attributes:**

- Flight dates
- Airline codes and airline names
- Passenger counts
- Fuel consumed (liters)
- Flight distance (KM)
- Aircraft type
- Seat capacity
- Flight duration (minutes)
- Customer ratings
- CO₂ emissions (tons)
- Estimated profit

### 2. Aircraft Images (`aircraft_images`)

Contains airline-specific image mappings used to display aircraft images dynamically.

**Key attributes:**

- Airline code
- Airline name
- Aircraft image URL

The aircraft image URLs are categorized as **Image URL** in Power BI to support dynamic image rendering.

---

## ⚙️ Project Workflow

### 1. Data Exploration and Cleaning

The project begins by importing both datasets into Power BI using Power Query.

The following data preparation activities were performed:

- Inspected datasets and their column structures.
- Verified and corrected data types.
- Checked for missing and blank values.
- Removed duplicate records where applicable.
- Reviewed numerical and categorical columns.
- Prepared datasets for data modeling and visualization.

### 2. Data Modeling

Established a relationship between the `flight_data` and `aircraft_images` tables using the common airline code.

This relationship allows the dashboard to retrieve airline-specific image information and maintain consistent filtering behavior.

The data model provides a structured foundation for calculations, filtering, and interactive reporting.

### 3. DAX Measures and Calculations

Created a dedicated **Measures Table** to organize DAX calculations and keep the data model structured.

The following measures were developed to calculate important operational and business KPIs.

#### Measures Table

```dax
Measures Table = {BLANK()}
```

#### Seat Capacity

Calculates the total seat capacity across the selected filter context.

```dax
Seat Capacity =
SUM(flight_data[Seat_Capacity])
```

#### Fuel Efficiency

Calculates estimated fuel consumption per 100 kilometers.

```dax
Fuel Efficiency =
DIVIDE(
    SUM(flight_data[Fuel_Used_Liters_Est]) * 100,
    SUM(flight_data[Distance_KM]),
    0
)
```

#### Average Flight Duration

Calculates the average flight duration in minutes.

```dax
Average Flight Duration =
AVERAGE(flight_data[Flight_Duration_Mins])
```

#### CO₂ Emissions per Passenger

Converts CO₂ emissions from tons into kilograms and calculates emissions per passenger.

```dax
CO2 per Passenger =
DIVIDE(
    SUM(flight_data[CO2_Emissions_Tons]) * 1000,
    SUM(flight_data[Passengers]),
    0
)
```

#### Selected Aircraft Image

Retrieves the selected airline's aircraft image URL dynamically.

```dax
Selected Aircraft Image =
SELECTEDVALUE(aircraft_images[Image_URL])
```

**Note:** These measures respond to the active report filter context. Exact column names may vary depending on the dataset version.

---

## 📊 Dashboard Features and Visualizations

The dashboard combines multiple visual components to provide a comprehensive overview of airline performance.

### 1. Airline Performance Selection

Provides interactive navigation between five airlines:

- Air India
- Akasa Air
- IndiGo
- SpiceJet
- Star Air

Selecting an airline dynamically updates the dashboard's KPIs, aircraft image, and passenger trend analysis.

### 2. Dynamic Aircraft Visualization

Displays the corresponding aircraft image based on the selected airline.

Implemented using the `SELECTEDVALUE()` DAX function and image URL categorization.

This feature improves dashboard interactivity and provides a more engaging user experience.

### 3. Key Performance Indicators (KPIs)

The dashboard highlights important operational metrics:

| KPI | Description |
|---|---|
| Passenger Capacity | Total available seat capacity |
| Fuel Efficiency | Estimated fuel consumption per 100 KM |
| CO₂ per Passenger | Carbon emissions in kilograms per passenger |
| Average Flight Duration | Average flight duration in minutes |
| Total Passengers | Total passengers for the selected airline |

These KPIs provide a quick overview of airline performance.

### 4. Airline Ratings Analysis

A horizontal bar chart compares average customer ratings across the five airlines.

It helps identify differences in customer satisfaction and provides an overview of airline service performance.

### 5. Monthly Passenger Trend

A line chart visualizes passenger demand over time.

**Key capabilities:**

- Monthly passenger traffic analysis.
- Year-wise trend comparison.
- Identification of demand fluctuations.
- Time-based drill-down analysis.

This visualization helps understand seasonal patterns and changes in passenger demand.

### 6. Passenger Distribution by Airline

A column chart compares passenger volumes across different airlines.

It highlights the relative passenger contribution of each airline and helps identify major passenger traffic contributors.

### 7. Estimated Profit Contribution

A donut chart represents the estimated profit distribution across the five airlines.

It provides a comparative view of financial contribution and helps identify airlines with larger shares of estimated profit.

### 8. Interactive Slicers and Filters

The dashboard includes interactive filters for:

- Airline selection.
- Route selection.
- Destination city selection.

These filters allow users to explore specific airline and route combinations.

**Edit Interactions** and appropriate selection settings were configured to ensure visuals respond correctly without unwanted cross-filtering.



## 🔍 Key Business Insights

The dashboard helps identify several important business patterns.

### 1. Passenger Volume vs. Customer Satisfaction

Higher passenger traffic does not necessarily translate into higher customer satisfaction.

An airline can lead in passenger volume while receiving comparatively lower customer ratings.

**Business Implication:** Airlines should balance passenger growth with service quality, customer feedback, and operational improvements.

### 2. Passenger Demand Patterns

Monthly passenger trends help identify fluctuations in travel demand across different airlines and time periods.

**Business Implication:** Airlines can use demand patterns to improve capacity planning, scheduling, and resource allocation.

### 3. Operational Efficiency

Fuel efficiency, aircraft capacity, flight duration, and emissions provide a combined view of operational performance.

**Business Implication:** Monitoring these metrics can help identify opportunities to optimize fuel consumption and improve operational efficiency.

### 4. Profit Contribution

Estimated profit distribution helps compare the financial contribution of different airlines.

**Business Implication:** Airlines can use profitability comparisons to evaluate business performance and identify areas requiring further investigation.

### 5. Sustainability and Carbon Emissions

CO₂ emissions per passenger provide an additional perspective on environmental performance.

**Business Implication:** Airlines can monitor emissions intensity and explore opportunities to improve fuel efficiency and reduce their environmental impact.

---

## 💡 Business Recommendations

Based on the analytical capabilities of the dashboard, the following recommendations can be considered:

- **Improve Customer Experience:** Invest in customer service training and feedback mechanisms when passenger growth is not accompanied by improved ratings.
- **Optimize Flight Operations:** Monitor fuel consumption and flight duration to identify operational inefficiencies.
- **Improve Capacity Planning:** Use historical passenger trends to support better seat allocation and scheduling decisions.
- **Monitor Profitability:** Evaluate estimated profit contribution alongside passenger volume and operational costs.
- **Focus on Sustainability:** Track CO₂ emissions per passenger and identify opportunities to reduce emissions intensity.

---

## 🎨 Dashboard Design and User Experience

The dashboard was designed with a focus on clarity, usability, and professional presentation.

**Key design elements:**

- Custom dashboard background.
- Airline-specific color accents.
- Interactive KPI cards.
- Dynamic aircraft images.
- Consistent typography and visual hierarchy.
- Rounded visual containers.
- Conditional formatting and gradient-based styling.
- Interactive airline, route, and destination slicers.
- Carefully configured visual interactions.

The design aims to make complex airline performance data easier to understand and interpret.

---

## 🧠 Skills Demonstrated

### Power BI
- Dashboard Development
- Interactive Reports
- KPI Cards
- Data Visualization
- Slicers and Filters
- Drill-Down Analysis
- Edit Interactions

### Data Analytics
- Exploratory Data Analysis
- Data Cleaning
- Data Transformation
- Trend Analysis
- Comparative Analysis
- Business Intelligence
- Business Storytelling

### DAX and Data Modeling
- DAX Measures
- Aggregation Functions
- DIVIDE()
- SELECTEDVALUE()
- Filter Context
- Table Relationships
- KPI Calculations

---

## 🚀 Future Enhancements

Potential improvements to extend the project include:

- Adding a dedicated airline comparison page.
- Developing detailed route profitability analysis.
- Introducing year-over-year and month-over-month growth measures.
- Adding advanced time intelligence calculations.
- Incorporating more detailed operational cost analysis.
- Developing an airline sustainability comparison page.
- Adding dynamic navigation between dashboard pages.
- Integrating regularly updated flight datasets.

---

## 📁 Repository Structure

```text
Indian-Airlines-Performance-Analytics/
│
├── uploads/
│   ├── Screenshot 2026-12-24 225905.png
│   ├── Screenshot 2026-12-24 225919.png
│   ├── Screenshot 2026-12-24 225936.png
│   ├── Screenshot 2026-12-24 225953.png
│   ├── Screenshot 2026-12-24 230005.png
│   └── Screenshot 2026-12-24 230025.png
│
├── Indian_Airlines_Dashboard.pbix
│
└── README.md
```

*The repository structure may be updated based on the final files included in the project.*

---

## 📌 Project Takeaway

The **Indian Airlines Performance Analytics Dashboard** demonstrates how Microsoft Power BI can transform raw operational data into meaningful business intelligence.

The project goes beyond basic visualization by combining data preparation, relational data modeling, DAX-based KPI development, interactive reporting, and business storytelling.

It demonstrates a complete analytical approach:

**Understand the Data → Clean and Transform → Build Data Models → Develop DAX Measures → Visualize Insights → Recommend Business Actions**

The primary objective is not just to display numbers but to understand what those numbers represent and how they can support better business decisions.

---

## 👨‍💻 Author

**Aditya Bhosale**

BE – Computer Science and Engineering (AIML)

**Areas of Interest:** Data Analytics | Business Intelligence | Artificial Intelligence | Machine Learning

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.
