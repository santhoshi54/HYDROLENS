================================================================================
 HydroLens - India Groundwater Basin-wise TWSA Dashboard
 HOW TO SET UP AND RUN THIS PROJECT (FROM SCRATCH)
================================================================================

This guide assumes you are starting on a FRESH computer that has never run
this project before. Just follow the steps in order.


--------------------------------------------------------------------------------
STEP 1 — INSTALL PYTHON
--------------------------------------------------------------------------------
1. Download and install Python 3.10 or 3.11 from:
   https://www.python.org/downloads/

2. While installing, TICK THE BOX that says "Add Python to PATH"
   (very important, don't skip this).

3. Check it worked by opening Command Prompt (search "cmd" in Start Menu)
   and typing:
       python --version
   It should print something like: Python 3.11.x


--------------------------------------------------------------------------------
STEP 2 — UNZIP THE PROJECT FOLDER
--------------------------------------------------------------------------------
1. Extract the zip file you received to any folder, e.g.:
       C:\Users\<your-name>\Desktop\HydroLens

2. Inside, you should see:
       india_basin_twsa_dashboard.py      <- the main application
       README.txt (this file)
       (and any data files you placed alongside it)


--------------------------------------------------------------------------------
STEP 3 — INSTALL THE REQUIRED PYTHON LIBRARIES
--------------------------------------------------------------------------------
1. Open Command Prompt INSIDE the project folder:
   - Open the folder in File Explorer
   - Click on the address bar, type "cmd" and press Enter
     (this opens Command Prompt already inside that folder)

2. Copy-paste this command and press Enter:

   pip install PyQt5 geopandas shapely xarray matplotlib pandas numpy netCDF4

3. Wait for it to finish (this can take a few minutes - it's downloading
   several libraries). If you see any red "ERROR" text, copy it and search
   it on Google, or send it to me - some Windows systems need GeoPandas
   installed slightly differently (see TROUBLESHOOTING below).


--------------------------------------------------------------------------------
STEP 4 — GET THE 3 DATA FILES THIS PROJECT NEEDS
--------------------------------------------------------------------------------
This project needs exactly 3 things to run. If they are already included in
your zip folder, just note where you put them. If not, download them fresh:

  (A) COPERNICUS C3S TWSA SATELLITE DATA (.nc file)
      - This is the groundwater satellite dataset.
      - Source: Copernicus Climate Data Store
        https://cds.climate.copernicus.eu/datasets/satellite-terrestrial-water-storage
      - File looks like: C3S_TWSA_GLOBAL_MONTHLY_200204_202509_v1.0.nc

  (B) INDIA RIVER BASIN BOUNDARIES (.kml file)
      - This is the file with all 25 river basin shapes.
      - Source: OpenCity Open Data Portal
        https://data.opencity.in/dataset/india-river-basins-maps
      - File looks like: a .kml file (any name is fine)

  (C) INDIA STATE & DISTRICT SHAPEFILES (.shp files)
      - Folder containing: india_st.shp (states) and india_ds.shp (districts)
      - Source: Indian Remote Sensing website (search "India shapefile with
        Kashmir download" if you need a fresh copy)

  Put all of these anywhere on your computer and NOTE DOWN their exact
  folder paths - you will need them in the next step.


--------------------------------------------------------------------------------
STEP 5 — TELL THE SCRIPT WHERE YOUR DATA FILES ARE
--------------------------------------------------------------------------------
1. Open the file "india_basin_twsa_dashboard.py" using Notepad, or better,
   using a free code editor like VS Code (https://code.visualstudio.com/).

2. Near the very top of the file, you will see 4 lines like this:

       C3S_NC = r"C:\...\C3S_TWSA_GLOBAL_MONTHLY_200204_202509_v1.0.nc"
       BASIN_KML = r"C:\...\your_basin_file.kml"
       SHAPE_BASE = r"C:\...\India Shape"
       STATE_SHP = os.path.join(SHAPE_BASE, "india_st.shp")
       DIST_SHP = os.path.join(SHAPE_BASE, "india_ds.shp")

3. EDIT these 3 paths (C3S_NC, BASIN_KML, SHAPE_BASE) to match exactly
   where YOU saved the 3 data files/folders in Step 4.

   TIP: To get the correct path, open the file in File Explorer, right
   click it, choose "Copy as path", and paste it between the quotes
   (keep the little "r" before the quote, don't delete it).

4. Save the file (Ctrl + S).


--------------------------------------------------------------------------------
STEP 6 — RUN THE APPLICATION
--------------------------------------------------------------------------------
1. In the same Command Prompt window from Step 3 (still inside the project
   folder), type:

       python india_basin_twsa_dashboard.py

2. Wait a few seconds - a window titled "India Groundwater Dashboard"
   should open, showing the map of India with all the river basins.

3. If a popup error appears instead, read STEP 5 again - it almost
   always means one of the 3 file paths is wrong/misspelled.


--------------------------------------------------------------------------------
STEP 7 — HOW TO USE THE APP
--------------------------------------------------------------------------------
A) BASIN-WISE TIME SERIES (the main feature)
   - Simply CLICK anywhere inside a basin on the map.
   - OR use the "Basin Selection" dropdown near the top, pick a basin
     name, and click "Plot Basin".
   - A graph will appear on the right showing that basin's groundwater
     trend from 2002 to 2025.
   - Click more basins to compare several of them on the same graph.
   - Use the checkboxes under the graph to show/hide any basin's line.

B) POINT / STATE / DISTRICT LOOKUP (extra feature)
   - Use the "Point / State / District Selection" panel:
       - Type/pick a Latitude + Longitude, and click "Plot"
       - OR just pick a State (and optionally a District), then "Plot"
   - This shows the nearest single satellite grid-cell's data, instead
     of a basin average.

C) CUSTOM AREA (rectangle tool)
   - Click and drag a rectangle directly on the map to select a custom
     region. A popup will show stats for that area.

D) SAVING YOUR RESULTS
   - "Save Graph" button -> saves the current graph as a PNG image.
   - "Save Table" button -> saves the summary table as a CSV file.
   - "Reset Table" -> clears the table rows (does not affect the graph).
   - "Clear Graph" -> removes all plotted series and starts fresh.

E) HELP MENU
   - Use the "Help" and "References" menus at the top for a built-in
     project description, workflow steps, and data source citations.


--------------------------------------------------------------------------------
TROUBLESHOOTING
--------------------------------------------------------------------------------
PROBLEM: "pip install geopandas" fails or shows build errors.
FIX:     On Windows, it's easier to install via conda instead of pip:
             1. Install Miniconda: https://docs.conda.io/en/latest/miniconda.html
             2. Open "Anaconda Prompt" and run:
                conda install -c conda-forge geopandas shapely xarray
                pip install PyQt5 matplotlib pandas numpy netCDF4

PROBLEM: App opens but shows a "Startup Error" popup.
FIX:     This means one of the 3 file paths in Step 5 is wrong. Re-check
         the path carefully, including spelling and folder names.

PROBLEM: Map window opens but looks empty / blank.
FIX:     Wait a few seconds - large files take a moment to draw the first
         time. If it stays blank, check the Command Prompt window for any
         red error text and re-check Step 5.

PROBLEM: "ModuleNotFoundError: No module named 'xyz'"
FIX:     That library didn't install properly. Run:
             pip install xyz
         (replace "xyz" with whatever module name the error mentions)


--------------------------------------------------------------------------------
PROJECT INFO
--------------------------------------------------------------------------------
Project   : HydroLens - Basin-wise Groundwater (TWSA) Analysis Dashboard
Built with: Python, PyQt5, GeoPandas, Shapely, Xarray, Matplotlib, Pandas, NumPy
Data used : Copernicus C3S TWSA (satellite groundwater data, 2002-2025)
            India River Basin Atlas (CWC / India-WRIS, via OpenCity)
            India State & District shapefiles

================================================================================
                              END OF README
================================================================================
