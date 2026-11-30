# Week 4 Findings Summary: Great Britain Electricity Demand and Renewable Generation

**Repository:** `seth170/renewable-energy-gb-g2`  
**Dataset:** Open Power System Data (OPSD) Great Britain (`GB_GBN`) Hourly Time Series (31 December 2014 – 30 September 2020; 50,401 total hourly records)

---

## 1. Visual Overview & Key Findings

1. **Demand vs. Renewable Generation Comparison (`visuals/04_member1_demand_vs_renewables.png` – Member 1 / Tiberius):**  
   Average hourly actual electricity demand (**34,920.87 MW** across 50,394 valid observations) is substantially higher than average wind generation (**4,512.83 MW**) and solar generation (**1,184.87 MW**), highlighting a wide capacity gap between national load and variable renewable supply.

2. **Monthly & Seasonal Time-Series Trends (`visuals/04_member2_timeseries_demand_renewables.png` – Member 2 / TJ):**  
   Wind and solar generation follow opposing seasonal cycles across the year: wind peaks in winter (**5,995.53 MW** December monthly average) and dips in summer (**3,149.75 MW** July average), whereas solar peaks in late spring/summer (**1,971.63 MW** May average) and drops in winter (**286.67 MW** December average). Annual mean demand also trended downward from **37,258.12 MW** (2015) to **34,018.64 MW** (2019).

3. **Distribution of Actual Electricity Demand (`visuals/04_member3_actual_demand_Histogram.png` – Member 3 / Grace):**  
   Across 50,394 valid hourly observations, actual demand follows an approximately symmetric, unimodal distribution (skewness **-0.06**) centered around a mean of **34,920.87 MW** and median of **35,306.50 MW** (IQR: **11,913.75 MW**, range: **511 MW – 57,388 MW**), with the highest concentration of hours falling between **36,533.1 MW and 38,429.0 MW** (4,691 observations).

4. **Wind vs. Solar Category Share (`visuals/04_member4_category_share_wind_solar.png` – Member 4 / Collins):**  
   Across complete calendar years 2015–2019 (43,824 complete hourly observations), wind energy generated **188.51 TWh (79.2%)** of combined wind and solar output compared to **49.46 TWh (20.8%)** from solar, confirming wind as Great Britain's dominant variable renewable source.

5. **Renewable Generation vs. Electricity Demand Relationship (`visuals/04_member5_renewables_vs_demand_scatter.png` – Member 5 / Seth):**  
   Across **50,343** valid paired hourly observations, combined wind and solar generation exhibits a **weak positive correlation** with actual electricity demand (**Pearson $r = 0.1862$**, **Spearman $\rho = 0.2105$**). High electricity demand regularly occurs across both low and high renewable output hours, demonstrating that renewable generation fluctuates largely independently of grid demand peaks.

---

## 2. Data-Backed Conclusions

1. **Wind Dominates Great Britain's Variable Renewable Mix:** Between 2015 and 2019, wind supplied **79.2% (188.51 TWh)** of combined wind and solar electricity, nearly four times solar's **20.8% (49.46 TWh)** share, and averaged **4,512.83 MW** hourly versus **1,184.87 MW** for solar.
2. **Seasonal Complementarity Partially Stabilizes Supply:** Wind output peaks during winter months (**5,995.53 MW** in December) when solar output is lowest (**286.67 MW**), while solar peaks in May (**1,971.63 MW**) when wind weakens toward its July minimum (**3,149.75 MW**).
3. **Weak Hourly Alignment Leaves Substantial Residual Demand:** Combined wind and solar output shows only a weak positive correlation with hourly demand (**$r = 0.1862$** across 50,343 hours) and accounts for roughly **16.3%** of average hourly load (**~5,698 MW** combined average vs. **34,921 MW** average demand), meaning non-renewable or dispatchable sources must still cover the majority of grid load—especially during low-wind, high-demand periods.

---

## 3. Practical Recommendations

1. **Deploy Grid-Scale Energy Storage to Bridge Hourly Mismatches:** Because hourly wind and solar generation only weakly tracks demand (**$r = 0.19$**), grid operators should expand utility-scale battery and pumped-hydro storage to absorb surplus renewable generation during low-demand intervals and discharge during peak demand windows (36.5–38.4 GW).
2. **Co-Optimize Wind and Solar Capacity Expansion With Flexible Backup:** Energy planners should leverage the natural winter-wind / summer-solar complementarity identified in the monthly series while maintaining fast-ramping dispatchable backup and demand-response programs to ensure reliability during extended low-wind winter events.

---

*Note: All findings are descriptive and correlational based on historical OPSD `GB_GBN` data (2014–2020) and do not establish causal relationships. Partial years (2014 and 2020, ending 30 September 2020) were excluded from full-year share totals.*
