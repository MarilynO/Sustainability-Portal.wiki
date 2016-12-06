**Data file**: The data is stored in a file in which each row represents a single researcher, course or staff person and the various categories they belong in (e.g. which department, which subject area). Each column represents a single category.
FILE NAME: 
* EnergyResearch.csv
* CourseClassificationRevised.csv - this contains a classification of the focused courses - the departments need to be separated and (and there are apparently characters causing problems when I try to process this into a JSON file)

Raw data is stored in Google sheets:
* Energy Research: https://docs.google.com/spreadsheets/d/1xJuChNyVURLH58JKKh_BvFlDw06BZMZ42PM7xT9wPHA/edit#gid=0
* Template: https://docs.google.com/spreadsheets/d/1xJuChNyVURLH58JKKh_BvFlDw06BZMZ42PM7xT9wPHA/edit#gid=0
* Sustainability topics: https://docs.google.com/spreadsheets/d/199n6e-JTx1YuawWeiI2z_Gdo7gJpY_xRD5FTBn96qTE/edit#gid=0


**Data conversion file:** An R file that converts the CSV file into the json format the Sankey code can read
FILE NAME: processCSVforSankey.R

**Converted (json) file:** Data formatted for the Sankey code
FILE NAMES:
* EnergyResearch.json
* EnergyResearchSorted1.json
* etc.

**HTML file:** These files have some javascript (e.g. to specify the colors and the height of the display)
(NOTE to view the HTML files go to http://htmlpreview.github.io/)

**javascript files:** D3 library & Sankey-specific files