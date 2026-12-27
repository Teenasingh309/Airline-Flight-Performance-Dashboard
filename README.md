# Airline-Flight-Performance-Dashboard
This Power BI project analyses airline flight performance from 2009 to January 2011. Theobjective is to study flight volume, delays and cancellations across airlines, airports andtime periods, and to support better decisions.
Data preparation
The airline sheet was cleaned in Power Query and had 45,293 rows after cleaning.
Removed blank rows and duplicate records.
Corrected data types, including keeping Departure Hour as a text time range.
Trimmed extra spaces from airline, airport and day names.
Kept missing Avg Delay values (about 16%) as null, so averages are not distorted byfalse zeros.
Created a Month Year column.
Validated totals: Number of Flights equals on-time plus delayed flights and excludescancellations.
Data modeling
A date table was created with Year, Month, Month No and Quarter, and linked one-to-many to the airline data through Flight Date.
Dashboard pages
Findings and recommendations
Scheduled flights grew 6.26%, from 226,134 in 2009 to 240,285 in 2010.
Across all data, 36.79% of non-cancelled flights were delayed and 2.43% of scheduledflights were cancelled.
In 2010, the delay rate was 35.16% and the cancellation rate 2.85%.
Comair and American Eagle had the highest cancellation rates in 2010, above 5%.
Southwest had the most cancellations in 2010 but one of the lowest cancellation rates.
Thursday had the highest delay rate and Saturday the lowest.
BWI had the most scheduled flights, followed by DCA and IAD.
Measure
Meaning
Total Scheduled
Number of Flights plus cancelled flights
Delay Rate
Delayed flights ÷ non-cancelled flights
Cancellation Rate
Cancelled flights ÷ total scheduled flights
Flights LY
Total scheduled flights in the same period last year
YoY Growth
Change from last year ÷ last year's flights
Page
Contents
Overview
KPI cards, cancellations and cancellation rate byairline, Year slicer
Trends
Monthly scheduled flights by year
Yearly Analysis
Year-over-year table and month-by-year matrix
Delay & Airport Analysis
Delay rate by day, flights by quarter and originairport, slicers
Insights
Key findings, recommendations and data notes
Flights peaked around July–August.
Recommendations
1.
Review staffing and scheduling for Thursdays and Fridays.
2.
Investigate the causes of cancellations at Comair and American Eagle.
3.
Plan extra capacity for the summer peak.
4.
Monitor operations closely at BWI, the busiest of the three airports.
Limitations and conclusion
2011 contains January only, so its full-year growth is not comparable. January 2011 wasabout 2.5% below January 2010.
Quarter totals across all years include that extra January in Q1.
The airline data has no sales, cost or profit fields, so flight performance measureswere used as KPIs.
The phone sales sheets in the same file were not part of this airline analysis.
The dashboard shows that flight volume rose in 2010, while delays remained common.Targeting high-delay days and high-cancellation airlines offers a clear starting point forimprovement.
Page 3 of 3
