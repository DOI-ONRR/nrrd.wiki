# DAP-GA360 templates
If you have a DAP account, you can use these links to **import** our NRRD Portal reports (these are not direct links to the reports). Select **DOI Agency Profile** when prompted for a profile during the import process.

## Analytics Home
https://analytics.google.com/analytics/web/#/report-home/a33523145w60822123p65366693

## Dashboard Report
https://analytics.google.com/analytics/web/template?uid=h-yj6pjxSTGcA5RQjpELuw

## Custom reports
* NRRD Portal 1 (Page Views, Locations, Site Searches, Referring Pages, and Devices): https://analytics.google.com/analytics/web/template?uid=ow7Gt5STShCgAxTqkPXj9A
* NRRD Portal 2 (Landing Pages, Screen Sizes, and Browsers): https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw

## User segment
NRRD Users: https://analytics.google.com/analytics/web/template?uid=-W5xHZVNSZav4HM1xBw1xQ

## Requesting DAP access
DAP access request form: https://docs.google.com/forms/d/e/1FAIpQLSc002Xp2hMjH0KxzilzfKG-ei8TzHLK-uady-qQbbAZms7jNQ/viewform

# Instructions for updating the analytics page
We update the analytics page monthly.

## Users, sessions & page views
* Data is in the [NRRD Portal 1 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Page Views tab.  
* Chart is generated using the Page Views worksheet in [this spreadsheet (limited access)](https://doimspp.sharepoint.com/:x:/r/sites/NRRD/Shared%20Documents/General/NRRD/NRRD%20Metrics/Analytics/Analytics.xlsx?d=w973d5a24a1024345b500ce15fe21ecd9&csf=1&web=1&e=ajmjTF).
* In the excel, add in the month's: Page Views, Sessions, Totals Users.
* Make sure the chart in the Excel is updated to incorporate the most recent month's data.
* Take a screenshot of the chart and save the file as NRRD_Users.png and upload it to the [Analytics folder](https://github.com/ONRR/research/tree/main/nrrd-research/Analytics) in the research repo. That will update the chart on the analytics page.
* Then update the data in the markdown table on the [Analytics wiki page](https://github.com/ONRR/nrrd/wiki/Analytics).

## Monthly Dashboard Report
* Data is in the [Dashboard Report](https://analytics.google.com/analytics/web/template?uid=h-yj6pjxSTGcA5RQjpELuw).  
* Apply the [NRRD Users Segment](https://analytics.google.com/analytics/web/template?uid=-W5xHZVNSZav4HM1xBw1xQ) to the report and export it to pdf. 
* Save the file as nrrd_YEAR_MONTH.pdf, and upload it to the [Analytics folder](https://github.com/ONRR/research/tree/main/nrrd-research/Analytics) in the research repo.
* Add a row to the markdown table.

## Site Searches
* Data is in the [NRRD Portal 1 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Site Searches tab. 
* Add the top few search terms where there's a logical cutoff in the number of searches (often those with 2 or more result in fewer than 5 terms).

## Landing Pages 
* Data is in the [NRRD Portal 2 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Landing Pages tab. 
* Add the top 3 landing pages and their sessions for the month to the markdown table.


## Referring Pages
* Data is in the [NRRD Portal 1 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Referring Pages tab.  
* Add the top three landing pages with their associated sessions and sources to the markdown table.

## Devices
* Data is in the [NRRD Portal 1 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Devices tab.  
* Add a row with the percentages for desktop, tablet, and mobile to the markdown table.

## Browsers
* Data is in the [NRRD Portal 2 report](https://analytics.google.com/analytics/web/template?uid=I2CzY8x8TRCzNCspQRjJCw), Browsers tab. 
* Add Device Category as a Secondary Dimension (the control for this is in the table header). 
* Add any browsers over 1% to the table and bold any over 10%.

## Downloads
* This one's not in a report.  
* Add the [NRRD Users Segment](https://analytics.google.com/analytics/web/template?uid=-W5xHZVNSZav4HM1xBw1xQ). 
* Use the left nav to go to Behavior > Events > Top Events > Event Category
* Use the value from "Query data download link" for Query Downloads and use the value from "Downloads" for "Downloads from Downloads Page" 
* Add the counts for the files to the appropriate markdown tables.


# Requesting unsampled reports
If you need to get more than about 3 months of data (like when you want data for the whole fiscal year), Google Analytics samples the data. You know it’s sampling when the badge by the report title is yellow. If you mouse over the badge, it will tell you what percentage it’s bringing back.

 ![Image showing a yellow badge next to a report title with a hover dialog showing 37.78% of sessions.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/LowPercentage.png)

If the percentage is less than 100%, you will need to request an unsampled report. Sometimes on behavior reports, the badge is yellow, but the percentage is 100%. I’m not sure why it does this, but you do not need to run an unsampled report if the percentage is 100%.

![Image showing a yellow badge next to a report title with a hover dialog showing 100% of sessions.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/100Percent.png) 

To request an unsampled report:
1.	Make sure all of the rows are showing in the report using the drop-down in the bottom right.

![Image showing the number of rows to display at the bottom of a report. Shows 5000 visible of 2011 records.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/RowVisibility.png)

2.	Go to the Export menu in the top right and select Unsampled Report.

![Image showing the Export > Unsampled Report menu.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/Export.png) 

3.	I usually leave the default settings, but you may want to rename it to make it clear which report you’re generating. On multi-tab reports, it will only export the selected tab. Click on Request Unsampled and then wait for an email. It will take a few hours to send.

![Image of the dialog to request an unsampled report. Includes fields for Report name, Frequency, Report format, Notification, Meta data, Tokens required, Tokens used, and Completion estimate. Has buttons for Request Unsampled and Cancel.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/Request.png) 

You get an allotment of tokens to use, so it’s possible to run out, especially when generating all the reports at the end of the fiscal year. If you run out for a day, it will usually send the report the next day.

4.	You can check on the status of your unsampled reports on the Customization > Unsampled Reports page.

![Image of the Unsampled Reports page. Includes a table with columns for Title, Date Created, Status, and Creator.](https://github.com/ONRR/research/blob/main/assets/img/Analytics%20Wiki%20Instructions/Unsampled/Status.png)
 


