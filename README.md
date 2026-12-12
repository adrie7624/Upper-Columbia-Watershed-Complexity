# Upper Columbia Watershed Complexity

# Overview
This project evaluates hydrographic complexity across HU12 watersheds within the Upper Columbia River Basin using NHDPlus High Resolution hydrography data. An ArcPy automation workflow was developed to calculate density-based metrics representing stream network concentration, waterbody abundance, and drainage subdivision. These metrics were standardized and combined into a Composite Hydrographic Complexity Score to identify watersheds with relatively complex hydrographic networks.

# Objectives
  - Calculate Flowline Density from NHD Flowline features
  - Calculate Waterbody Density from NHD Waterbody features
  - Calculate Catchment Density from NHDPlus Catchment features
  - Standardize metrics using quantile-based classification
  - Create a Composite Hydrographic Complexity Score
  - Rank watersheds by relative hydrographic complexity
  - Automate the workflow using ArcPy

# Data
USGS National Hydrography Products (NHDPLUS_H_1701_HU4_GDB)
  - Feature Classes
    - WBDHU12
    - NHDFlowline
    - NHDWaterbody
    - NHDPlusCatchment
  - Study Area
    - Upper Columbia River Basin

# Methods
1. Flowline Density
   - Calculated as Number of Stream Segments / Watershed Area (km2)
2. Waterbody Density
   - Calculated as Number of Waterbodies / Watershed Area (km2)
3. Catchment Density
   - Calculated as Number of Catchments / Watershed Area (km2)
4. Composite Complexity Score
   - 1 = Low, 2 = Moderate, 3 = High, and 4 = Very High
   - Final Score Calculated as:
     - Complexity Score = Flow_Class + Water_Class + Catch_Class
   - Possible Range 3-12
     
# ArcPy Automation Workflow
The automation script performs the following tasks:
  - Spatially joins flowlines to watersheds
  - Calculates Flowline Density
  - Spatially joins waterbodies to watersheds
  - Calculates Waterbody Density
  - Spatially joins catchments to watersheds
  - Calculates Catchment Density
  - Creates a master watershed feature class
  - Applies standardized classification thresholds
  - Calculates Composite Hydrographic Complexity Scores
  - Generates ranked watershed outputs

# Resulting Map
<img width="3300" height="2550" alt="Hydrological Complexity Across the Region" src="https://github.com/user-attachments/assets/c361280b-0ee7-4263-a4ce-8a7afb72069b" />


# Summary Statistics
  - Watersheds Analyzed: 1,358
  - Minimum Score: 3
  - Maximum Score: 12
  - Mean Score: 7.50

# Top 10 Watersheds
1. Van Creek (HUC12 170101010303) Score:12
2. Whiskey Creek-Kootenai River (HUC12 170101040712) Score:12
3. Upper Keen Creek (HUC12 170101041502) Score:12
4. Middle Keen Creek (HUC12 170101041503) Score:12
5. Shaw Creek (HUC12 170101041701) Score:12
6. Woodbury Creek (HUC12 170101041607) Score:12
7. Lower Keen Creek (HUC12 170101041504) Score:12
8. Powder Creek (HUC12 170101041604) Score:12
9. Headwaters Elk River (HUC12 170101060102) Score:12
10. Seeman Creek (HUC12 170101041302) Score:12

# Bottom 10 Watersheds
1. Freeman Creek (HUC12 170101030201) Score:3
2. Flathead Lake (HUC12 170102080501) Score:3
3. Big Creek (HUC12 170102040704) Score:3
4. Twin Creek (HUC12 170102131308) Score:3
5. Sawmill Creek-Clark Fork (HUC12 170102040602) Score:3
6. Barnes Creek (HUC12 170102020505) Score:3
7. Twin Lakes Creek-Thompson River (HUC12 170102130105) Score:3
8. Middle Petty Creek (HUC12 170102040403) Score:3
9. Lower Smith Creek (HUC12 170101040503) Score:3
10. Trout Creek (HUC12 170101040705) Score:3

# Limitations
An exploratory lake-area density metric was evaluated during workflow development but excluded from the final composite score following quality-control review. Large waterbody polygons intersecting multiple watersheds produced inflated area values that were not representative of the intended metric. The final analysis therefore relied on 3 validated density metrics
  - Flowline Density
  - Waterbody Density
  - Catchment Density

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)

University of Oklahoma
