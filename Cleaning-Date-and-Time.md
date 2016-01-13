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

kable(dt[, .(BEGIN_YEARMONTH, BEGIN_DAY, BEGIN_TIME, END_YEARMONTH, 
             END_DAY, END_TIME, YEAR)], align = "c")
```



 BEGIN_YEARMONTH    BEGIN_DAY    BEGIN_TIME    END_YEARMONTH    END_DAY    END_TIME    YEAR 
-----------------  -----------  ------------  ---------------  ---------  ----------  ------
     195004            28           1445          195004          28         1445      1950 
     195004            29           1530          195004          29         1530      1950 
     195006            22           2100          195006          22         2100      1950 
     195009            15           1745          195009          15         1745      1950 
     195009            16           130           195009          16         130       1950 
     195010             1           2100          195010           1         2100      1950 
     195007             5           1800          195007           5         1800      1950 
     195007             5           1830          195007           5         1830      1950 
     195007            24           1440          195007          24         1440      1950 
     195008            29           1600          195008          29         1600      1950 

```r
kable(dt[, .(YEAR, MONTH_NAME, BEGIN_DATE_TIME, CZ_TIMEZONE, 
             END_DATE_TIME)], align = "c")
```



 YEAR    MONTH_NAME     BEGIN_DATE_TIME      CZ_TIMEZONE      END_DATE_TIME    
------  ------------  --------------------  -------------  --------------------
 1950      April       28-APR-50 14:45:00        CST        28-APR-50 14:45:00 
 1950      April       29-APR-50 15:30:00        CST        29-APR-50 15:30:00 
 1950       June       22-JUN-50 21:00:00        CST        22-JUN-50 21:00:00 
 1950    September     15-SEP-50 17:45:00        CST        15-SEP-50 17:45:00 
 1950    September     16-SEP-50 01:30:00        CST        16-SEP-50 01:30:00 
 1950     October      01-OCT-50 21:00:00        CST        01-OCT-50 21:00:00 
 1950       July       05-JUL-50 18:00:00        CST        05-JUL-50 18:00:00 
 1950       July       05-JUL-50 18:30:00        CST        05-JUL-50 18:30:00 
 1950       July       24-JUL-50 14:40:00        CST        24-JUL-50 14:40:00 
 1950      August      29-AUG-50 16:00:00        CST        29-AUG-50 16:00:00 

There are replicated variables: `BEGIN_YEARMONTH` and `END_YEARMONTH` contain the variables `YEAR` and `MONTH_NAME` (*%m*). And those variables plus `BEGIN_TIME` and `END_TIME` are in the `BEGIN_DATE_TIME` and `END_DATE_TIME` variables, respectively.

However, we can't just convert `BEGIN_DATE_TIME` and `END_DATE_TIME` because the year value is two-digits (*%y*). And then we have `CZ_TIMEZONE`. 

There are numerous ways to go about cleansing this data. Obviously, most of these variables we don't need. But someone choosing to tackle this task may take a slightly different approach than I and that way can be just as valid. The path chosen below is what I have found to be the fastest based on my current knowledge.

I have chosen to concatenate `YEAR`, `MONTH_NAME` and `BEGIN_DAY` or `END_DAY` for date values. I have also chosen to split `BEGIN_DATE_TIME` and `END_DATE_TIME`, using only the time value. These values will eventually be applied to `CZ_TIMEZONE` to convert to the proper time zone where I will finally convert to *UTC*. 

And, as mentioned previously, I will retain `STATE` and `CZ_TIMEZONE` for data cleaning. 

## Adding Variables

I start by reading in all rows of the variables needed.


```r
dt <- fread(file, select = c("V1", "BEGIN_DAY", "END_DAY", "STATE", "YEAR", 
                             "MONTH_NAME", "CZ_NAME", "BEGIN_DATE_TIME", 
                             "CZ_TIMEZONE", "END_DATE_TIME"))
```

```
## 
Read 0.0% of 981997 rows
Read 23.4% of 981997 rows
Read 33.6% of 981997 rows
Read 42.8% of 981997 rows
Read 60.1% of 981997 rows
Read 75.4% of 981997 rows
Read 80.4% of 981997 rows
Read 95.7% of 981997 rows
Read 981997 rows and 10 (of 52) columns from 0.671 GB file in 00:00:12
```

I've aded `V1` which will serve as our row ID; I will use this variable to merge the cleansed dataset at the end.


```r
setnames(dt, "V1", "ID")
```

The first task will be to split `BEGIN_DATE_TIME` and `END_DATE_TIME` on the space character to create two new variables for each. 

* `BDT_YMD` - will not use, contains first segment of `BEGIN_DATE_TIME`

* `BDT_HMS` - contains second segment of `BEGIN_DATE_TIME`

* `EDT_YMD` - will not use, the first segment of `END_DATE_TIME`

* `EDT_HMS` - contains second segment of `END_DATE_TIME`

I then create two additional variables, `BDT_YMD_HMS` and `EDT_YMD_HMS`; I'll  `paste` `YEAR`, `MONTH_NAME` and `BEGIN_DAY` or `END_DAY` in *%Y-%B-%d* format while, using `BDT_HMS` and `EDT_HMS`, I add the respective HMS to the end. So our final format will be similar to *%Y-%B-%d %H:%M:%S*. However, the variable will remain as a character field. 


```r
# Split `BEGIN_DATE_TIME` and `END_DATE_TIME` mainly to get time alone
dt <- dt[, 
         c("BDT_YMD", # I won't use this; have to extract
           "BDT_HMS") := tstrsplit(BEGIN_DATE_TIME, 
                                   split = " ", 
                                   fixed = TRUE)
         ][, 
           c("EDT_YMD", # I won't use this; have to extract
             "EDT_HMS") := tstrsplit(END_DATE_TIME, 
                                     split = " ", 
                                     fixed = TRUE)
           ][, 
             `:=` (
                 # Create BDT_YMD_HMS
                 BDT_YMD_HMS = paste(
                     paste(
                         YEAR, 
                         MONTH_NAME, 
                         BEGIN_DAY, 
                         sep = "-"
                     ), 
                     BDT_HMS, 
                     sep = " "), 
                 # Create EDT_YMD_HMS
                 EDT_YMD_HMS = paste(
                     paste(
                         YEAR, 
                         MONTH_NAME, 
                         END_DAY, 
                         sep = "-"
                     ), 
                     EDT_HMS, 
                     sep = " ")
             )]
```

We now have a properly formatted character string representing the datetime variables. Now I'll convert those to *POSIXct* class.


```r
# Now convert `BDT_YMD_HMS` and `EDT_YMD_HMS` to POSIXct var
dt <- dt[, 
         `:=` (
             BDT_POSIX = ymd_hms(BDT_YMD_HMS), 
             EDT_POSIX = ymd_hms(EDT_YMD_HMS)
         )]
```

## Timezones

These timezones have proven, to me anyway, to be the trickiest aspect of this. For reasons beyond the scope of this report, I found it a very difficult task of applying the correct timezones to the correct objects while trying to avoid subsetting. During research, I clearly wasn't the only one. 

We're restricted to one timezone per variable. I'm applying at least ten different timezones to nearly one million records while making sure I'm applying the correct timezones. 

To the best of my knowledge, this can be done using `lubridate:force_tz` where *usetz* is set to the long-string name of the timezone. One can find a list of these timezones with the R function `OlsonNames()`. 

In addition, many timezones are invalid. So, additional research is required. For this, [timeanddate.com](http://www.timeanddate.com) became my primary - and extremely valuable - resource.

Before conversion, I'll clean up the data. First, I look to see how many unique timezones we have.


```r
print(unique(dt$CZ_TIMEZONE))
```

```
##  [1] "CST"    "MST"    "EST"    "PST"    "UNK"    "CDT"    "EDT"   
##  [8] "MDT"    "GMT"    "HST"    "PDT"    "CSt"    "AST"    "CSC"   
## [15] "ESt"    "SCT"    "SST"    "EST-5"  "CST-6"  "SST-11" "PST-8" 
## [22] "MST-7"  "HST-10" "AKST-9" "AST-4"  "GST10"
```

As you can see, we have timezones in daylight savings time, some timezones that have the *UTC* offset appended. And some timezones that seem awkward (*UNK*).

I notice one timezone that has upper and lower-case letters. So I tackle that first.


```r
dt <- dt[, CZ_TIMEZONE := toupper(CZ_TIMEZONE)]
```

Next, I want to see what these *UNK* timezones are. 


```r
unk <- dt[CZ_TIMEZONE == "UNK", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(unk, align = "c")
```



  ID          STATE         CZ_NAME     CZ_TIMEZONE 
-------  ---------------  -----------  -------------
 3992     MASSACHUSETTS     HAMPDEN         UNK     
 5077       OKLAHOMA         LOVE           UNK     
 29164       INDIANA         RUSH           UNK     
 44548        TEXAS        MCLENNAN         UNK     
 48877       GEORGIA        OCONEE          UNK     
 52621      ILLINOIS         COLES          UNK     
 75843    SOUTH DAKOTA      PERKINS         UNK     
 81001       HAWAII         HAWAII          UNK     
 91868        TEXAS        ARMSTRONG        UNK     

I proceeded to look up these locations online to find their timezones. I update them as follows:


```r
# Hampden, MA
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "HAMPDEN" & 
            STATE == "MASSACHUSETTS", 
        CZ_TIMEZONE := "EST"]

# LOVE, OK
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "LOVE" & STATE == "OKLAHOMA", 
        CZ_TIMEZONE := "CST"]

# Rush, IN
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "RUSH" & STATE == "INDIANA", 
        CZ_TIMEZONE := "EST"]

# McLennan, TX
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "MCLENNAN" & STATE == "TEXAS", 
        CZ_TIMEZONE := "CST"]

# OCONEE, GA
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "OCONEE" & STATE == "GEORGIA", 
        CZ_TIMEZONE := "EST"]

# COLES, IL
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "COLES" & STATE == "ILLINOIS", 
        CZ_TIMEZONE := "CST"]

# PERKINS, SD
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "PERKINS" & STATE == "SOUTH DAKOTA", 
        CZ_TIMEZONE := "MST"]

# HAWAII, HAWAII
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "HAWAII" & STATE == "HAWAII", 
        CZ_TIMEZONE := "HST"]

# ARMSTRONG, TEXAS
dt[CZ_TIMEZONE == "UNK" & CZ_NAME == "ARMSTRONG" & STATE == "TEXAS", 
        CZ_TIMEZONE := "CST"]
```

Next, I focus on *GMT* which technically stands for Greenwhich Mean Time and is similar to *UTC*. I find the location is in Louisiana which should be *CST*. 


```r
gmt <- dt[CZ_TIMEZONE == "GMT", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(gmt, align = "c")
```



  ID        STATE      CZ_NAME    CZ_TIMEZONE 
-------  -----------  ---------  -------------
 31544    LOUISIANA    JACKSON        GMT     

```r
# Update GMT timezone to CST
dt[CZ_TIMEZONE == "GMT", CZ_TIMEZONE := "CST"]
```

And I just keep going through the timezones that seem odd and update as necessary.


```r
sct <- dt[CZ_TIMEZONE == "SCT", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(sct, align = "c")
```



   ID        STATE      CZ_NAME    CZ_TIMEZONE 
--------  -----------  ---------  -------------
 221609    WISCONSIN    SHAWANO        SCT     

```r
dt[CZ_TIMEZONE == "SCT" & CZ_NAME == "SHAWANO" & STATE == "WISCONSIN", 
        CZ_TIMEZONE := "CST"]
```

For *SST*, there are 484 rows I won't print here. `STATE` is listed as Guam except one entry of *Guam Coastal Waters*). Guam is in the *ChST* timezone. 


```r
sst <- dt[CZ_TIMEZONE == "SST", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(sst[1:10], align = "c")
```



   ID      STATE         CZ_NAME         CZ_TIMEZONE 
--------  -------  -------------------  -------------
 285470    GUAM     NORTHERN MARIANAS        SST     
 288985    GUAM           GUAM               SST     
 289445    GUAM           GUAM               SST     
 316522    GUAM     NORTHERN MARIANAS        SST     
 317645    GUAM           ROTA               SST     
 317699    GUAM          SAIPAN              SST     
 317757    GUAM           GUAM               SST     
 317818    GUAM           GUAM               SST     
 317819    GUAM           GUAM               SST     
 317820    GUAM           GUAM               SST     

```r
# Guam
dt[CZ_TIMEZONE == "SST" & STATE == "GUAM", CZ_TIMEZONE := "ChST"]

# Guam Coastal Waters
dt[CZ_TIMEZONE == "SST" & CZ_NAME == "GUAM COASTAL WATERS", 
   CZ_TIMEZONE := "ChST"]
```


```r
csc <- dt[CZ_TIMEZONE == "CSC", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(csc, align = "c")
```



   ID      STATE     CZ_NAME     CZ_TIMEZONE 
--------  -------  -----------  -------------
 211571    IOWA     CHICKASAW        CSC     

```r
dt[CZ_TIMEZONE == "CSC", CZ_TIMEZONE := "CST"]
```


```r
gst10 <- dt[CZ_TIMEZONE == "GST10", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(gst10[1:10], align = "c")
```



   ID      STATE         CZ_NAME         CZ_TIMEZONE 
--------  -------  -------------------  -------------
 769885    GUAM           GUAM              GST10    
 772992    GUAM           GUAM              GST10    
 778048    GUAM     NORTHERN MARIANAS       GST10    
 783585    GUAM           GUAM              GST10    
 835616    GUAM           GUAM              GST10    
 839188    GUAM          SAIPAN             GST10    
 840857    GUAM           GUAM              GST10    
 840868    GUAM           GUAM              GST10    
 842560    GUAM          SAIPAN             GST10    
 845368    GUAM           GUAM              GST10    

```r
dt[CZ_TIMEZONE == "GST10", CZ_TIMEZONE := "ChST"]
```

Now, I deal with the offsets which gets a bit easier. 


```r
akst9 <- dt[CZ_TIMEZONE == "AKST-9", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(akst9[1:10], align = "c")
```



   ID      STATE              CZ_NAME             CZ_TIMEZONE 
--------  --------  ---------------------------  -------------
 732018    ALASKA         KENAI PENINSULA           AKST-9    
 732019    ALASKA       COPPER RIVER BASIN          AKST-9    
 732405    ALASKA         KENAI PENINSULA           AKST-9    
 734101    ALASKA       COPPER RIVER BASIN          AKST-9    
 744560    ALASKA       COPPER RIVER BASIN          AKST-9    
 744562    ALASKA         KENAI PENINSULA           AKST-9    
 744563    ALASKA    WRN P.W. SND & KENAI MTNS      AKST-9    
 749234    ALASKA       COPPER RIVER BASIN          AKST-9    
 750657    ALASKA       DELTANA AND TANANA          AKST-9    
 750850    ALASKA    UPR TANANA VLY FORTYMILE       AKST-9    

```r
dt[CZ_TIMEZONE == "AKST-9", CZ_TIMEZONE := "AKST"]
```


```r
ast4 <- dt[CZ_TIMEZONE == "AST-4", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(ast4[1:10], align = "c")
```



   ID         STATE              CZ_NAME           CZ_TIMEZONE 
--------  -------------  -----------------------  -------------
 734569    PUERTO RICO        NORTH CENTRAL           AST-4    
 735079    PUERTO RICO          NORTHWEST             AST-4    
 735101    PUERTO RICO    MAYAGUEZ AND VICINITY       AST-4    
 735283    PUERTO RICO        NORTH CENTRAL           AST-4    
 735369    PUERTO RICO        NORTH CENTRAL           AST-4    
 735397    PUERTO RICO      EASTERN INTERIOR          AST-4    
 735398    PUERTO RICO      EASTERN INTERIOR          AST-4    
 735483    PUERTO RICO        NORTH CENTRAL           AST-4    
 735564    PUERTO RICO        NORTH CENTRAL           AST-4    
 735745    PUERTO RICO        NORTH CENTRAL           AST-4    

```r
dt[CZ_TIMEZONE == "AST-4", CZ_TIMEZONE := "AST"]
```


```r
cst6 <- dt[CZ_TIMEZONE == "CST-6", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(cst6[1:10], align = "c")
```



   ID         STATE         CZ_NAME      CZ_TIMEZONE 
--------  -------------  -------------  -------------
 731312    MISSISSIPPI       ADAMS          CST-6    
 731313    MISSISSIPPI       JONES          CST-6    
 731314    MISSISSIPPI      LINCOLN         CST-6    
 731315    MISSISSIPPI      CHOCTAW         CST-6    
 731322      KANSAS       LEAVENWORTH       CST-6    
 731323    MISSISSIPPI       SCOTT          CST-6    
 731324    MISSISSIPPI      MARION          CST-6    
 731325     KENTUCKY         OHIO           CST-6    
 731326     KENTUCKY         TODD           CST-6    
 731327     KENTUCKY       CHRISTIAN        CST-6    

```r
dt[CZ_TIMEZONE == "CST-6", CZ_TIMEZONE := "CST"]
```


```r
est5 <- dt[CZ_TIMEZONE == "EST-5", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(est5[1:10], align = "c")
```



   ID          STATE                         CZ_NAME                     CZ_TIMEZONE 
--------  ----------------  ------------------------------------------  -------------
 731308    ATLANTIC SOUTH    COCOA BEACH TO JUPITER INLET FL OUT 20NM       EST-5    
 731309       FLORIDA                        VOLUSIA                        EST-5    
 731310       FLORIDA                          LAKE                         EST-5    
 731311       GEORGIA                         COFFEE                        EST-5    
 731317       KENTUCKY                        LEWIS                         EST-5    
 731318         OHIO                          MERCER                        EST-5    
 731319         OHIO                         AUGLAIZE                       EST-5    
 731320         OHIO                          SHELBY                        EST-5    
 731321         OHIO                          LOGAN                         EST-5    
 731329       FLORIDA                        ALACHUA                        EST-5    

```r
dt[CZ_TIMEZONE == "EST-5", CZ_TIMEZONE := "EST"]
```


```r
hst10 <- dt[CZ_TIMEZONE == "HST-10", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(hst10[1:10], align = "c")
```



   ID      STATE     CZ_NAME     CZ_TIMEZONE 
--------  --------  ----------  -------------
 731362    HAWAII     HAWAII       HST-10    
 731368    HAWAII      MAUI        HST-10    
 731369    HAWAII     HAWAII       HST-10    
 731383    HAWAII    HONOLULU      HST-10    
 731385    HAWAII      MAUI        HST-10    
 731386    HAWAII      MAUI        HST-10    
 731429    HAWAII    HONOLULU      HST-10    
 731451    HAWAII    HONOLULU      HST-10    
 731457    HAWAII      MAUI        HST-10    
 731495    HAWAII     KAUAI        HST-10    

```r
dt[CZ_TIMEZONE == "HST-10", CZ_TIMEZONE := "HST"]
```


```r
mst7 <- dt[CZ_TIMEZONE == "MST-7", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(mst7[1:10], align = "c")
```



   ID        STATE        CZ_NAME      CZ_TIMEZONE 
--------  ------------  ------------  -------------
 731335    NEW MEXICO     DONA ANA        MST-7    
 731347     ARIZONA       MARICOPA        MST-7    
 731389     ARIZONA         GILA          MST-7    
 731400       UTAH       WASHINGTON       MST-7    
 731472    NEW MEXICO    BERNALILLO       MST-7    
 731497     NEBRASKA       GARDEN         MST-7    
 731498     NEBRASKA       GARDEN         MST-7    
 731499     NEBRASKA       KEITH          MST-7    
 731500     ARIZONA       COCONINO        MST-7    
 731531     COLORADO     KIT CARSON       MST-7    

```r
dt[CZ_TIMEZONE == "MST-7", CZ_TIMEZONE := "MST"]
```


```r
pst8 <- dt[CZ_TIMEZONE == "PST-8", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(pst8[1:10], align = "c")
```



   ID        STATE        CZ_NAME      CZ_TIMEZONE 
--------  ------------  ------------  -------------
 731333    CALIFORNIA    SAN DIEGO        PST-8    
 731334    CALIFORNIA    SAN DIEGO        PST-8    
 731845    CALIFORNIA    SACRAMENTO       PST-8    
 731939    CALIFORNIA    SACRAMENTO       PST-8    
 732020    CALIFORNIA      SHASTA         PST-8    
 732148      OREGON      MULTNOMAH        PST-8    
 732163      OREGON      CLACKAMAS        PST-8    
 732164      OREGON      CLACKAMAS        PST-8    
 732165    WASHINGTON     COWLITZ         PST-8    
 732173    WASHINGTON     COWLITZ         PST-8    

```r
dt[CZ_TIMEZONE == "PST-8", CZ_TIMEZONE := "PST"]
```


```r
sst11 <- dt[CZ_TIMEZONE == "SST-11", .(ID, STATE, CZ_NAME, CZ_TIMEZONE)]
kable(sst11[1:10], align = "c")
```



   ID          STATE         CZ_NAME    CZ_TIMEZONE 
--------  ----------------  ---------  -------------
 731316    AMERICAN SAMOA    TUTUILA      SST-11    
 731938    AMERICAN SAMOA    MANU'A       SST-11    
 733722    AMERICAN SAMOA    TUTUILA      SST-11    
 733760    AMERICAN SAMOA    TUTUILA      SST-11    
 733840    AMERICAN SAMOA    MANU'A       SST-11    
 763365    AMERICAN SAMOA    TUTUILA      SST-11    
 764413    AMERICAN SAMOA    TUTUILA      SST-11    
 764628    AMERICAN SAMOA    TUTUILA      SST-11    
 771938    AMERICAN SAMOA    MANU'A       SST-11    
 771939    AMERICAN SAMOA    TUTUILA      SST-11    

```r
dt[CZ_TIMEZONE == "SST-11", CZ_TIMEZONE := "SST"]
```

Now, for timezones still listed in daylight savings time, I convert to standard time.


```r
# CDT to CST
dt[CZ_TIMEZONE == "CDT", CZ_TIMEZONE := "CST"]

# EDT to EST
dt[CZ_TIMEZONE == "EDT", CZ_TIMEZONE := "EST"]

# MDT to MST
dt[CZ_TIMEZONE == "MDT", CZ_TIMEZONE := "MST"]

# PDT to PST
dt[CZ_TIMEZONE == "PDT", CZ_TIMEZONE := "PST"]
```

One final look at unique timezones, cleaned up, shows we should be good to go.


```r
print(unique(dt$CZ_TIMEZONE))
```

```
## [1] "CST"  "MST"  "EST"  "PST"  "HST"  "AST"  "ChST" "SST"  "AKST"
```

An obvious question of data integrity comes into play here. For instance, how can we be certain all locations in *CST*, for example, do belong in the *CST* timezone. At this point, the best I can think of is to plot a map and examine the points. That can come during future analysis but I will not do so right now. So, there is a bit of shallow trust for now that the data is good. 

## Converting to Timezones

I'm now ready to start working towards my final datetime variables. I do this by taking my datetime character strings and, with `lubridate:force_tz`, apply the timezones. 

However, I can't just blindly do this. There are nine timezones and each has to be applied seperately. I'll work through each timezone, subsetting by `CZ_TIMEZONE`, applying `force_tz` to create a new variable: `BEGIN_YMDHMS_L` and `END_YMDHMS_L` where "L" stands for local. I pass the OlsonName as the timezone parameter.


```r
dt <- dt[CZ_TIMEZONE == "AKST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX,
                                              tz = "America/Anchorage")]
dt <- dt[CZ_TIMEZONE == "AKST", 
                   END_YMDHMS_L := force_tz(EDT_POSIX, 
                                            tz = "America/Anchorage")]

dt <- dt[CZ_TIMEZONE == "AST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "America/Halifax")]
dt <- dt[CZ_TIMEZONE == "AST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "America/Halifax")]

dt <- dt[CZ_TIMEZONE == "CST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "America/Chicago")]
dt <- dt[CZ_TIMEZONE == "CST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "America/Chicago")]

dt <- dt[CZ_TIMEZONE == "ChST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "Pacific/Guam")]
dt <- dt[CZ_TIMEZONE == "ChST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "Pacific/Guam")]

dt <- dt[CZ_TIMEZONE == "EST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "America/New_York")]
dt <- dt[CZ_TIMEZONE == "EST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "America/New_York")]

dt <- dt[CZ_TIMEZONE == "HST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "Pacific/Honolulu")]
dt <- dt[CZ_TIMEZONE == "HST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "Pacific/Honolulu")]

dt <- dt[CZ_TIMEZONE == "MST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "America/Denver")]
dt <- dt[CZ_TIMEZONE == "MST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "America/Denver")]

dt <- dt[CZ_TIMEZONE == "PST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "America/Los_Angeles")]
dt <- dt[CZ_TIMEZONE == "PST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "America/Los_Angeles")]

dt <- dt[CZ_TIMEZONE == "SST", 
                   BEGIN_YMDHMS_L := force_tz(BDT_POSIX, 
                                              tz = "Pacific/Samoa")]
dt <- dt[CZ_TIMEZONE == "SST", 
                   END_YMDHMS_L:= force_tz(EDT_POSIX, 
                                          tz = "Pacific/Samoa")]
```

Finally, I'm ready to create my final two variables, `BEGIN_YMDHMS_UTC` and `END_YMDHMS_UTC`. We can easily convert to *UTC* now by using `lubridate:with_tz` and passing *UTC* as the `tz` parameter.


```r
dt <- dt[, BEGIN_YMDHMS_UTC := with_tz(BEGIN_YMDHMS_L, tz = "UTC")]
dt <- dt[, END_YMDHMS_UTC := with_tz(END_YMDHMS_L, tz = "UTC")]
```

## Sampling

Before I merge the cleaned data with the existing data, I have to make sure it's correct. I do this with `sample`. For the purposes of this report, I'll pull out 20 random samples.

I don't need any variables other than the original `BEGIN_DATE_TIME`, `END_DATE_TIME` and `CZ_TIMEZONE` in addition to my final `BEGIN_YMDHMS_UTC` and `END_YMDHMS_UTC`.


```r
set.seed(116813)
dts <- dt[sample(.N, 20), .(ID, BEGIN_DATE_TIME, BEGIN_YMDHMS_UTC, 
                           END_DATE_TIME, END_YMDHMS_UTC, CZ_TIMEZONE)]
kable(dts, align = "c")
```



   ID       BEGIN_DATE_TIME       BEGIN_YMDHMS_UTC        END_DATE_TIME         END_YMDHMS_UTC       CZ_TIMEZONE 
--------  --------------------  ---------------------  --------------------  ---------------------  -------------
 11412     20-FEB-60 17:10:00    1960-02-20 23:10:00    20-FEB-60 17:10:00    1960-02-20 23:10:00        CST     
 981417    25-DEC-10 03:00:00            NA             25-DEC-10 12:00:00            NA                CST-6    
 66009     04-MAY-77 13:58:00    1977-05-04 18:58:00    04-MAY-77 13:58:00    1977-05-04 18:58:00        CST     
 237842    19-JAN-96 12:05:00    1996-01-19 17:05:00    19-JAN-96 12:05:00    1996-01-19 17:05:00        EST     
 180142    16-JUN-92 16:40:00    1992-06-16 21:40:00    16-JUN-92 16:40:00    1992-06-16 21:40:00        CST     
 415765    08-JUL-99 10:00:00    1999-07-08 17:00:00    08-JUL-99 11:15:00    1999-07-08 18:15:00        PST     
 471376    08-MAR-00 12:00:00    2000-03-08 17:00:00    08-MAR-00 18:00:00    2000-03-08 23:00:00        EST     
 707228    25-MAR-05 03:10:00    2005-03-25 08:10:00    25-MAR-05 03:10:00    2005-03-25 08:10:00        EST     
 857146    26-DEC-08 10:00:00            NA             27-DEC-08 18:00:00            NA                CST-6    
 666916    03-SEP-04 10:30:00    2004-09-03 14:30:00    03-SEP-04 10:30:00    2004-09-03 14:30:00        EST     
 737820    17-MAR-07 10:00:00            NA             17-MAR-07 21:00:00            NA                EST-5    
 435812    21-MAY-00 08:00:00    2000-05-21 15:00:00    23-MAY-00 23:00:00    2000-05-24 06:00:00        PST     
 116079    13-MAY-85 10:25:00    1985-05-13 15:25:00    13-MAY-85 10:25:00    1985-05-13 15:25:00        CST     
 362175    30-MAY-98 18:05:00    1998-05-30 23:05:00    30-MAY-98 18:05:00    1998-05-30 23:05:00        CST     
 318307    05-DEC-97 06:00:00    1997-12-05 11:00:00    06-DEC-97 18:00:00    1997-12-06 23:00:00        EST     
 867134    08-MAR-09 10:20:00            NA             08-MAR-09 10:20:00            NA                CST-6    
 177688    17-JUN-92 19:10:00    1992-06-18 02:10:00    17-JUN-92 19:10:00    1992-06-18 02:10:00        PST     
 628208    19-DEC-04 21:00:00    2004-12-20 02:00:00    20-DEC-04 07:00:00    2004-12-20 12:00:00        EST     
 775169    29-MAR-07 00:00:00            NA             29-MAR-07 07:00:00            NA                CST-6    
 705202    14-JUN-05 15:10:00    2005-06-14 19:10:00    14-JUN-05 15:45:00    2005-06-14 19:45:00        EST     

*CST* has an offset of -0600 hours so I expect the *UTC* variables to be +0600 hours from the original. *EST* has an offset of -0500. Additional timezones can be found on [timeanddate.com](http://www.timeanddate.com/time/zones/). 

Note that, of course, some times may have a difference of 1 hour because of daylight savings time. 

Running through some of the sample, ID 11412 has a time difference of -06:00 in a *CST* timezone as does ID 981417. 

ID 66009 has an offset of -0500. The date is May 4, 1977. A search shows that in 1977, daylight savings time [began on April 24](http://www.timeanddate.com/time/dst/1977.html). So, this record is valid. 

ID 237842 in *EST* has an offset of -0500. This is in January so standard time is in effect. 

ID 415765 in *PST* has an offset of -0700. The date is July 8, 1999 which is [three months into daylight savings time](http://www.timeanddate.com/time/dst/1999.html). 

I'm comfortable with the results. 

## Combining Datasets

Now that I finally have good datetime variables, it's time to merge the clean data with the remaining data. 

First, I want to get rid of the excess variables in my clean dataset, keeping only `ID`, `BEGIN_YMDHMS_UTC` and `END_YMDHMS_UTC`. 


```r
dt <- dt[, .(ID, BEGIN_YMDHMS_UTC, END_YMDHMS_UTC)]
```

Next, I must read in the full original dataset.


```r
# Read in our original dataset
dirty <- fread(file)
```

```
## 
Read 0.0% of 981997 rows
Read 14.3% of 981997 rows
Read 26.5% of 981997 rows
Read 34.6% of 981997 rows
Read 42.8% of 981997 rows
Read 51.9% of 981997 rows
Read 61.1% of 981997 rows
Read 70.3% of 981997 rows
Read 79.4% of 981997 rows
Read 86.6% of 981997 rows
Read 93.7% of 981997 rows
Read 981997 rows and 52 (of 52) columns from 0.671 GB file in 00:00:15
```

```r
# Change V1 to ID again
setnames(dirty, "V1", "ID")
```

Just as I removed some columns from `dt`, I'll also remove the original date/time variables and `CZ_TIMEZONE` from `dirty`; we won't need them (`CZ_TIMEZONE` is now stored in our new variables.)


```r
dirty <- dirty[, c("BEGIN_YEARMONTH", "BEGIN_DAY", "BEGIN_TIME", 
                     "END_YEARMONTH", "END_DAY", "END_TIME", "YEAR", 
                     "MONTH_NAME", "BEGIN_DATE_TIME", "CZ_TIMEZONE", 
                     "END_DATE_TIME") := NULL]
```

And now I'm ready to merge `dt` to `dirty` with `ID` as the key. 


```r
# And now combine datasets. 
setkey(dt, ID)
setkey(dirty, ID)
clean <- dt[dirty]
```

Remove `dt` and `dirty`.


```r
rm(dt)
rm(dirty)
```

And I can drop `ID` now.


```r
# Drop ID which was just row numbers; not needed anymore
clean <- clean[, c("ID") := NULL]
```

I've now exchanged 11 bad datetime variables for two nice, clean variables; a 52-column dataset reduced to 42. 

I save my new CSV.


```r
write.csv(clean, "../data/clean.csv", row.names = FALSE)
```



Our original dataset was 687MB. Our clean dataset is 623MB; a reduction of 9.32%.

## GitHub

This project (minus the data) repository can be found on [GitHub](https://github.com/timtrice/NCDC-Storm-Events). 

## Session Info


```r
sessionInfo()
```

```
## R version 3.2.3 (2015-12-10)
## Platform: x86_64-w64-mingw32/x64 (64-bit)
## Running under: Windows 8.1 x64 (build 9600)
## 
## locale:
## [1] LC_COLLATE=English_United States.1252 
## [2] LC_CTYPE=English_United States.1252   
## [3] LC_MONETARY=English_United States.1252
## [4] LC_NUMERIC=C                          
## [5] LC_TIME=English_United States.1252    
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] tidyr_0.3.1      knitr_1.11       lubridate_1.5.0  data.table_1.9.6
## 
## loaded via a namespace (and not attached):
##  [1] Rcpp_0.12.2      codetools_0.2-14 digest_0.6.8     chron_2.3-47    
##  [5] formatR_1.2.1    magrittr_1.5     evaluate_0.8     highr_0.5.1     
##  [9] stringi_1.0-1    rmarkdown_0.9    tools_3.2.3      stringr_1.0.0   
## [13] yaml_2.1.13      htmltools_0.2.6
```

