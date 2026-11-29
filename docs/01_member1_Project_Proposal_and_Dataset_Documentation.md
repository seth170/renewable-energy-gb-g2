**WEEK 1 – QUESTION 1: DEFINE THE PROJECT**

**1.1 Project Title**

**Renewable Energy and Electricity Demand in Great Britain: An Analysis of Wind and Solar Generation Patterns**

**1.2 Project Topic and Dataset**

This project focuses on analyzing renewable energy generation and electricity demand in Great Britain. It investigates electricity consumption patterns, wind and solar energy generation, and the relationships between renewable energy generation, electricity demand and electricity prices.

The project will use a selected subset of the Open Power System Data (OPSD) Time Series Data Package, specifically the Great Britain (GB_GBN) variables extracted from the original time_series_60min_singleindex.csv file.

The selected dataset contains hourly observations of actual and forecast electricity demand, actual wind and solar generation, installed renewable energy capacity and day-ahead electricity prices. Python libraries, particularly Pandas and Matplotlib, will be used to clean, analyze and visualize the data.

**1.3 Target Users**

The findings of this project may be useful to the following groups:

- **Electricity grid operators:** To understand electricity demand and renewable energy generation patterns, supporting electricity supply and grid management.
- **Energy planners:** To support planning and decision-making regarding renewable energy production and electricity demand.
- **Policymakers:** To gain insights that may inform renewable energy policies and sustainable energy development.
- **Energy researchers and analysts:** To examine historical trends and relationships between electricity demand, renewable energy generation and electricity prices.

**1.4 Overall Project Objective**

The overall objective of this project is to analyze electricity demand and renewable energy generation in Great Britain to understand the contribution of wind and solar energy to meeting electricity demand.

**1.5 Specific Objectives**

The project aims to achieve the following specific objectives:

1. To examine historical trends and patterns in actual and forecast electricity demand in Great Britain.
2. To analyze and compare wind and solar electricity generation patterns over the selected period.
3. To investigate the relationships between wind and solar generation, electricity demand and day-ahead electricity prices.

**1.6 Research Questions**

The project will seek to answer the following research questions:

1. How does actual electricity demand vary over the selected period in Great Britain?
2. What trends and patterns can be observed in wind and solar electricity generation?
3. Which renewable energy source, wind or solar, contributes more to electricity generation in Great Britain?
4. What relationship exists between wind and solar electricity generation and electricity demand?
5. How closely do actual electricity demand and forecast electricity demand correspond?
6. What relationship exists between renewable electricity generation and day-ahead electricity prices?

**WEEK 1 – QUESTION 2: DATASET SELECTION AND DESCRIPTION**

**2.1 Dataset Name**

The selected dataset is the **Open Power System Data (OPSD) – Time Series Data Package**, version 2020-10-06.

**2.2 Dataset Source**

The dataset was obtained from Open Power System Data (OPSD), an initiative that provides openly accessible electricity system data for research and analysis.

The selected file is:

time_series_60min_singleindex.csv

The official dataset is available through the following DOI link:

<https://doi.org/10.25832/time_series/2020-10-06>

**2.3 Dataset Description**

The OPSD Time Series Data Package contains historical electricity-related data collected from different sources. It includes information on electricity consumption, electricity generation, installed generation capacity and electricity prices.

For this project, the group selected only the Great Britain (GB_GBN) variables from the original dataset. These variables provide hourly information on actual and forecast electricity demand, actual wind and solar generation, installed renewable energy capacity and day-ahead electricity prices.

The selected data will be used to investigate electricity demand patterns, renewable energy generation trends and the relationships between renewable energy production, electricity demand and electricity prices.

**2.4 Data Collection Period and License**

The selected dataset is from the OPSD Time Series Data Package, version 2020-10-06. According to the official documentation, this package contains hourly electricity data provided by Transmission System Operators (TSOs) and power exchanges through the ENTSO-E Transparency Platform, covering the period from 2015 to mid-2020.

However, the extracted Great Britain (GB_GBN) dataset used in this project contains timestamps ranging from **31 December 2014 at 23:00 UTC to 30 September 2020 at 23:00 UTC**, as identified from the utc_timestamp column.

Regarding licensing, the Open Power System Data website states that its text is licensed under the Creative Commons Attribution (CC BY) license. The licensing and attribution conditions applicable to the underlying electricity data should be followed according to the original data providers and the specific dataset documentation.

Official dataset documentation: <https://doi.org/10.25832/time_series/2020-10-06>

OPSD license information: <https://open-power-system-data.org/about/>

**2.5 Data Sources and Providers**

The OPSD Time Series Data Package, version 2020-10-06, contains electricity data provided by Transmission System Operators (TSOs) and power exchanges through the ENTSO-E Transparency Platform. Open Power System Data (OPSD) processes, standardizes and publishes this information in a format suitable for research and power system modelling**.**

| **Data Source/Provider**      | **Information Provided**                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| ENTSO-E Transparency Platform | Electricity load, load forecasts, day-ahead electricity prices and actual wind and solar electricity generation.                |
| Open Power System Data (OPSD) | Collects, processes, standardizes and publishes electricity data in accessible formats for research and power system modelling. |

**2.6 Geographic Scope**

The project focuses exclusively on **Great Britain (GB_GBN)**.

Although the original OPSD dataset contains electricity information from 32 European countries, only variables associated with Great Britain were extracted and selected for this project.

This ensures that the analysis remains focused on electricity demand and renewable energy generation within the selected geographical area.

**2.7 Selected Variables and Units of Measurement**

The project uses 16 selected variables from the original OPSD dataset. These variables provide information about timestamps, electricity demand, renewable energy generation, installed capacity and electricity prices.

| **Variable Name**                        | **Description**                                                 | **Unit of Measurement** |
| ---------------------------------------- | --------------------------------------------------------------- | ----------------------- |
| utc_timestamp                            | Date and time marking the start of each observation period      | Date and time (UTC)     |
| GB_GBN_load_actual_entsoe_transparency   | Actual electricity demand in Great Britain                      | MW                      |
| GB_GBN_load_forecast_entsoe_transparency | Forecast electricity demand in Great Britain                    | MW                      |
| GB_GBN_price_day_ahead                   | Day-ahead electricity spot price in Great Britain               | GBP                     |
| GB_GBN_solar_capacity                    | Installed solar electricity generation capacity                 | MW                      |
| GB_GBN_solar_generation_actual           | Actual solar electricity generation                             | MW                      |
| GB_GBN_solar_profile                     | Share of installed solar capacity producing electricity         | Fraction                |
| GB_GBN_wind_capacity                     | Total installed wind generation capacity                        | MW                      |
| GB_GBN_wind_generation_actual            | Actual total wind electricity generation                        | MW                      |
| GB_GBN_wind_profile                      | Share of installed wind capacity producing electricity          | Fraction                |
| GB_GBN_wind_offshore_capacity            | Installed offshore wind generation capacity                     | MW                      |
| GB_GBN_wind_offshore_generation_actual   | Actual offshore wind electricity generation                     | MW                      |
| GB_GBN_wind_offshore_profile             | Share of installed offshore wind capacity producing electricity | Fraction                |
| GB_GBN_wind_onshore_capacity             | Installed onshore wind generation capacity                      | MW                      |
| GB_GBN_wind_onshore_generation_actual    | Actual onshore wind electricity generation                      | MW                      |
| GB_GBN_wind_onshore_profile              | Share of installed onshore wind capacity producing electricity  | Fraction                |

_Note: MW represents megawatts, while a fraction represents a proportion of installed capacity. The price variable is documented in GBP._

**2.8 Dataset Size and Structure**

The selected Great Britain dataset contains the following:

- **Number of rows:** 50,401
- **Number of columns:** 16
- **Data frequency:** Hourly
- **File format:** CSV
- **Geographical coverage:** Great Britain (GB_GBN)
- **Observation period:** 31 December 2014 to 30 September 2020

The dataset meets the project's minimum data requirements of at least 15,000 rows and 10 meaningful columns. With 50,401 rows and 16 columns, it exceeds both minimum requirements and provides sufficient information for the planned analysis.

**2.9 Justification for Dataset Selection**

The OPSD Time Series Data Package was selected because it provides relevant information for analyzing renewable energy generation and electricity demand in Great Britain.

The dataset is suitable for the project for the following reasons:

1. **Relevance to the project topic:** It contains electricity demand, wind generation, solar generation and installed renewable energy capacity data, which directly relate to the project's objectives.
2. **Availability of historical data:** Its hourly observations allow the group to examine changes and patterns in electricity demand and renewable energy generation over time.
3. **Multiple analytical possibilities:** The dataset includes actual and forecast demand, renewable generation and electricity prices, allowing the group to investigate relationships between different electricity-related variables.
4. **Sufficient size:** With 50,401 rows and 16 columns, the selected dataset exceeds the minimum project requirements.
5. **Accessibility:** The dataset is publicly accessible in CSV format and can be loaded and analyzed using Python libraries such as Pandas and Matplotlib.

**2.10 Dataset Limitations**

Despite its suitability, the selected dataset has some limitations:

1. **Missing values:** Some variables contain missing observations, which may affect the analysis and require appropriate data-cleaning techniques.
2. **Historical coverage:** The dataset ends on 30 September 2020 and may not reflect more recent developments in renewable energy generation and electricity demand.
3. **Geographical limitation:** The project focuses only on Great Britain, meaning that the findings may not apply to other countries or electricity systems.
4. **Hourly resolution:** Although hourly observations provide useful information about electricity patterns, they may not capture changes that occur within individual hours.
5. **Multiple data sources:** The dataset combines information from different sources, which may introduce differences in data collection and reporting methods.

These limitations will be considered during data cleaning, analysis and interpretation of the findings.

**2.11 Dataset Reference**

Open Power System Data. (2020). _Data Package Time series_ (Version 2020-10-06). <https://doi.org/10.25832/time_series/2020-10-06>

Open Power System Data. (n.d.). _About Open Power System Data._ <https://open-power-system-data.org/about/>