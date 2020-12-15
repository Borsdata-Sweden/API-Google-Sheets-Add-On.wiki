
# Known Issues

Adding a column or row or reopening a Google Sheet will force a recalculate of all formulas.  
Google Sheets recalculates all formulas every time you reopen a spreadsheet or change the inputs of a function.  

This can be frustrating if you're building a fairly large model with lots of API Calls.   
You can try creating a separate sheet that links to the function data. 

Sorting a column will recalculate all formulas
Google Sheets (and excel) are not good at sorting columns that have cells with formulas.  
Before sorting, we recommend duplicating the sheet and unlinking the values.  


# Google Spreadsheet UrlFetch Quota limitation

If you have a lot of API Call formulas in a sheet, you may run into a Google Sheets quota limit for UrlFetch Requests.  
This quota limits the number of data points that can be requested in a single day.   

Google places a 20,000 request limit (urlfetch) for consumer gmail.com accounts.   
This limit can be increased to 100,000 requests if you have a G Suite account (listed as URL Fetch calls).   
https://developers.google.com/apps-script/guides/services/quotas

Google wants you to upgrade to a G Suite account. There is no option for us to bypass this limit on your behalf.    
If you're running into this limit, we recommend that you use our [Excel plugin](https://github.com/Borsdata-Sweden/ExcelPlugin) instead.   
Excel dont have any request limits.  

# Sharing Sheet is not allowed
This is by design.  
You cannot share a sheet with other users and give access to the API.
[read more](Sharing-Sheet-with-other-users)




  


