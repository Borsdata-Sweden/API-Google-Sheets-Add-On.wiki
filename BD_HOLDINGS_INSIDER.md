
## BD_HOLDINGS_INSIDER(InstId; RemoveRange)

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|3
RemoveRange|clear old data|no|string range|"A2:C100"

Get list of Insiders for one Instrument.  (Only NORDIC)

[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)



## Sample Nordic
```
=BD_HOLDINGS_INSIDER(24)
```
Return Axfood Insiders.

