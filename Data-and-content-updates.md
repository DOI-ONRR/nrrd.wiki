## How to upload monthly datasets

The Revenue, Disbursement, and Production data are updated on a monthly basis. This section provides directions for properly uploading the data. We track our [monthly date release schedule](https://doimspp.sharepoint.com/:x:/s/NRRD/EbG19NZ56CxKmVTwlui8BRQBVoKUdPXYGI8ZM8XpvVM-vg?email=Lindsay.Goldstein%40onrr.gov&e=YAXOxh) in an excel sheet as well.

When making regular updates to monthly data sets, use the Github issue label "Maintenance".

1. The Open Data, Design and Development (ODDD) Team will receive an email from DORC (or other respective group) with the new monthly data attached as an Excel document.
1. Save this original excel file from the email in Teams folder (General > NRRD > Data)
1. Save the file as .CSV onto your computer. 
   * Rename this file to match the monthly .CSV files located at GitHub\nrrd\database\static\csv.
      * REVENUE TROUBLESHOOTING: 
          * There is no need to rename the file. You will be moving that new monthly file into the location above at a later step. 
          * Make sure the revenue value column is formatted as a number (not currency) without commas and a negative sign for negative numbers instead of parentheses. 
          * Make sure that "Federal" listed in the land class column for "Not Tied to a Lease" land category columns.
          * Make sure Column B is titled "Land Class Code" and not something else
      * DISBURSEMENTS: delete the first row in the file and change the column name from "state name" to "state".
   * The file needs to be saved as a .CSV and NOT an Excel workbook for the upload.
   * Open the .CSV file in notepad. Check to make sure there are no extra commas at the end of the data/document. If there are extra commas, delete them and save the document. (These commas can prevent the data from properly uploading.)
1. Open up GitHub desktop:
   * navigate to the NRRD Repository, 
   * make sure your current branch is "Dev", and 
   * refresh the repository by clicking "Fetch origin" to make sure it is updated before adding new information.
1. If this is the first new data set in this release, create a new branch in Github desktop. If there is already an existing pull request, then open that pull request and make your changes directly within that pull request. We want all of our data changes for each release to be within one branch and pull request. By working from the existing pull request, you are also working within the branch that was created for that pull request. 
   * Give the branch a simple but descriptive name like "upload monthly data"
1. Within GitHub desktop, click:
   * Repository > Show in explorer > database > Static > csv > choose correct folder (revenue, production, or disbursements)
1. Overwrite the existing .CSV file located at GitHub\nrrd\database\static\csv with your new file.
   * Make sure your new file name matches the monthly .CSV files located at GitHub\nrrd\database\static\csv.
   * If the file names are the same, you can copy+paste the new .CSV file into the appropriate folder to overwrite the older one.
      * REVENUE: for revenue, you just need to copy+paste the new monthly file in the location above. No need to rename it for overwrite.
1. Within GitHub desktop, click:
   * Repository > Show in explorer > database > changelog > changelog-data > choose correct .yaml file (revenue, production, or disbursements).
   * Open the .yaml file in VSCode.
   * Update the ID. Example: "production-monthly-YY-MONTH".
   * Update the author to your name.
   * For disbursements, make sure that you update the year parameter when you are changing fiscal years. Example: "CALL load_disbursement_monthly(YYYY)"
   * For revenue, make sure to rename the file with the latest monthly .csv file name.
   * Remember to save your work!
1. Then, you need to commit. 
   * In summary section of the Commit in GitHub desktop, write a brief description such as "uploaded monthly disbursements."
1. TO UPDATE FACT SHEET: Within GitHub desktop, click:
   * Repository > Show in explorer > nrrd > src > compontents > fact sheet > FactSheetBanner.js.
   * Open the .jsfile in VSCode.
   * Update the date published for the fact sheet at the bottom of the file. 
   * Remember to save your work!
1. TO UPDATE WHAT'S NEW: Within GitHub desktop, click:
   * Repository > Show in explorer > nrrd > src > compontents > section > ReleaseDetails > ReleaseDetails.js
   * Open the .jsfile in VSCode.
   * Update the links to the relevant links that have been updated with this release. 
   * Remember to save your work!
1. Hit the commit button and create a Pull Request. If you are committing to an existing pull request, it will append the new information. You will use the same preview link to see your updates. 
1. For Pull Requests:
   * For these monthly data uploads, we usually do one monthly Pull Request for all the uploads.
   * Remember your Branch Name - you will need it to fill out the Pull Request.
   * Include the appropriate checklist (those listed below on this page in the appendix) in the Pull Request description, or as a comment.


## How to upload annual Federal Sales data

1. The Open Data, Design and Development (ODDD) Team will receive an email from DORC with the new annual data attached as an Excel document.
2. Save this original excel file from the email in Teams folder (General > NRRD > Data)
3. Save the file as .CSV onto your computer as federal-sales.csv
   * Rename this file to match the monthly .CSV files located at GitHub\nrrd\database\static\csv.
   * The file needs to be saved as a .CSV and NOT an Excel workbook for the upload.
4. Open up GitHub desktop:
   * navigate to the NRRD Repository, 
   * make sure your current branch is "Dev", and 
   * refresh the repository by clicking "Fetch origin" to make sure it is updated before adding new information.
Optional: If this is the first new data set in this release, create a new branch in Github desktop. If there is already an existing pull request, then open that pull request and make your changes directly within that pull request. We want all our data changes for each release to be within one branch and pull request. By working from the existing pull request, you are also working within the branch that was created for that pull request. 
   * Give the branch a simple but descriptive name like "federal sales"
5. Within GitHub desktop, click:
   * Repository > Show in explorer > database > Static > csv > choose correct folder (revenue, production, or disbursements)
6. Overwrite the existing .CSV file located at GitHub\nrrd\database\static\csv with your new file.
   * Make sure your new file name matches the monthly .CSV files located at GitHub\nrrd\database\static\csv.
7. Open the federal_sales_notes csv file in the GitHub\nrrd\database\static\csv\data_dictionary folder and update the date the data was pulled. DORC will provide this information.
8. Manually update the date on the GitHub\nrrd\src\pages\downloads\federal-sales.mdx and GitHub\nrrd\src\pages\downloads\index.mdx files
9. Open up the yaml file in GitHub\nrrd\database\changelog\changelog-data\sales.yaml
   * Update the ID. “sales-MON-YYYY”
   * Update the author to your name.
   * Remember to save your work!
10. Then, you need to commit. 
   * In summary section of the Commit in GitHub desktop, write a brief description such as "uploaded federal sales."
11. Hit the commit button and create a Pull Request. If you are committing to an existing pull request, it will append the new information. You will use the same preview link to see your updates. 
12. For Pull Requests:
   * For data uploads, we usually do one monthly Pull Request for all the uploads.
   * Remember your Branch Name - you will need it to fill out the Pull Request.
   * Include the federal sales checklist in the Pull Request description, or as a comment.


## How to upload OGOR-B data

This dataset will be updated on a monthly bases. Below are directions for properly uploading the data.

1. The Open Data, Design and Development Team will receive an email from DORC with the new monthly data attached as an Excel document.
2. Save this original excel file from the email in Teams folder (General > NRRD > Data)
3. Save the file onto your computer. 
4. Open up GitHub desktop:
   * navigate to the NRRD Repository, 
   * make sure your current branch is "Dev", and 
   * refresh the repository by clicking "Fetch origin" to make sure it is updated before adding new information
5. Create a new branch in Github desktop. * Give the branch a simple but descriptive name like "upload monthly data"
6. Within GitHub desktop, click:
   * Repository > Show in explorer > Static > downloads > OGOR-B 
![image](https://user-images.githubusercontent.com/40175688/200330132-b44963e5-d8b0-4a32-b0f8-cab8e2b6cdbd.png)

7. Copy and paste only the new data to both the excel version of the file titled 'OGORB" and to the csv version of the file called "OGORBcsv"
![image](https://user-images.githubusercontent.com/40175688/200330277-865def38-9657-446f-afc3-0fa8d90630a5.png)

8. Go to atom then go to src > pages > downloads > production-by-disposition.mdx and update the date with the most recent month and go to file > save. 
![image](https://user-images.githubusercontent.com/40175688/200331342-38a0b88c-016b-41ff-bca6-06706253e55d.png)

9. Then, you need to commit. 
   * In summary section of the Commit in GitHub desktop, write a brief description such as "uploaded Nov OGOR B data"

10. Hit the commit button and create a Pull Request. 

**NOTE: The OGOR-B hyperlink in the Download Data section will give you a 404 error in your preview. The updates must be in dev before you can check the hyperlink and download the data.**

## Troubleshooting for specific datasets

Some datasets, especially ones that we only get yearly, will have unique issues that need resolving. This is where we compile known issues in hopes that it will help us resolve problems for the next year.

For data issues that are beyond the scope of regular data updates, including troubleshooting, add the label "Data Management" to your Github issue.

### Production - Calendar Year

Here are issues found in previous CY Production datasets:
* Within the "Product" column, make sure the units are with the product name. 
    * For example, make sure the products say "Clay (ton)" instead of just "Clay". In the CY24 datasets, none of the units were included and we had to manually add them in for each product.
* Within the "Product" column, make sure there are no commas within the geothermal product lines.
    * For example, make sure geothermal products are listed like "Geothermal - direct use - millions of gallons (mgal)" and NOT "Geothermal - direct use, millions of gallons (mgal)"
* Also for geothermal products, make sure it's "Direct Use" not "Direct Utilization" for consistency.
* Check to see if "Geothermal - direct use - millions of pounds (mlb)" is present in the dataset. In CY24, this product was incorrectly reported. If present, check with DORC-DISC-RV to verify that it is indeed correct.


### Production - Fiscal Year

Here are issues found in previous FY Production datasets:
* As of FY21, this datasets now includes all of OGOR-B. This means that DORC converted their old data system to OGOR-B data and had to create a new pull utilizing SAS. They are working out the bugs of this new pull.
* When we get the new dataset, we need to make sure that the data is properly 'rolled up'. Meaning, there should only be one line item per commodity per location per year. If for example, you see multiple line items for oil in the Gulf of Mexico in a given year, the data is not properly rolled up. If the data is not rolled up, we need to go back to DORC and request a new dataset.
* The volumes now include those with 0. When exporting from SAS to excel, these 0s in the volume column turn into " - ". If these " - " are present, you need to format the volume cells to be numbers with no decimal places.
* In the FY22 dataset, we found the "Santa Barbar" County misspelling. We notified DORC and they should fix it for next year. Check the new dataset to make sure it's been corrected. If it hasn't, you can correct it in you dataset before uploading it to a PR.
  * You can use the following formula in excel to compare county spelling differences between the live data and raw data: =TRIM(SUBSTITUTE(A2,B2,""))
* Make sure that the 'land class' and 'land category' columns are in the correct location in the dataset given to us by DORC. It should match the order within the CSV file the following location "Repository > Show in explorer > database > Static > csv > production > fiscal_year_production.csv". When you copy+paste the new data to this CSV file, make sure you keep the column order present.

### Revenue - Federal Revenue by Company

Here are issues found in previous CY Federal Revenue by Company datasets:
* All updates are to be made in the CSV file located at: "Repository > Show in explorer > database > Static > csv > federal_revenue_by_company_CY20##.CSV"
* Before adding in the new data, make sure the dataset DORC sent does not have any $0.00 or blank cells in the revenue column. If it does, confirm with DORC that it is ok to delete these line items.
* In the new dataset, also make sure that the revenue agency types all have spaces between the dashes. For example, it should be "ONRR - Royalties" and not "ONRR-Royalties". If there are no spaces in between the dashes, use Excel's find and replace to make sure all agency type names are corrected.
* This file name (federal_revenue_by_company_CY20##.CSV) needs to be updated to reflect that the most recent CY.
* Within this file, remove the old CY data, and replace it with the newest CY data only. Make sure that the column headings do not change.
* Update the revenue-by-company.yaml file at "nrrd\database\changelog\changelog-data" to have the new CY file name.

### Revenue true-up

Every year, DORC sends us a revenue true-up file from the previous several years.
* Create and publish a new branch for this revenue true-up.
* At GitHub\nrrd\database\static\csv\revenue, be sure to remove any individual monthly revenue files that this true-up is replacing first.
* After those individual files are removed, open the "Jan 2005-Oct 2022 Revenues for NRRD_CSV" file.
* Within this file, delete out the months that the new true-up is updating.
* Then, add in the new data to this file. 
* Make sure the entire revenue column is formatted as a number, NOT as a currency (this was an issue with the 2023 dataset).
* In the 2024 dataset, several counties were misspelled in the raw data from DORC. Check the spelling of the following counties: Pointe Coupee (misspelled Point Coupee and Pt Coupee), East Baton Rouge (misspelled E Baton Rouge), Golden Valley (misspelled Golden Valle), St. Charles (misspelled St Charles), St. Clair (misspelled St Clair).
  * You can use the following formula in excel to compare county spelling differences between the live data and raw data: =TRIM(SUBSTITUTE(A2,B2,""))

The following query was used to identify the problematic locations:
```
SELECT DISTINCT county_code_desc,
  fips_code
FROM monthly_revenue_elt e
WHERE NOT EXISTS (
  SELECT 1
  FROM LOCATION l
  WHERE land_class = e.land_class_code
    AND land_category_code_desc = land_category
    AND e.state = l.state
    AND county_code_desc = county
    AND e.fips_code = l.fips_code
    AND agency_state_region_code_desc = offshore_region);
```
* Check to make sure all data is present before saving the file.
* Save the file, then rename the file to have the most recent month in the file name. (Jan 2005-MONTH YEAR Revenues for NRRD_CSV.csv)
* At GitHub\nrrd\database\changelog\changelog-data, open the "revenue-true-up.yaml" file. Update the file name to match the .csv file name in the previous step. Also update the ID (revenue-true-up-2024) and author appropriately. Save this file.
* Create the PR.

## Manual updates to the Coal Excise Tax webpage (to be done each fiscal year)
The [Coal Excise Tax](https://revenuedata.doi.gov/how-revenue-works/coal-excise-tax) webpage contains a data table within the .mdx file that we manually update for each fiscal year (FY). The data is from the [IRS](https://www.irs.gov/statistics/soi-tax-stats-excise-tax-statistics).
* Open the coal-excise-tax.mdx file located at GitHub\nrrd\src\pages\how-revenue-works.
* Copy the latest table entry and paste it directly below. 
  * Update the new table entry to the correct new FY.
* To update the table entry with the newest FY excise tax statistics, go to https://www.irs.gov/statistics/soi-tax-stats-excise-tax-statistics.
* Download the Excel that contains the latest FY data.
* Within the Excel, scroll down to the coal entry.
  * For Surface mined, sum the "At 4.4 percent of sales price" and "At $0.55 per ton" entries. Add that summed value to the "Surface mining" column of the .mdx table.
  * For Mined underground, sum the "At 4.4 percent of sales price" and "At $1.10 per ton" entries. Add that summed value to the "Subsurface mining" column of the .mdx table.
  * For a total, sum together the surface and subsurface columns. Add that summed value to the "Total" column of the .mdx table.
* Save the .mdx file and include it in your PR.