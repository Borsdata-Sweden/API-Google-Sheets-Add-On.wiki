## BD_KPI_SUMMARY(InstId; ReportType; Fixed)
Return table of reportdata and Kpis.   
Return global data if you have access.
Same data as you get from Borsdata Excel Export.  

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|3
ReportType|What report data is used for kpi calculation."year", "r12", "quarter"|yes|String|"year"
Fixed|Return Fixed number of history data.|no|number|1 to 100
Original|Return original report currency, 0=default |no|number|0,1 

### Sample Nordic
```
=BD_KPI_SUMMARY(3;"year")
```
Return table for ABB based on Year reports
```
=BD_KPI_SUMMARY(3;"r12";5)
```
Return table of last five, R12 reports for ABB. 

### Sample Global
```
=BD_KPI_SUMMARY(10214;"year")
```
Return table for Apple based on Year reports

