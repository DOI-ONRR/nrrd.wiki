We aim to release changes to the [live site](https://revenuedata.doi.gov/) once a sprint, with rare [ad hoc releases](https://github.com/ONRR/nrrd/wiki/Releasing-changes-to-production/#ad-hoc-or-emergency-releases) as necessary. This generally follows a pretty simple process.

### Regular releases 

For our regular releases, we follow this process:

1. Before starting the release process, make sure any PRs that should be part of the release are merged into `dev`.
2. Create a branch for release-releated changes by updating the version in the `gatsby-config.js` file and updating the what's new section in the `WhatsNew.js` file.
Refer to the current version and the [Semantic Versioning Site](https://semver.org/) to determine which version number to use. Here are some examples from our site that relate to the semantic versioning:
     - A bug with icon presentation in IE 11 would be a patch. 
     - A routine data update would be a minor version.
     - Re-branding the website from USEITI to NRRD was a major version.
3. Open a PR with the release changes branch and assign a team member to review it. Once it has been reviewed, merge this PR to `dev`.
4. Open a PR from `dev` to `master`(usually done by the product manager or someone acting in that role).

![interface to select a release from dev into master](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/pr-dev-master.PNG)

5. Fill in the PR description with a list of major changes in that release as well as a preview link. 

![Template for release description in pull request](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/pr-release-description.PNG)

6. Draft [a new release](https://github.com/onrr/doi-extractives-data/releases), drawing heavily from your list of changes/issues in your release PR.
     - Fill in the box for tag version with a “v” and your release number (no spaces). 
     - Select master for the target branch. This is the branch where the release will be published.
     - Fill in the version number (with a “v”) and the date for the release title.
     - Save the release as a draft.

![Tab layout showing placement and number of releases](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/release-tab.PNG)

7. Use the [Preview link for the dev branch](https://dev-nrrd.app.cloud.gov/) to carefully review the site and make sure only the expected things have changed.
     - It can be helpful to have the live site open in another window for visual regression testing.
     - Check different layouts and interactions
     - Make sure data is still present and unchanged (or changed only in expected ways).

8. Based on their knowledge and skill sets, assign at least two other team members to review the PR.

9. The assigned team members should review changes, commits, and the preview to make sure everything looks as expected.

10. Once the assigned team members have reviewed and approved the PR, the product manager – or the team member acting in that capacity – will review and merge the PRs to the live site.

![Pull request merge button](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/merge-button.PNG)

11. Publish the draft GitHub release that you set up in step 5.

![Release interface to describe this release](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/release.PNG)

12. Make sure Federalist successfully built the site and verify that the changes are live as expected (can take 5-10 minutes).

![Federalist build confirmation panel](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/federalist-build.PNG)

### Celebrate!

![An emoji corgi parade to celebrate](https://github.com/ONRR/doi-extractives-data/blob/research/assets/img/pullrequests/corgi-parade.PNG)

## Ad Hoc or Emergency Releases

Occasionally, we may have a situation, such as an urgent bug fix or data update, that necessitates an ad hoc release. If we have an urgent PR that needs to be released directly into production without going through the process of reviewing and merging all commits in dev, the product manager or a person acting in that capacity will decide to do an ad hoc release. In this case, we will follow the procedures for a release, with these key changes:
1. Change the version number in `gatsby-config.js` and **use the branch that needs to be released** for this change. 
2. Set the PR up to go from your current branch directly into `master`.
3. Use the Federalist preview link for your branch to carefully review the site and make sure only the expected things have changed.
4. Assign at least two other team members to review the PR:
     - Code-related changes **must** have the developer and/or content strategist review them.
     - Content-related changes **must** have the content strategist, product manager, or program analysts review them.
     - PRs related to new designs **must** have the user experience designer review them (although these PRs probably will not be urgent and should just go through the normal release process).
     - Visual design-related PRs **must** have the content strategist or user experience designer review them.

## How to upload monthly datasets

The Revenue, Disbursement, and Production data are updated on a monthly basis. Below are directions for properly uploading the data.

1. The Data Display Team will receive an email from DORC (or other respective group) with the new monthly data attached as an Excel document.
1. Save this original excel file from the email in Teams folder (General > NRRD > Data)
1. Save the file as .CSV onto your computer. 
   * The file needs to be saved as a .CSV and NOT an Excel workbook for the upload.
   * Open the .CSV file in notepad. Check to make sure there are no extra commas at the end of the data/document. If there are extra commas, delete them and save the document. (These commas can prevent the data from properly uploading.)
1. Open up GitHub desktop:
   * navigate to the NRRD Repository, 
   * make sure your current branch is "Dev", and 
   * refresh the repository by clicking "Fetch origin" to make sure it is updated before adding new information
1. If this is the first new data set in this release, create a new branch in Github desktop. If there is already an existing pull request, then open that pull request and make your changes directly within that pull request. We want all of our data changes for each release to be within one branch and pull request. By working from the existing pull request, you are also working within the branch that was created for that pull request. 
   * Give the branch a simple but descriptive name like "upload monthly data"
1. Within GitHub desktop, click:
   * Repository > Show in explorer > database > Static > csv > choose correct folder (revenue, production, or disbursements)
1. Copy and past new data (from the new .CSV file you previously saved to your computer) to existing .CSV file if you're uploading monthly disbursement (most recent month) or monthly production (Jan 2008 - most recent month). Save the file.
   * Note: For monthly revenue data, you just need to copy the entire .CSV file over to the folder. There is no need to copy+paste new data into an existing .CSV file.
1. Then, you need to commit. 
   * In summary section of the Commit in GitHub desktop, write a brief description such as "uploaded monthly disbursements"
1. Hit the commit button and create a Pull Request. If you are committing to an existing pull request, it will append the new information. You will use the same preview link to see your updates. 
1. For Pull Requests:
   * For these monthly data uploads, we usually do one monthly Pull Request for all the uploads.
   * Remember your Branch Name - you will need it to fill out the Pull Request.
   * Include the appropriate checklist (those listed below on this page in the appendix) in the Pull Request description, or as a comment.


## Appendix: things to check while reviewing changes

**For all of the things below, compare against the live site, looking for NEW issues or bugs introduced with the in-review PR.** If you notice additional bugs that are shared between the live site and new PR, those don't need to be resolved before merging — open a new GitHub issue to describe the issue, and prioritize it for future sprints.

Navigate between pages
- [ ] Check several types of location profile page to ensure data and liquid templates are working as expected
- [ ] Check links are working correctly
- [ ] Check drop downs menu and validate they work 

Text
- [ ] No misspelling
- [ ] Correct spacing
- [ ] Correct format
- [ ] Accurate dates displayed

Maps
- [ ] Appears on the page
- [ ] Shaded correctly
- [ ] Hover behavior works
- [ ] county/offshore area maps: hover behavior and do detail tables open

Data 
- [ ] Review 1 verified 5-10 sample lines of data--against source data and relevant charts (Assigned commodities)
- [ ] Review 2 verified 5-10 sample lines of data--against source data and relevant charts (Assigned commodities)

Bar Charts
- [ ] Hover behavior is working 
- [ ] Data displayed is correct
- [ ] Chart changes if you select yearly or monthly

Check all browsers
- [ ] Chrome
- [ ] Internet Explorer
- [ ] Safari
- [ ] Firefox
- [ ] Edge

Check all devices
- [ ] Dell Laptop
- [ ] Chromebook
- [ ] Macbook
- [ ] iPad
- [ ] iPhones
- [ ] Samsung phones

Check all responsive breakpoints
- [ ] < 480 px (switches to one-column layout)
- [ ] 600 px (changes bar chart layout from three column to accordion with one column)
- [ ] 768 px (converts side navigation from separate column to the right to a select list)
- [ ] > 768 (full site layout)

## Updating Data files

Use the following checklist to check features on the website when updating data files.

**Production Monthly** 

- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Homepage - Yearly Breakdown
- Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year.
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Commodity - Oil (bbl)
    - [ ] Commodity - Gas (mcf)
    - [ ] Commodity - Coal (tons)

Homepage - Monthly Breakdown
- Select a month and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent month. Be sure to verify negative numbers are correct if applicable
    - [ ] Period - Most recent 12 months
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Commodity - Oil (bbl)
    - [ ] Commodity - Gas (mcf)
    - [ ] Commodity - Coal (tons)

Homepage - Source File
- [ ] Check source file links are correct.

Query Data - In the 'Period' category, filter to 'Monthly' and check the following:
- [ ] One Land Type filter
- [ ] One State
- [ ] One Offshore Region
- [ ] One to three Products
- [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel

Monthly Snap Shot
- [ ] Check graphs match homepage

**Production Calendar Year or Fiscal Year**
	
- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Explore Data - Map and Detail Card 
- Select a year and select a state with data, verify information on the detail cards are correct as well as the Production Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected
 
- Select a year and select a county with data, verify information on the detail cards are correct as well as the Production Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected.
 
- Select a year and select an offshore area, verify information on the detail cards are correct as well as the Production Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected.
 
- [ ] Select a state and county without data and verify the expected information is displayed.
- [ ] Add Nationwide Federal Card and verify the expected information is displayed.
- [ ] Add Native American Card and verify the expected information is displayed.

Explore Data - Nationwide Production Summary and Top Nationwide Locations
- Verify breakdowns by production type and source are correct as well nationwide locations for the conditions below.
    - [ ] Not current Calendar Year
    - [ ] Current Calendar Year
    - [ ] Not current Fiscal Year
    - [ ] Current Fiscal Year

Query Data, in the 'Period' category, filter to either 'Calendar Year' or 'Fiscal Year' and check the following:
- [ ] One Land Type filter
- [ ] One State
- [ ] One Offshore Region
- [ ] One to three Product
- [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel

**Revenue Monthly** 	

- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Homepage - Yearly Breakdown
- Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year.
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Breakout - Source
    - [ ] Breakout - Revenue Type
    - [ ] Breakout - Commodity
 
Homepage - Monthly Breakdown
- Select a month and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent month. Be sure to verify negative numbers are correct if applicable
    - [ ] Period - Most recent 12 months
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Breakout - Source
    - [ ] Breakout - Revenue Type
    - [ ] Breakout Commodity
 
Homepage - Source File
- [ ] Check source file links are correct.
 
Query Data - In the 'Period' category, filter to 'Monthly' and check the following:
   - [ ] One Land Type filter
   - [ ] One Revenue Type filter
   - [ ] One State (for Yearly data only)
   - [ ] One Offshore Region
   - [ ] One to three Commodities
   - [ ] Clear All and change grouping
   - [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel

Monthly Snap Shot
- [ ] Check graphs match homepage

**Revenue by Company**

Download Page
- [ ] Dates and file size are correct for csv and excel
- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Explore Data - Click on the "Federal revenue by company" link below the map
- Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year
  - [ ]  One to three Companies
  - [ ]  Revenue Types within a Company
  - [ ]  One to three Commodities
  - [ ]  Check the Top 10 Companies (highest revenue) to ensure revenue sums and their percent of total is correct
  - [ ]  Check "Other Companies" to ensure that the revenue sum and percent of total is correct

Query Data - In the "Data Type" category, filter to "Federal revenue by company"
- Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year
  - [ ]  One to three Companies
  - [ ]  One to three Revenue Types
  - [ ]  One to three Commodities
  - [ ]  Clear All and change grouping
  - [ ]  Download matches filtered data

**Revenue Calendar Year or Fiscal Year** 	

- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Homepage - Yearly Breakdown
- Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year.
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Breakout - Source
    - [ ] Breakout - Revenue Type
    - [ ] Breakout - Commodity
 
Homepage - Monthly Breakdown
- Select a month and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent month. Be sure to verify negative numbers are correct if applicable
    - [ ] Period - Most recent 12 months
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Breakout - Source
    - [ ] Breakout - Revenue Type
    - [ ] Breakout Commodity
 
Homepage - Source File
- [ ] Check source file links are correct.
 
Explore Data - Map and Detail Card
- Select a year and select a state with data, verify information on the detail cards are correct as well as the Revenue Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected
 
- Select a year and select a county with data, verify information on the detail cards are correct as well as the Revenue Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected.
 
- Select a year and select an offshore area, verify information on the detail cards are correct as well as the Revenue Over Time line graph. Repeat with the latest available year.
    - [ ] Period - Calendar Year
    - [ ] Period - Fiscal Year
    - [ ] With only 2-3 commodities selected.
 
- [ ] Select a state and county without data and verify the expected information is displayed.
- [ ] Add Nationwide Federal Card and verify the expected information is displayed.
- [ ] Add Native American Card and verify the expected information is displayed.

Explore Data - Nationwide Revenue Summary and Top Nationwide Locations
- Verify breakdowns by revenue type and source are correct as well nationwide locations for the conditions below.
    - [ ] Not current Calendar Year
    - [ ] Current Calendar Year
    - [ ] Not current Fiscal Year
    - [ ] Current Fiscal Year

Query Data
- With a selected fiscal or calendar year range, verify the data is correct and then for the conditions below. 
   - [ ] One Land Type filter
   - [ ] One Revenue Type filter
   - [ ] One State (for Yearly data only)
   - [ ] One Offshore Region
   - [ ] One to three Commodities
   - [ ] Clear All and change grouping
   - [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel


**Disbursements Monthly** 

- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)
     * Note: Make sure both datasets have the same sum. If there are line items that have the same fund type, revenue type, and location, they will be 'rolled up' together so the line item count may differ between the raw data and downloaded data.
- [ ] Check Treasury Fund column is deleted
- [ ] Check Hidalgo Caounty is changed to Hidalgo County under county column
- [ ] Check "BLM - Permit Processing and Improvement" is changed to to "Lease Processing and Improvement" (BLM) under fund type column

Homepage - Yearly Breakdown
- [ ] Select a year and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent year.
- [ ] Breakout - Source 
- [ ] Breakout - Recipient
 
Homepage - Monthly Breakdown
- Select a month and verify the amounts and comparisons are correct for the conditions below. Repeat with the most recent month. Be sure to verify negative numbers are correct if applicable
    - [ ] Period - Most recent 12 months
    - [ ] Period - Fiscal Year
    - [ ] Period - Calendar Year
    - [ ] Breakout - Source
    - [ ] Breakout - Recipient

Query Data - In the 'Period' category, filter to 'Monthly' and check the following:
- [ ] One Recipient
- [ ] One Source
- [ ] One State
- [ ] One to three Commodities if applicable
- [ ] Clear All and change grouping
- [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel

Monthly Snap Shot
- [ ] Check graphs match homepage

**Disbursements Fiscal Year** 	

- [ ] Make sure the downloaded data matches the raw data. Raw data saved here (Insert Teams link to raw file)

Explore Data - Map and Detail Card
- With a fiscal year selected, verify the detail card and Disbursements Over Time are correct for the conditions below. Repeat with the current fiscal year.
    - [ ] State with data
    - [ ] State without data
    - [ ] County with data
    - [ ] County without data
    - [ ] Offshore Region
    - [ ] Nationwide Federal Card
    - [ ] Native American Card

Explore Data - Nationwide Revenue Summary and Top Nationwide Locations
- Verify breakdowns by disbursement recipient and source are correct as well nationwide recipients for the conditions below.
    - [ ] Not current Fiscal Year
    - [ ] Current Fiscal Year

Query Data - In the 'Period' category, filter to 'Fiscal Year' and check the following:
- [ ] One Recipient
- [ ] One Source
- [ ] One State
- [ ] One to three Commodities if applicable
- [ ] Clear All and change grouping
- [ ] Downloads matches filtered data

Download Page
- [ ] Dates and file size are correct for csv and excel