# Hospitality Analytics Dashboard - AtliQ Grands

## 📊 Project Overview

This is an end-to-end data analytics project focused on the hospitality domain, specifically analyzing the performance of AtliQ Grands hotel chain. The project involves data modeling, DAX calculations, and interactive dashboard creation using Power BI to provide revenue insights and operational analytics.

## 🎯 Business Problem

AtliQ Grands owns multiple five-star hotels across India. They have been in the hospitality industry for the past 20 years. Due to strategic moves from other competitors and ineffective decision-making in management, AtliQ Grands are losing their market share and revenue in the luxury/business hotels category.

## 🔍 Project Objectives

- Analyze hotel booking patterns and revenue trends
- Identify key performance indicators (KPIs) for the hospitality business
- Create interactive dashboards for data-driven decision making
- Provide insights on occupancy rates, revenue optimization, and customer behavior

## 📁 Project Structure

```
├── Data Files/
│   ├── dim_date.csv              # Date dimension table
│   ├── dim_hotels.csv            # Hotel dimension table
│   ├── dim_rooms.csv             # Room dimension table
│   ├── fact_aggregated_bookings.csv  # Aggregated booking facts
│   └── fact_bookings.csv         # Detailed booking transactions
├── Power BI Files/
│   ├── stage1_power_query.pbix   # Data modeling and transformation
│   ├── stage2_dax_measures.pbix  # DAX measures and calculations
│   ├── stage3_visual_creation_demo.pbix  # Final dashboard
│   └── Revenue Insights in the Hospitality Domain.pbix  # Complete solution
├── Documentation/
│   ├── meta_data_hospitality.txt # Data dictionary
│   ├── stage1_power_query_doc.txt # Power Query documentation
│   ├── Helper Document - hospitality.pdf # Project guidelines
│   ├── Dashboarding Tips.pdf     # Dashboard best practices
│   └── metrics list.xlsx         # KPI definitions
├── Assets/
│   ├── mock up dashboard_atliq grands.png  # Dashboard mockup
│   └── Dashboard_design_recordings.zip     # Design process recordings
```

## 📊 Data Model

### Dimension Tables
- **dim_date**: Date dimension with week numbers and day types (Weekend/Weekday)
- **dim_hotels**: Hotel information including property details, category (Luxury/Business), and city
- **dim_rooms**: Room categories (RT1-RT4) and classes (Standard/Elite/Premium/Presidential)

### Fact Tables
- **fact_bookings**: Detailed booking transactions with customer ratings and revenue
- **fact_aggregated_bookings**: Aggregated booking data with capacity and successful bookings

## 🔧 Tools & Technologies

- **Power BI**: Primary tool for data visualization and dashboard creation
- **Power Query**: Data transformation and modeling
- **DAX**: Data Analysis Expressions for calculated measures
- **CSV**: Source data format

## 📈 Key Metrics & KPIs

- **Revenue**: Total revenue generated from bookings
- **Occupancy Rate**: Percentage of rooms occupied
- **ADR (Average Daily Rate)**: Average revenue per occupied room
- **RevPAR (Revenue Per Available Room)**: Revenue efficiency metric
- **Booking Success Rate**: Percentage of successful bookings
- **Customer Satisfaction**: Average ratings given by customers
- **Cancellation Rate**: Percentage of cancelled bookings

## 🚀 Project Stages

### Stage 1: Data Modeling & Power Query
- Data import and cleaning
- Establishing relationships between tables
- Creating calculated columns
- Data transformation using Power Query

### Stage 2: DAX Measures
- Creating key performance indicators
- Time intelligence calculations
- Advanced DAX formulas for business metrics

### Stage 3: Dashboard Creation
- Interactive visualizations
- User-friendly interface design
- Mobile-responsive layouts
- Publishing and sharing

## 💡 Key Insights

The analysis covers:
- Revenue trends across different time periods (May-July)
- Performance comparison between Luxury and Business category hotels
- City-wise performance analysis
- Room category utilization and pricing optimization
- Booking platform effectiveness
- Weekend vs. Weekday performance patterns

## 📱 Dashboard Features

- Interactive filters for date range, city, and hotel category
- Real-time KPI cards showing key metrics
- Trend analysis charts for revenue and occupancy
- Geographical analysis of hotel performance
- Customer satisfaction tracking
- Booking platform analysis

## 🎨 Design Guidelines

- Clean and professional layout
- Consistent color scheme aligned with brand
- Mobile-friendly responsive design
- Intuitive navigation and user experience
- Clear data storytelling through visualizations

## 🤝 Contributing

This project is part of a data analytics portfolio. For suggestions or improvements, please feel free to reach out.

## 📧 Contact

For any queries regarding this project, please contact the project maintainer.

---

*This project demonstrates end-to-end data analytics capabilities in the hospitality domain, showcasing skills in data modeling, DAX calculations, and interactive dashboard creation using Power BI.*
