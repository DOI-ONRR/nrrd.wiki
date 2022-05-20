# Instructions for using the PowerBI Templates to check data

## Revenue
### 1. Access the tools you need to open .pbix files
To open any .pbix file to cross check data validation, download [**Microsoft Power BI Desktop**](https://www.microsoft.com/en-us/download/details.aspx?id=58494) and download the appropriate version for your computer. For Windows PC users, you will most likely need to download the PBIDesktopSetup for x64 platform (photo below). Currently, Power BI does not run on Mac OS devices.

<p align="center">
  <img src="https://github.com/ONRR/research/blob/c9e08522c3af0aff65733007f5682c8b1e60df82/assets/img/PowerBI_wiki/PBIDesktopSetup_DownExample.png" alt="PBI Setup Example"/>
</p>

If you need a quick and easy tutorial for installing and running Power BI, you can follow the following: [**Install and Run Power BI Desktop**](https://docs.microsoft.com/en-us/power-bi/fundamentals/desktop-getting-started#install-and-run-power-bi-desktop).

### 2. Navigating Power BI
Once you have Power BI desktop downloaded, you can get better acquainted with the basics of Power BI by using the general [**tutorial**](https://docs.microsoft.com/en-us/power-bi/fundamentals/desktop-getting-started). This should get you up to speed with everything.

The [**Connect to Data**](https://docs.microsoft.com/en-us/power-bi/fundamentals/desktop-getting-started#connect-to-data) section will be especially useful. 

### 3. Open a .pbix File 
Once you are comfortable with Power BI basics, you can start viewing any .pbix file by double clicking on the file that you saved within your computer. PowerBI templates are saved within the NRRD - Data folder on Microsoft Teams [here](https://teams.microsoft.com/_#/files/General?groupId=81f624a1-bcde-4f77-ba3b-69c787c88ed3&threadId=19%3A34f9f9ee6b0441dbacab56bfd552f819%40thread.skype&ctx=channel&context=PowerBI%2520Templates&rootfolder=%252Fsites%252FNRRD%252FShared%2520Documents%252FGeneral%252FNRRD%252FData%252FPowerBI%2520Templates). For a data validation template, you should see the following once it opens:

![](https://github.com/ONRR/research/blob/c070f5c2b54ac6eff41c37e0f07f40c1b1d6c749/assets/img/PowerBI_wiki/Data_validation_template.png)

#### 3.1 Types of Power BI Temples
So far, we have the following Power BI templates available:
* Revenue -  path within NRRD Data Folder [here](https://teams.microsoft.com/_#/files/General?threadId=19%3A34f9f9ee6b0441dbacab56bfd552f819%40thread.skype&ctx=channel&context=Revenue&rootfolder=%252Fsites%252FNRRD%252FShared%2520Documents%252FGeneral%252FNRRD%252FData%252FPowerBI%2520Templates%252FRevenue) 
* Production - path within NRRD Data Folder [here](https://teams.microsoft.com/_#/files/General?threadId=19%3A34f9f9ee6b0441dbacab56bfd552f819%40thread.skype&ctx=channel&context=Production&rootfolder=%252Fsites%252FNRRD%252FShared%2520Documents%252FGeneral%252FNRRD%252FData%252FPowerBI%2520Templates%252FProduction)
* Disbursements - path within NRRD Data Folder [here](https://teams.microsoft.com/_#/files/General?threadId=19:34f9f9ee6b0441dbacab56bfd552f819@thread.skype&ctx=channel&context=Disbursements&rootfolder=%252Fsites%252FNRRD%252FShared%2520Documents%252FGeneral%252FNRRD%252FData%252FPowerBI%2520Templates%252FDisbursements)

Each of these templates are located within specific folders and will have the corresponding excel file in it.

### 4. Navigating the data validation template
#### 4.1 Pages
* This template has two reports that are viewed as **Pages** at the bottom. For this example, we are viewing the Raw Data vs. Monthly Downloaded:

<p align="center">
  <img src="https://github.com/ONRR/research/blob/0f81849842f393371c1bdde60fe377ddab59c9dd/assets/img/PowerBI_wiki/Pages%20of%20the%20Template.png" alt="Pages Example"/>

* You can add new pages to your report by selecting "New Page" or the plus sign

<p align="center">
  <img src="https://github.com/ONRR/research/blob/6a13d48369745ef961e6239925a3b704e7f6980e/assets/img/PowerBI_wiki/Pages%20of%20the%20Template_New%20Page.png" alt="Add Page"/>


#### 4.1. Tables and Filters
There are two tables within this report example. Using filters, you will be able to validate raw data (Top Table) with downloaded data (Bottom Table).

Filters are found on both the left- and right-hand side 
* The filters on the left hand side (Web Downloaded Data) are connected to the downloaded Monthly Revenue (.CSV file)
* Filters on the right hand side (Raw Data) are connected to the raw revenue data for a specific month. From the photo below, the revenue data corresponds to the September 2021 (red box in the photo below)

![](https://github.com/ONRR/research/blob/7edc11d0c6e3bdc67941fd8ce1f3a005253b63f6/assets/img/PowerBI_wiki/Data_validation_template_RawData.png)


* To compare and validate two datasets, you will need to make sure the **Date** filter from Web Downloaded Data aligns with the specific raw monthly dataset. For the specific template we have, you need to set the dates to 9/1/2021 and 9/30/2021 (as in the photo below).

<p align="center">
  <img src="https://github.com/ONRR/research/blob/c60d7dd05f69ab692c7db4380b54109b4fc1c768/assets/img/PowerBI_wiki/Webdownloded%20Data%20September.png" alt="Example of Date Setting"/>
</p>

**User tip:** You will have to make sure that you clear the **Date** filter for web downloaded data as it can cause troubles adjusting dates when the data source is changed. Check **Section 5.1** for information on how to reset these filters.

#### 4.2. Fields
The **Fields** are found on the right of the page

<p align="center">
  <img src="https://github.com/ONRR/research/blob/084122494910fe303740f39783842e7b9a60aebf/assets/img/PowerBI_wiki/Data_validation_template_Fields.png" alt="Fields"/>
</p>

* You will see that there are 4 items within the **Fields** section. These correspond to the data sources that you have connected to. For this template, we have connected to 4 CSV files.
* You can further expand to explore each item by clicking on the **>** symbol immediately on the left of the item title. This will show each column that the CSV file has
<p></p>
<p align="center">
<img src="https://github.com/ONRR/research/blob/67ab35b7dc104bbf759725edefde28beb94cd90c/assets/img/PowerBI_wiki/Data_validation_template_ExpandedField.png
" alt=" Expanded Fields"/>
</p>

You can see what CSV columns you are using by clicking on the tables. For example, if you click on the top table of this report you can see that it is linked to the second item within the Fields section or the **"CSV Monthly Revenue - Downloaded Data"**.

<p align="center">
<img src="https://github.com/ONRR/research/blob/ac9734edda3b133136d484fa30567f0d5b4e11b4/assets/img/PowerBI_wiki/Data_validation_template_TableDataSource.png" alt="Table and Field Data Source"/>
</p>

#### 4.3. Viewing and Changing the Data Source
To change the source of **Downloaded** and **Raw Data**, you go to **File > Options and settings > Data source settings**

<p align="center">
<img src="https://github.com/ONRR/research/blob/08a51779165233b84dc99671b5b5eebf5ddc0bf8/assets/img/PowerBI_wiki/Data_validation_template_ChangeDataSource1.png" alt="Change Source Settings"/>
</p>

The order does not correspond to the order that you see in the Fields pane. However, for this example report the file names correspond to the names found in the Field:
* CSV Monthly Revenue - Downloaded Data.csv corresponds to the downloaded data file
* CSV Raw Data Monthly - Revenue for Portal.csv corresponds to the raw data file

You can change your data source by clicking on the file that you want to change, and then clicking on **Change Source**. This will prompt you to choose the file from your computer as needed. Following this, click on **Ok** and then **Close**. You will then need to **apply changes** and you will see this notice near the top of the Power BI report.

<p align="center">
<img src="https://github.com/ONRR/research/blob/4f764abcc7301276d835bf818a8272c99f39435a/assets/img/PowerBI_wiki/Data_validation_template_ApplyChanges.png" alt="Apply Changes"/>
</p>

#### 4.4. Using CTRL + Click to Activate Buttons or Select Multiple Attributes
##### 4.4.1 Buttons
* Within the **Production** Power BI template, there are two buttons (located top-right of the template) that correspond to "Monthly Production" and "Yearly Production", respectively. 
* To activate these buttons, you can hold down the control (CTRL) and click on the button. Make sure you are holding down the CTRL key.

##### 4.4.2 Rows in Tables + Charts
* To select more than one row in either a table, you do the same as in 4.4.1. You will need to hold down on the CTRL key and then click on the desired rows.
* For charts, do the same for each pie slice, line, or bar to highlight it.

### 5. Trouble-shooting common issues within the Power BI template
#### 5.1. Resetting Filters Using the Clear Selections Tool
* You will sometimes run into the issue of not being able to adjust specific **Dates** within the Web Downloaded filters section. This can occur at times when you switch data sources. This issue can be resolved using the **Clear Selections Tool** that is shaped like an eraser and found within the the top right-hand side of each filter. 
  
<p align="center">
<img src="https://github.com/ONRR/research/blob/21f8dc3aa86129a1ab4250feb0b6ce723ff4997a/assets/img/PowerBI_wiki/Data_validation_template_EraserTool.png" alt="Using the Eraser Tool" width="40%" height="40%"/>
</p>

* Once you click on **Clear Selections** the filter should reset and all dates available from the web-downloaded dataset you have connected to will be seen.

#### 5.2. What to do when Refreshing Data Fails Out
* At times when you refresh your data, you will get the following error window:
<p align="center">
<img src="https://github.com/ONRR/research/blob/44ff3ba8e933e3a7a94990ec329017a818345927/assets/img/PowerBI_wiki/Data_validation_template_FailedRefresh.png" alt="Failed Refresh"/>
</p>

* This usually happens whenever you open a Power BI template and you refresh data (in our case CSV files) that have paths from another user computer. In the photo above, we are missing **one** file that was intentionally moved from the original path to simulate this error case. Since the Power BI template is connected to 4 CSV files that may have relationships with each other, Microsoft Power BI will automatically flag this and show 4 errors. 
* From the photo above, we see that three of these errors are the same: "Loading blocked by failures with other queries." This is specifically referring to the second error "Could not find file ..[file path]". This second error refers to a file that is not found within your computer. 
* A failed refresh could easily be resolved by closing the error window and making sure you download the example datasets within the NRRD - Data folder on Microsoft Teams [here](https://teams.microsoft.com/_#/files/General?groupId=81f624a1-bcde-4f77-ba3b-69c787c88ed3&threadId=19%3A34f9f9ee6b0441dbacab56bfd552f819%40thread.skype&ctx=channel&context=PowerBI%2520Templates&rootfolder=%252Fsites%252FNRRD%252FShared%2520Documents%252FGeneral%252FNRRD%252FData%252FPowerBI%2520Templates) and change the **data source** by following the steps in **Section 4.3**.
* If you have already downloaded the example datasets and changed the data source, check whether you have moved the file to another location within your computer. For this example error, the file was moved from **Downloads** to **Desktop**. 

<p align="center">
<img src="https://github.com/ONRR/research/blob/fd3b21231339c81c6a57449b91932e854954614c/assets/img/PowerBI_wiki/Data_validation_template_FileErrorDownload.png" alt="Download Path" width="800" height="500"/>
</p>

* Here, we will need to update the data source settings as in **Section 4.3** by making sure the **file path** to the file routes to the Desktop. We do this by clicking on **Browse** and searching for the appropriate file. Once this is fixed, click on **Apply Changes**.
<p align="center">
<img src="https://github.com/ONRR/research/blob/31c64c42e0cf2223736702559bd0c60331a5f72c/assets/img/PowerBI_wiki/Data_validation_template_FileErrorDesktop.png" alt="File Path Changed" width="800" height="500"/>
</p>

### 6. Data Validation
Data Validation using Power BI templates is simple. Update the data source for both **Downloaded** and **Raw** revenue data, respectively. Follow the corresponding checklist for revenue datasets and start comparing.

## Disbursements
### 1. Follow steps 1 - 3
You should view a similar display of Power BI as shown below:
<p align="center">
***INSERT 1st pic here***
<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture1.png" alt="File Path Changed" width="800" height="500"/>
</p>

### 4. Navigating the data validation template
#### 4.1 Pages
* This template has one report that are viewed as **Pages** at the bottom. 

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture2.png" alt="File Path Changed" width="800" height="500"/>
</p>

* You can add new pages to your report by selecting "New Page" or the plus sign.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture3.png" alt="File Path Changed" width="800" height="500"/>
</p>

#### 4.2 Tables and Filters
There are two tables within this report example. Using filters, you will be able to validate downloaded data (Top Table) with raw data (Bottom Table).

Filters are found on both the left- and right-hand side:
* The filters on the left-hand side (Web Downloaded Data) are connected to the downloaded monthly_disbursements (.CSV file) which can be obtained from: https://revenuedata.doi.gov/downloads/disbursements-by-month/
* Filters on the right hand side (Raw Data) are connected to the raw revenue data for a specific month. From the photo below, the revenue data corresponds to the January 2022.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture4.png" alt="File Path Changed" width="800" height="500"/>
</p>

* To compare and validate two datasets, you will need to make sure the **Date** filter from Web Downloaded Data aligns with the specific raw monthly dataset. For the specific template we have, you need to set the dates to 1/1/2022 and 1/31/2021 (as in the photo below).

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture5.png" alt="File Path Changed" width="800" height="500"/>
</p>

**User tip:** You will have to make sure that you clear the **Date** filter for web downloaded data as it can cause troubles adjusting dates when the data source is changed. Check **Section 5.1** for information on how to reset these filters.

#### 4.3 Fields
The **Fields** are found on the right of the page:
<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture6.png" alt="File Path Changed" width="800" height="500"/>
</p>

* You will see that there are 2 items within the **Fields** section. These correspond to the data sources that you have connected to. For this template, we have connected to 2 CSV files.
* You can further expand to explore each item by clicking on the > symbol immediately on the left of the item title. This will show each column that the CSV file has:

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture7.png" alt="File Path Changed" width="800" height="500"/>
</p>

You can see what CSV columns you are using by click on the tables. For example, if you click on the top table of this report you can see that it is linked to the second item within the Fields section or the **"CSV Monthly Revenue - Downloaded Data"**.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture8.png" alt="File Path Changed" width="800" height="500"/>
</p>


#### 4.4 Viewing and Changing the Data Source
To change the source of **Downloaded** and **Raw Data**, you go to **File > Options and settings > Data source settings**.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture9.png" alt="File Path Changed" width="800" height="500"/>
</p>

The order does not correspond to the order that you see in the Fields pane. However, for this example report the file names correspond to the names found in the Field:

* CSV Monthly Revenue = monthly_disbursements_downloaded_data (jan).csv
corresponds to the downloaded data file.

* CSV Raw Data Monthly = web_upload_disbursements_raw (jan) .csv 
corresponds to the raw data file.

You can change your data source by clicking on the file that you want to change, and then clicking on **Change Source**. This will prompt you to choose the file from your computer as needed. Following this, click on **Ok** and then **Close**. You will then need to **apply changes** and you will see this notice near the top of the Power BI report.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture10.png" alt="File Path Changed" width="800" height="500"/>
</p>

### 5. Trouble-shooting common issues within the Power BI template
#### 5.1 Resetting Filters Using the Clear Selections Tool
* You will sometimes run into the issue of not being able to adjust specific **Dates** within the Web Downloaded filters section. This can occur at times when you switch data sources. This issue can be resolved using the **Clear Selections Tool** that is shaped like an eraser and found within the top right-hand side of each filter.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture11.png" alt="File Path Changed" width="800" height="500"/>
</p>

* Once you click on *Clear Selections* the filter should reset and all dates available from the web-downloaded dataset you have connected to will be seen.

#### 5.2 Resetting Filters Using the Reset Button
* Toggling different the dates or other filters can produce different numbers between the bottom and top tables. A simple quick fix would be to click the yellow reset view button at the top right corner to revert to the original filtered view.

<p align="center">
<img src="https://github.com/ONRR/research/blob/7afeee46a0809d2547b72447645edf2112027528/assets/img/PowerBI_wiki/Picture12.png" alt="File Path Changed" width="800" height="500"/>
</p>

#### 5.3 What to do when Refreshing Data Fails Out
* Follow steps 5.2 and 6 from the **Revenue** section as needed to resolve any issues. Follow 5.2 while considering the file names mentioned in this section or as applicable in the manner that the user has placed the files’ location/file names in their own pc.

* **Note:** You’ll likely see two flags since there are only two CSV files in this Disbursements Power BI template and section.
### 6. Data Validation
* Follow step 6 from the **Revenue** section as needed to resolve any issues while considering relevant files/applicable buttons.
