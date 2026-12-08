# Whale They Return? Investigating Seasonal Orca Distribution Across Multiple Years

Author: Jessica Riker

Course: MB5370 – Techniques in Marine Science I (James Cook University)

Repository: jessicalriker/Techniques-project

Project Overview & Research Question: 

This repository contains a reproducible R and Quarto workflow investigating global spatial-temporal patterns in summer killer whale (Orcinus orca) occurrences across both hemispheres over an 11-year modern period (2015–2025).

Research Question: Does the global spatial distribution of recorded killer whale occurrences during summer remain consistent between 2015 and 2025?

  Null Hypothesis (H_0): The geographic distribution of recorded summer killer whale occurrences does not differ substantially between years.
  
  Alternative   Hypothesis (H_1): The geographic distribution of recorded summer killer whale occurrences shifts across years due to ecological drivers and/or spatial changes in observer effort.
  
Repository Architecture:

  Techniques-project/
  
  ├── Techniques project.Rproj   # RStudio Project file ensuring relative path reproducibility
  
  ├── Orcas.qmd                  # Primary Quarto analysis script and report pipeline
  
  ├── Orcas.Rmd                  # Supporting R Markdown analysis script
  
  ├── outputs/                   # Exported high-resolution spatial maps, trend plots, and summary tables
  
  └── .gitignore                 # Git exclusions for temporary session and rendering artifacts
  
Dataset Origin & Provenance:

Source: Ocean Biodiversity Information System (OBIS), accessed programmatically in R via the robis package (robis::occurrence(scientificname = "Orcinus orca")).

Data Structure: Global, georeferenced presence-only occurrence records compiled from scientific surveys, expedition cruises, museum collections, and citizen science platforms.

Sample Sizes & Filtering:

Raw Dataset (orcas): 38,822 occurrence records across 176 variables (spanning 1783–2026).

Cleaned Dataset (orcas_clean): Standardized ISO dates (observation_date), extracted year and month, and removed records missing temporal or geographic coordinates (decimalLatitude, decimalLongitude).

Focal Summer Subset (orcas_summer): 11,471 seasonal records across 2015–2025, defined ecologically by hemisphere: 
  
  Northern Hemisphere Summer: June, July, August 
  
  Southern Hemisphere Summer: December, January, February

Analytical Workflow & Key Methods:

Programmatic Acquisition & Wrangling: Queried OBIS via robis and cleaned temporal and spatial fields using tidyverse (dplyr, lubridate, tidyr).

Austral Summer Standardization (summer_year): Because Southern Hemisphere summer (December–February) spans two calendar years, January and February records in the Southern Hemisphere were shifted back to year - 1 (e.g., December 2015–February 2016 is grouped as summer_year = 2015). This preserves continuous austral summers for valid year-for-year comparisons against Northern Hemisphere boreal summers.

Modular Aggregation (summarise_orca_summer()): Built a custom, defensive R function incorporating stop() input validation to filter by hemisphere ("Northern" or "Southern"), group by summer_year, and compute annual sample sizes (record_count) and spatial centroids (mean_latitude, mean_longitude).

Spatial Visualization & Reporting: Projected occurrences onto world basemaps (maps::map_data("world")) using ggplot2 with coord_quickmap() to minimize high-latitude distortion, and generated formatted comparison tables with gridExtra.

Summary of Key Findings:

Bipolar High-Latitude Concentration: Summer sightings cluster heavily in productive subpolar and polar shelf waters in both hemispheres, with Northern counts consistently outnumbering Southern counts.

Northern Hemisphere Stability & Westward Drift: Annual mean latitude remained tightly anchored between ~54ºN and 56ºN, while mean longitude shifted westward (from -72.6º in 2015 to -121.8º in 2025) as Northeast Pacific reporting increased relative to the North Atlantic.

Southern Hemisphere Poleward Shift & Longitudinal Volatility: Annual mean latitude shifted progressively further south toward higher Antarctic latitudes, while mean longitude fluctuated widely across Southern Ocean sectors due to opportunistic expedition and vessel coverage.

Data Caveats: Because OBIS records are presence-only without standardized survey effort and pool distinct killer whale ecotypes under a single species label, spatial trends reflect both ecological drivers (prey aggregations, summer sea-ice retreat) and observer effort patterns.

How to Reproduce This Analysis:
Clone or download this repository and open Techniques project.Rproj in RStudio.  
Ensure the following R packages are installed:install.packages(c("tidyverse", "robis", "lubridate", "maps", "gridExtra"))
Open Orcas.qmd and click Render (or run chunks sequentially) to query OBIS, execute the cleaning and summarise_orca_summer() pipeline, and regenerate all figures in the outputs/ directory.
