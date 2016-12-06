**Data file**: The data is stored in a file in which each row represents a single researcher, course or staff person and the various categories they belong in (e.g. which department, which subject area). Each column represents a single category.
FILE NAME: EnergyResearch.csv

**Data conversion file:** An R file that converts the CSV file into the json format the Sankey code can read
FILE NAME: processCSVforSankey.R

**Converted (json) file:** Data formatted for the Sankey code
FILE NAMES:
* EnergyResearch.json
* EnergyResearchSorted1.json
* etc.

**HTML file:** These files have some javascript (e.g. to specify the colors and the height of the display)

**javascript files:** D3 library & Sankey-specific files