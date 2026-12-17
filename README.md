# DART Transit Coverage and Vehicle Availability Analysis

## Project overview

This project uses Python and ArcPy in an ArcGIS Pro script tool to examine access to DART bus stops in the Des Moines metropolitan area. It combines 2024 American Community Survey (ACS) 5-year demographic estimates with census block group boundaries and bus stop locations. The resulting map compares the **percentage of each analyzed block group within a half-mile bus stop buffer** (`COV_PCT`) with the **percentage of households without a vehicle** (`pct_no_vehicle`).

The study area is limited to participating DART communities and excludes mapped bodies of water. This is a proximity-based analysis, not a street-network walking-time analysis: a half-mile buffer is used as an approximation of a ten-minute walk.

Although this tool was originally crafted to assess DART's new fixed routes and their coverage, this tool can be used for any transit service in the US that has its stops as coordinates available as a .txt file!

## Requirements

- ArcGIS Pro with Python and ArcPy, plus the `requests` and `pandas` packages available in the ArcGIS Pro Python environment.
- Internet access to download data from the U.S. Census Bureau's ACS API and TIGER/Line files.
- A U.S. Census API key.
- Input files for bus stops, participating-community boundaries, and water polygons.
- The supplied `.py` script and ArcGIS Pro toolbox (`.atbx`).
- Optional: `service_area_Transit_Need_Coverage.lyrx`, the saved bivariate symbology layer file. The layer file must be stored where the script expects it, and its fields must match the output fields.

## How to run the program

1. Open ArcGIS Pro and the project containing the script toolbox. Add the `.atbx` toolbox to the Catalog pane if needed.
2. Make sure the Script Tool's **Execution** setting points to the included Python `.py` script, especially if the files were moved.
3. Open the script tool and fill in the eight input parameters listed below, in order.
4. Choose a writable project/output folder. Use a new or empty output location when possible because the script creates tables and feature classes and enables output overwriting.
5. Run the tool while connected to the internet. Review its geoprocessing messages for download totals, matching Census records, and calculated statistics.
6. Examine the output geodatabases in the selected folder. The script also attempts to add and symbolize the final block group layer in the active ArcGIS Pro map. If its bivariate colors do not appear, the output can be symbolized manually using `pct_no_vehicle` and `COV_PCT`, or the saved `.lyrx` can be applied in ArcGIS Pro.

**Note:** This script uses `arcpy.mp.ArcGISProject("CURRENT")`; run it as an ArcGIS Pro script tool, not as an unrelated standalone Python process. The tool uses the currently active map if one is available.

## Script tool parameters

The following are the positions used by `arcpy.GetParameterAsText()` in the provided script (indexing begins at 0):

| Index | Argument | Meaning / example |
|---|---|---|
| 0 | Census Year | ACS 5-year data and TIGER/Line year. Example: `2024`. |
| 1 | State FIPS | Two-digit state code. Iowa: `19`. Keep as text to preserve leading zeros for other states. |
| 2 | County FIPS Codes | Three-digit county identifiers, separated by semicolons. Polk `153`, Dallas `049`, Warren `181`: `153;049;181`. |
| 3 | Project Directory | Writable folder where geodatabases and downloaded TIGER files are created. |
| 4 | Census API Key | User-provided Census Bureau API key. Do not commit or share an actual key. |
| 5 | Bus Stops Table | GTFS stop table with longitude `stop_lon` and latitude `stop_lat` fields, suitable for `XYTableToPoint`. |
| 6 | Service Boundaries | Polygon dataset representing the communities or areas included in the transit-service study area. |
| 7 | Water | Polygon dataset containing water features to remove from the study area. |

If a derived output parameter has been added to the script tool for the symbolized layer, its index follows these eight inputs (index `8`); configure it to match the final script version.

## Processing summary

1. Download ACS total population (variable `B01003_001E`) by block group and household vehicle availability (`B08201_001E` and `B08201_002E`) by tract for the selected counties.
2. Download TIGER/Line block group geography and select the requested counties.
3. Join population data by block group GEOID; derive tract GEOIDs from block group GEOIDs to join vehicle availability data.
4. Calculate `pct_no_vehicle` as 100 × (households with no vehicle / total households), leaving undefined ratios null.
5. Convert bus stop coordinates into points and buffer each stop by 0.5 mile, dissolving overlapping buffers.
6. Clip block groups to the input service boundaries and remove the input water polygons. Calculate the remaining block group areas.
7. Intersect the stop buffers with the clipped block groups, measure covered area, and calculate `COV_PCT` as 100 × (covered area / adjusted block group area). Missing covered area is treated as zero.
8. Report summary statistics and attempt to display the output using bivariate symbology.

## Main outputs

Within the selected project directory, the program creates:

- `demographics.gdb`: census block groups, demographic tables, and the joined demographic block group feature class (`bgs_w_demographics`).
- `outputs.gdb`: bus stop points (`bus_stops`), half-mile buffers (`stops_buffer`), clipped study-area block groups (`service_area`), and buffer intersections (`service_intersect`), plus any intermediate summaries used by the final script.
- `tiger/`: downloaded and extracted TIGER/Line geography.

Key output attributes include `total_pop`, `total_households`, `no_vehicle`, `pct_no_vehicle`, and `COV_PCT`.

## Interpretation and limitations

- A half-mile straight-line buffer is **not** a network-based ten-minute walking service area. Streets, crossings, barriers, timetable frequency, and destinations reachable by transit are not modeled.
- `pct_no_vehicle` comes from census **tracts** and is assigned to their constituent **block groups**. It does not provide distinct vehicle-availability estimates for each block group.
- Population and vehicle-availability estimates describe complete Census geographies, even when the shapes used to calculate coverage have been clipped to remove land outside the study area and water.
- A block group may contain parks, commercial areas, and other nonresidential land. Coverage of its area does not necessarily equal coverage of where its residents live.
- Low coverage and high percentages of no-vehicle households indicate areas worth investigating, not definitive proof of unmet transit demand.

## AI usage disclosure

Microsoft 365 Copilot was used as a coding and writing assistant during development. Assistance included explaining ArcPy errors, suggesting ways to handle null values in field calculations, reducing repeated code with loops, troubleshooting script tool parameters, and exploring approaches to applying saved bivariate symbology. Copilot was also used to help draft this README.

**Example prompt used:**

> “what can i add to this so if it returns null it makes it zero so it is symbolyzed for having no coverage”

**How the generated response was modified and used:** Copilot suggested an ArcPy `CalculateField` Python code block that checks for null covered-area values and zero/undefined total area before division. I incorporated that logic into my own coverage calculation using my project-specific fields `SERV_AREA`, `AREA`, and `COV_PCT`, after my clipping, intersection, and area-calculation steps. I also continued troubleshooting and adapting the code to fit my ArcGIS Pro script-tool workflow rather than using a generated program unchanged.

The project author is responsible for reviewing, testing, and interpreting the final code and analysis. AI suggestions were not treated as a substitute for checking outputs or documenting methodological limitations.
