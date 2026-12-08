# US Weather & Population Impact Explorer

## Project Overview

The US Weather & Population Impact Explorer is an interactive Power BI intelligence dashboard that integrates National Weather Service (NWS) alerts with U.S. Census demographic and geographic data to evaluate potential population exposure and community vulnerability across the United States.

The project transforms publicly available data into actionable geographic intelligence through automated API integration, demographic analysis, interactive visualization, and data quality validation.

## Key Features

- National weather alert monitoring across all 50 states and the District of Columbia.
- Interactive county-level geographic visualization covering 3,144 counties and county equivalents.
- Weather alert severity classification and expiration-aware calculations.
- Potential population exposure estimates without double-counting overlapping alerts.
- Demographic analysis of children under 18 and adults aged 65 and older.
- Community vulnerability analysis incorporating household income and age demographics.
- Detailed weather alert descriptions, expiration status, and safety instructions.
- Interactive filtering and customized report tooltips.
- Dedicated data quality and validation framework.

## Dashboard Pages

### 1. National Weather Overview

Provides a national executive-level view of weather alerts, affected counties, potential population exposure, alert severity, and leading weather event types.

### 2. Population Exposure Analysis

Examines potential population exposure by state, county, and demographic age group.

### 3. Community Vulnerability Analysis

Identifies communities that may warrant additional attention based on weather exposure, median household income, and vulnerable age demographics.

### 4. Active Weather Alerts

Provides detailed information about individual National Weather Service alerts, including severity, urgency, expiration status, issuing office, descriptions, and safety instructions.

## Dashboard Screenshots

### National Weather Overview

National weather alert monitoring, county-level severity mapping, and potential population exposure.

![National Weather Overview](01-National-Weather-Overview.png)

---

### Population Exposure Analysis

Geographic population exposure and demographic analysis of communities under weather alerts.

![Population Exposure Analysis](02-Population-Exposure-Analysis.png)

---

### Community Vulnerability Analysis

Identification of priority communities using household income, vulnerable age demographics, and weather exposure.

![Community Vulnerability Analysis](03-Community-Vulnerability-Analysis.png)

---

### Active Weather Alerts

Detailed weather alert intelligence, including expiration status, safety instructions, and associated population exposure.

![Active Weather Alerts](04-Active-Weather-Alerts.png)

---

### Data Quality and Validation

Administrative monitoring of data integrity, geographic mapping coverage, and population exposure reconciliation.

![Data Quality and Validation](05-Data-Quality-Validation.png)

---


## Technical Architecture

The solution utilizes a relational semantic model supported by Power Query transformations and DAX calculations.

Technical capabilities demonstrated include:

- REST API integration
- JSON data extraction and transformation
- Power Query M development
- Advanced DAX calculations
- Relational data modeling
- Many-to-many geographic mapping through bridge tables
- SAME and Universal Geographic Code (UGC) processing
- County-level FIPS code standardization
- Custom TopoJSON geographic visualization
- Dynamic conditional formatting
- Expiration-aware UTC calculations
- Secure API credential management
- Embedded reference datasets
- Data quality assurance and validation

## Data Sources

| Source | Purpose |
|---|---|
| National Weather Service API | Weather alerts, severity, urgency, and expiration information |
| U.S. Census Bureau 2024 ACS 5-Year Estimates | Population, households, income, and age demographics |
| U.S. Census Bureau County Gazetteer | Geographic coordinates and land and water area |
| National Weather Service Zone-to-County Crosswalk | Geographic mapping of weather forecast zones |
| U.S. Census Bureau Cartographic Boundary Files | County-level geographic visualization |

Official resources:

- National Weather Service: https://www.weather.gov/documentation/services-web-api
- U.S. Census Bureau API: https://www.census.gov/data/developers.html
- Census Gazetteer Files: https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html

## Data Quality and Validation

A dedicated administrative report page monitors:

- Unmatched weather alert identifiers
- Unmatched county FIPS codes
- Duplicate alert-to-county bridge records
- Geographic alert mapping coverage
- Unmapped weather event classifications
- Independent population exposure reconciliation

These controls support transparency, accuracy, and ongoing model maintenance.

## Community Vulnerability Methodology

Counties under unexpired weather alerts are identified as priority communities for further review when:

- Median household income is below $75,000.
- At least 40% of the county population consists of children under 18 or adults aged 65 and older.

These thresholds are exploratory analytical criteria and do not represent an official government vulnerability classification.

## Workbook Portability and Refresh

The workbook was designed to eliminate dependencies on local source files by embedding static geographic reference datasets.

To refresh the report:

1. Open the PBIX file using Microsoft Power BI Desktop.
2. Obtain a Census API key from https://api.census.gov/data/key_signup.html.
3. Configure Web API authentication for api.census.gov.
4. Configure Anonymous authentication for api.weather.gov.
5. Refresh the data model.

No personal API key is intentionally distributed with the project.

Weather alerts represent the most recent successful data refresh. Expiration-aware calculations may exclude previously retrieved alerts as they expire. Refreshing the workbook retrieves updated alert information.

## Analytical Limitations

Population exposure represents the estimated total population of counties associated with weather alerts, not the confirmed number of individuals directly affected.

Some marine, territorial, and other weather alerts may fall outside the supported county geography.

The dashboard is intended for analytical and educational purposes and should not replace official emergency notifications or safety guidance.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query M
- DAX
- REST APIs
- JSON and TopoJSON
- Geographic Information Systems (GIS)
- U.S. Census demographic data
- GitHub

## Project Purpose

This independent portfolio project demonstrates end-to-end business intelligence development, combining public data integration, data engineering, semantic modeling, geospatial analytics, executive dashboard design, and data quality assurance.

## Author

Robert Davidson

Business Intelligence | Data Analytics | Power BI | Data Visualization
