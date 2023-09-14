
# Börsdata Addon stops working

Try this,   
After each step - try the addon with a new sheet to see if this helps,

1. Logout your google account. Login again. 
2. Re-install the addon. Un-install and then Install Börsdata addon.
3. When addon is installed first time, you give permisson to access some security in Google.
You can try to remove this and then the addon will ask again the next time you use the addon. (See next)
 
> A known problem is if you are logged in on several google accounts.    
> Please logout all of them. Then only login on the account you like to use for sheets.



## If addon stops working you can try Remove Security Access and give new Access. (Try this if nothing else works)
When addon is installed first time, you give permission to access some security in Google.   
You can to remove this permission to Addon and then the Addon will ask for permission again the next time you use the addon.   
This updates your permission if Google made any changes.  

1. Click on "Manage your google account". to goto https://myaccount.google.com/
2. Security => Scrolldown to "Your connections to third-party apps and services".
3. You should find "Börsdata API Connector" in apps list. Click on it.
4. Click on "See details" button.
5. In the window "Access that you’ve given to Börsdata API Connector" => Click on "Remove Access" button.

This remove the security access you given to the addon. 
The addon will ask you again for new access the next time you use the addon. 
You need to approve new access. This update the access to the plugin.

## Some functions does not work?
If you have problem with a specific function. Try open a new sheet and see if the problem remain?      
There may be problem with your current Sheet that needs to be fixed.    
Else try logout or reinstall then addon. (See top of page)


# Recalculate of all formulas.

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

# Why is my sheet so slow ?
Google Sheets is running in browser. The browser is not a good place to make alot of processing of data so google built the system to process all data in the google cloud.
When you run a formula the calculation is not processed on your local computer, but sent to Google Cloud then then back to your browser.
The same happens when our addon calls our API to get data. Your browser sends request to Google Cloud and then Google Cloud sends request to Börsdata API that sends data to Google Cloud that process the data and then back to your browser.
This roundtrip takes time. Google Cloud can be slow. Börsdata API can be slow. Your computer, browser can be slow. There is many bottlenecks.    
BROWSER => GOOGLE CLOUD => BÖRSDATA API => GOOGLE CLOUD => BROWSER.  

> Excel pluging is faster because Excel plugin calls API directly to get data. 


 



  


