
# Known Issues

Adding a row, adding a column, or reopening a Google Sheet will recalculate all formulas.  
By design, Google Sheets recalculates all formulas every time you reopen a spreadsheet or change the inputs of a function.  
This can be frustrating if you're building a fairly large model with lots of API Calls.   
In these cases, we recommend creating a separate sheet that pulls in all the external data required and linking to the cells on a separate sheet. 
This is generally a good financial modeling practice to follow.  

Sorting a column will recalculate all formulas
Google Sheets (and spreadsheets in general) are not good at sorting columns that have cells with formulas.  
Before sorting, we recommend duplicating the sheet and unlinking the values.  


# Google Spreadsheet UrlFetch Quota

If you have a lot of API Call formulas in a sheet, you may run into a Google Sheets quota limit for UrlFetch Requests.  
This quota limits the number of data points that can be requested in a single day.   

Google places a 20,000 request limit (aka: urlfetch) for consumer gmail.com accounts.   
This limit can be increased to 100,000 requests if you have a G Suite account (listed as URL Fetch calls).   
https://developers.google.com/apps-script/guides/services/quotas


Google wants you to upgrade to a G Suite account so they don't leave us any options to bypass this limit on your behalf.   
If you're running into this limit, we recommend that you use our Excel add-on instead, which is not subject to request limits.  
https://github.com/Borsdata-Sweden/ExcelPlugin

  


