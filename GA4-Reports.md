# DAP - GA4 reports for [revenuedata.doi.gov](https://revenuedata.doi.gov/).

* Navigate to the "Explore" section of Google Analytics.
* Make sure you are in the "ONRR: Open Data, Design, & Development" property
* Within this property, you will see a shared exploration titled "NRRD Monthly Analytics"
* Click on this "NRRD Monthly Analytics" exploration to view the monthly analytics. 
* Be sure to update the date range to the correct month.

## Exploration details

Below is a table showing the details of the analytics we pull every month. Each metric is within a separate tab of the exploration.

**Metric**|**Rows**|**Columns**|**Values**|**Filters**
:-----:|:-----:|:-----:|:-----:|:-----:
Pageviews, Sessions, Users|Landing page + query string| |Views, Sessions, Total users|Hostname contains revenuedata.doi.gov
Site Searches|Event Name & Search Term| |Event Count|Hostname contains revenuedata.doi.gov; Event name exactly matches view\_search\_results
Landing Page|Landing page + query string| |Sessions|Hostname contains revenuedata.doi.gov
Referring Pages|Page Referrer & Landing page + query string| |Sessions, Entrances|Hostname contains revenuedata.doi.gov
Devices|Device Category| |Total Users, Sessions|Hostname contains revenuedata.doi.gov
Browsers|Browser & Device Category| |Total Users, Sessions|Hostname contains revenuedata.doi.gov
Downloads|Hostname & File Name| |Event Count|Hostname contains revenuedata.doi.gov; Event name exactly matches file_download
Outbound Links|Event Name & Outbound & Hostname & Link URL| |Event Count|Hostname contains revenuedata.doi.gov; Event name exactly matches click

## Notes on specific metrics

DAP is constantly improving GA4, and GA4 is still in beta. Some of our GA4 metrics still need improvement. Here are details.

* **Site Searches:** I believe DAP has fixed the issue here. I can now get data within ODDD and DOI Agency profiles. All totals are very close, but some search terms differ from UA results.
* **Downloads:** The document results look accurate, but event counts differ from UA. Need to follow up with DAP.
* **Outbound Links:** The outbound link results look accurate, but event counts differ from UA. Need to follow up with DAP.