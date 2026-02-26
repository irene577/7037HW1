# 7037HW1 - Asset allocation/ Smart beta Analysis/ Sleuthing via covariances and the basics of performance benchmarking

Course homework on asset allocation, factor models, MPF Hong Kong equity bias, and smart beta ETFs (e.g. SPMO).  
Focus: historical properties, optimal allocation changes, capital market assumptions fragility, MPF 2009–2010 review, momentum ETFs factor loadings, and HFGM/HFND global macro replication.

## Principal File

- `writeup.pdf`        – result and explanation
- `7037HW1.ipynb`       – code include：Q2-Q3(benchmark section)
- `HW1_q1.py`           – code include: Q1
- `HW1_q3_45.py`        – code include: Q3(factor model)
- `data`                – all data

## Data type
<small>
  <pre>
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/SPMO data.csv
file name: SPMO data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
colunm name data type
       DATE    object
       OPEN    object
       HIGH    object
        LOW    object
      CLOSE    object
     VOLUME    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/FF3_RF.csv
file name: FF3_RF.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
                                          colunm name data type
This file was created using the 202512 CRSP database.    object
                                           Unnamed: 1    object
                                           Unnamed: 2    object
                                           Unnamed: 3    object
                                           Unnamed: 4    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/F-F_Momentum_Factor.csv
file name: F-F_Momentum_Factor.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
                                              colunm name data type
This file was created using the 202512 CRSP database.  It    object
                                               Unnamed: 1    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/10_Portfolios_Prior_12_2.csv
file name: 10_Portfolios_Prior_12_2.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
                                          colunm name data type
This file was created using the 202512 CRSP database.    object
                                           Unnamed: 1    object
                                           Unnamed: 2    object
                                           Unnamed: 3    object
                                           Unnamed: 4    object
                                           Unnamed: 5    object
                                           Unnamed: 6    object
                                           Unnamed: 7    object
                                           Unnamed: 8    object
                                           Unnamed: 9    object
                                          Unnamed: 10    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/F-F_Research_Data_5_Factors_2x3.csv
file name: F-F_Research_Data_5_Factors_2x3.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
                                          colunm name data type
This file was created using the 202512 CRSP database.    object
                                           Unnamed: 1    object
                                           Unnamed: 2    object
                                           Unnamed: 3    object
                                           Unnamed: 4    object
                                           Unnamed: 5    object
                                           Unnamed: 6    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/MTUM data.csv
file name: MTUM data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
colunm name data type
       DATE    object
       OPEN    object
       HIGH    object
        LOW    object
      CLOSE    object
     VOLUME    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/XMMO data.csv
file name: XMMO data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
colunm name data type
       DATE    object
       OPEN    object
       HIGH    object
        LOW    object
      CLOSE    object
     VOLUME    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2/6_Portfolios_ME_Prior_12_2.csv
file name: 6_Portfolios_ME_Prior_12_2.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q2
                                             colunm name data type
This file was created by using the 202512 CRSP database.    object
                                              Unnamed: 1    object
                                              Unnamed: 2    object
                                              Unnamed: 3    object
                                              Unnamed: 4    object
                                              Unnamed: 5    object
                                              Unnamed: 6    object
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/CS data.csv
file name: CS data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
         CS   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/HFGM_cleaned.csv
file name: HFGM_cleaned.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date     int64
      price   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/BH data.csv
file name: BH data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
         BH   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/BHI data.csv
file name: BHI data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
        BHI   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/OSI data.csv
file name: OSI data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
        OSI   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/VTI data.csv
file name: VTI data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
        VTI   float64
============================================================
File Information
file path: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3/EMI data.csv
file name: EMI data.csv
contents: /Users/djmkristem/Desktop/7037/HW1/最终file/data/Q3
colunm name data type
       date    object
        EMI   float64
============================================================
File Information
file name: CS_Global_Macro_Index_at_2x_Vol_Net_of_95bps_2025.09.xlsx
folder: C:\Users\Song Yuhan\Desktop\7037
                       column name      data type
                        Unnamed: 0 datetime64[ns]
                        Unnamed: 1        float64
CS Global Macro HF Index at 2x Vol         object
============================================================
File Information
file name: mpf_category_annual_returns.csv
folder: C:\Users\Song Yuhan\PycharmProjects\M7037
auto-detected encoding: ascii
              column name data type
                  hk_year     int64
  hk_AggressiveAllocation   float64
       hk_AsiaFixedIncome   float64
       hk_AsiaMoneyMarket   float64
    hk_Asiaex-JapanEquity   float64
    hk_CautiousAllocation   float64
  hk_EuropeEquityLargeCap   float64
  hk_GlobalEquityLargeCap   float64
     hk_GlobalFixedIncome   float64
    hk_GreaterChinaEquity   float64
           hk_JapanEquity   float64
           hk_KoreaEquity   float64
    hk_ModerateAllocation   float64
 hk_USEquityLargeCapBlend   float64
 cal_AggressiveAllocation   float64
      cal_AsiaFixedIncome   float64
      cal_AsiaMoneyMarket   float64
   cal_Asiaex-JapanEquity   float64
   cal_CautiousAllocation   float64
 cal_EuropeEquityLargeCap   float64
 cal_GlobalEquityLargeCap   float64
    cal_GlobalFixedIncome   float64
   cal_GreaterChinaEquity   float64
          cal_JapanEquity   float64
          cal_KoreaEquity   float64
   cal_ModerateAllocation   float64
cal_USEquityLargeCapBlend   float64
============================================================
File Information
file name: Momentum Indices Monthly.xlsx
folder: C:\Users\Song Yuhan\PycharmProjects\M7037
column name data type
 Unnamed: 0    object

  </pre>
</small>




## key question range

### Asset Allocation
- Historical attributes of the Damodaran asset class (Sharpe, annualized return, correlation)
- Changes in the optimal configuration over the past 30 years vs. previous periods
- Capital Market Assumptions for the Next 5/10/20 Years (Source: Well-known Institutions)
- The role of the labor income factor in life cycle allocation
- MPF 2009-2010 Asset Allocation Analysis (Rationality vs. Excessive Tilt in the Hong Kong Market Irrational reasons

### Smart Beta ETFs
- The beta and meaning of the UMD factor by SPMO
- The structural differences between SPMO and the original momentum combination
- FF6 payload analysis of other momentum ETFs (at least two)
- The tracking situation of the long/short leg momentum combination and SPMO

### Global Macro Replication (HFGM / HFND)
- Is FF5 suitable as the benchmark? Why suitable/unsuitable?
- The Fama-French 5 factor alpha and exposure of the fund
- The recommended 3-5 factor model (not a global macro index, avoiding cycles)
- Enhanced Explanatory Power of Linear Regression & Explanation of Risk Premium (Citing Academic Papers)
- Backtesting vs. Live tracking comparison (extra credit)

Last updated: Feb 2026
