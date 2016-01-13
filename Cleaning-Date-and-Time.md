# Cleaning Date and Time
Tim Trice  


```r
knitr::opts_chunk$set(
 fig.align = "center",
 fig.path = "figures/", 
 cache.path = "cache/", 
 cache = TRUE
)
```


```r
library(data.table, verbose = FALSE)
library(lubridate, verbose = FALSE)
library(stargazer, verbose = FALSE)
```

```
## 
## Please cite as: 
## 
##  Hlavac, Marek (2015). stargazer: Well-Formatted Regression and Summary Statistics Tables.
##  R package version 5.2. http://CRAN.R-project.org/package=stargazer
```

```r
library(knitr, verbose = FALSE)
```


```r
# to data file
file <- "../data/details.csv"
```

In the NCDC Storm Events `details` dataset, there are 11 datetime variables in various formats but none in a quality format that can be converted to POSIX. In addition, times are local so some transormation is required to get to one final timezone, **UTC**. 

In addition, the dataset contains numerous timezones that are inconsistent. For example, there is one value of *AKST-6* and another value of *AKST*. There also is a *CSC* that should be a *CST*. 

I will not worry about converting to daylight savings time as I have found `lubridate` handles this issue very well. 

As of this writing, the dataset weighs 687MB and consists of nearly 1 million rows of 52 variables. 

Our final result will be two variables: `BEGIN_YMDHMS_UTC` and `END_YMDHMS_UTC`. I will drop 50MB off the final file size.


```r
# Get column names
colNames = names(read.csv(file, nrows = 1))

print(colNames)
```

```
##  [1] "X"                  "BEGIN_YEARMONTH"    "BEGIN_DAY"         
##  [4] "BEGIN_TIME"         "END_YEARMONTH"      "END_DAY"           
##  [7] "END_TIME"           "EPISODE_ID"         "EVENT_ID"          
## [10] "STATE"              "STATE_FIPS"         "YEAR"              
## [13] "MONTH_NAME"         "EVENT_TYPE"         "CZ_TYPE"           
## [16] "CZ_FIPS"            "CZ_NAME"            "WFO"               
## [19] "BEGIN_DATE_TIME"    "CZ_TIMEZONE"        "END_DATE_TIME"     
## [22] "INJURIES_DIRECT"    "INJURIES_INDIRECT"  "DEATHS_DIRECT"     
## [25] "DEATHS_INDIRECT"    "DAMAGE_PROPERTY"    "DAMAGE_CROPS"      
## [28] "SOURCE"             "MAGNITUDE"          "MAGNITUDE_TYPE"    
## [31] "FLOOD_CAUSE"        "CATEGORY"           "TOR_F_SCALE"       
## [34] "TOR_LENGTH"         "TOR_WIDTH"          "TOR_OTHER_WFO"     
## [37] "TOR_OTHER_CZ_STATE" "TOR_OTHER_CZ_FIPS"  "TOR_OTHER_CZ_NAME" 
## [40] "BEGIN_RANGE"        "BEGIN_AZIMUTH"      "BEGIN_LOCATION"    
## [43] "END_RANGE"          "END_AZIMUTH"        "END_LOCATION"      
## [46] "BEGIN_LAT"          "BEGIN_LON"          "END_LAT"           
## [49] "END_LON"            "EPISODE_NARRATIVE"  "EVENT_NARRATIVE"   
## [52] "DATA_SOURCE"
```

## Introduction

There are 11 variables consisting of some type of date and/or time value. I'll pull a sample of the data to see what I'm working with. 


```r
dt <- fread(file, nrows = 10,
            select = c("X", "BEGIN_YEARMONTH", "BEGIN_DAY", "BEGIN_TIME", 
                       "END_YEARMONTH", "END_DAY", "END_TIME", "YEAR", 
                       "MONTH_NAME", "BEGIN_DATE_TIME", "END_DATE_TIME", 
                       "CZ_TIMEZONE"))

stargazer(dt[, .(BEGIN_YEARMONTH, BEGIN_DAY, BEGIN_TIME, END_YEARMONTH, 
             END_DAY, END_TIME, YEAR)], type = "html", 
          title = "dt Part 1")
```


<table style="text-align:center"><caption><strong>dt Part 1</strong></caption>
<tr><td colspan="6" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left">Statistic</td><td>N</td><td>Mean</td><td>St. Dev.</td><td>Min</td><td>Max</td></tr>
<tr><td colspan="6" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left">BEGIN_YEARMONTH</td><td>10</td><td>195,007.100</td><td>2.025</td><td>195,004</td><td>195,010</td></tr>
<tr><td style="text-align:left">BEGIN_DAY</td><td>10</td><td>17.400</td><td>10.700</td><td>1</td><td>29</td></tr>
<tr><td style="text-align:left">BEGIN_TIME</td><td>10</td><td>1,572.000</td><td>559.912</td><td>130</td><td>2,100</td></tr>
<tr><td style="text-align:left">END_YEARMONTH</td><td>10</td><td>195,007.100</td><td>2.025</td><td>195,004</td><td>195,010</td></tr>
<tr><td style="text-align:left">END_DAY</td><td>10</td><td>17.400</td><td>10.700</td><td>1</td><td>29</td></tr>
<tr><td style="text-align:left">END_TIME</td><td>10</td><td>1,572.000</td><td>559.912</td><td>130</td><td>2,100</td></tr>
<tr><td style="text-align:left">YEAR</td><td>10</td><td>1,950.000</td><td>0.000</td><td>1,950</td><td>1,950</td></tr>
<tr><td colspan="6" style="border-bottom: 1px solid black"></td></tr></table>

```r
kable(dt[, .(YEAR, MONTH_NAME, BEGIN_DATE_TIME, CZ_TIMEZONE, 
             END_DATE_TIME)])
```



 YEAR  MONTH_NAME   BEGIN_DATE_TIME      CZ_TIMEZONE   END_DATE_TIME      
-----  -----------  -------------------  ------------  -------------------
 1950  April        28-APR-50 14:45:00   CST           28-APR-50 14:45:00 
 1950  April        29-APR-50 15:30:00   CST           29-APR-50 15:30:00 
 1950  June         22-JUN-50 21:00:00   CST           22-JUN-50 21:00:00 
 1950  September    15-SEP-50 17:45:00   CST           15-SEP-50 17:45:00 
 1950  September    16-SEP-50 01:30:00   CST           16-SEP-50 01:30:00 
 1950  October      01-OCT-50 21:00:00   CST           01-OCT-50 21:00:00 
 1950  July         05-JUL-50 18:00:00   CST           05-JUL-50 18:00:00 
 1950  July         05-JUL-50 18:30:00   CST           05-JUL-50 18:30:00 
 1950  July         24-JUL-50 14:40:00   CST           24-JUL-50 14:40:00 
 1950  August       29-AUG-50 16:00:00   CST           29-AUG-50 16:00:00 

