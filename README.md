# GIS Hotspot Analysis of Annual Precipitation Trends in Montenegro

This repository presents a GIS based spatial statistical analysis of annual precipitation trends in Montenegro using Hot Spot analysis (Getis-Ord Gi*) and ArcGIS Pro.

The project integrates Geographic Information Systems (GIS), spatial statistics, climatological trend interpretation, and hotspot analysis in order to identify statistically significant spatial clusters of increasing and decreasing annual precipitation trends across Montenegro.

The workflow demonstrates how GIS based spatial statistical methods can support climate analysis, environmental monitoring, hydrological interpretation, and spatial assessment of regional climatic variability.

# Project Objective

The primary objective of the study was to identify statistically significant spatial clusters of annual precipitation trends using GIS based Hot Spot analysis.

The analysis aimed to:

- evaluate spatial distribution of annual precipitation trends,
- identify statistically significant precipitation decline zones,
- analyze regional climatic variability,
- detect spatial clustering patterns,
- and support spatial interpretation of hydroclimatic changes.

# Study Area

The analysis was conducted across the territory of Montenegro using data collected from meteorological monitoring stations distributed throughout the country.

Montenegro represents a geographically diverse region characterized by:

- mountainous terrain,
- strong elevation gradients,
- Adriatic coastal influence,
- continental climatic transitions,
- and pronounced spatial variability of precipitation patterns.

These geographic characteristics make Montenegro highly suitable for spatial climatological analysis using GIS based spatial statistics.

# Data and Spatial Framework

The analysis was based on data from:

- 18 meteorological stations distributed across Montenegro.

The dataset included:

- geographic coordinates,
- elevation values,
- and calculated annual precipitation trend values for the selected temporal period.

The spatial reference system used in the analysis was:

- WGS84 (EPSG:4326).

# GIS and Spatial Statistical Methodology

The workflow was developed using:

- ArcGIS Pro,
- GIS spatial analysis,
- spatial statistical interpretation,
- and Getis-Ord Gi* Hot Spot analysis.

A spatial point layer representing meteorological stations was generated from CSV based coordinate data and symbolized according to annual precipitation trend values in order to enable preliminary spatial interpretation.

# Getis-Ord Gi* Hot Spot Analysis

Spatial statistical analysis was performed using:

## Getis-Ord Gi* Hot Spot Analysis

in order to identify statistically significant spatial clusters of positive and negative precipitation trends.

The analysis was conducted using:

- Fixed Distance Band spatial relationship method.

The resulting GiBin values enabled classification of spatial statistical significance:

- Cold Spot (GiBin = -1) → statistically significant negative precipitation trend,
- Not Significant (GiBin = 0) → absence of statistically significant spatial clustering.

# Results

The analysis identified a general tendency toward decreasing annual precipitation trends across Montenegro.

The histogram analysis demonstrated that:

- most precipitation trend values were concentrated within the interval from approximately -0.2 to -2.5,
- indicating a general trend of mild to moderate precipitation decline during the analyzed period.

The strongest negative precipitation trends were recorded at:

- Crkvice,
- Krstac,
- and Kolašin.

However, statistically significant Cold Spot zones were spatially identified primarily within:

- Nikšić,
- and Krstac.

Most remaining stations were classified as:

- Not Significant (GiBin = 0),

indicating absence of statistically significant spatial clustering of precipitation decline.

# Spatial Interpretation

The spatial analysis suggested that:

- mountainous regions exhibit the strongest precipitation decline patterns,
- while coastal and low elevation areas maintain relatively more stable annual precipitation conditions.

The results also indicated the influence of:

- topography,
- elevation,
- and Adriatic maritime effects

on the spatial distribution of precipitation trends.

# Scientific and Practical Relevance

The analysis demonstrates how GIS based spatial statistics can support:

- climate variability assessment,
- hydroclimatic analysis,
- drought risk interpretation,
- environmental monitoring,
- and spatial decision support.

The workflow may also serve as a methodological framework for future studies integrating climatological datasets and GIS based spatial statistical analysis.

# Software and Methods

## GIS and Spatial Analysis

- ArcGIS Pro
- Spatial statistics
- Hot Spot analysis
- GIS visualization
- Spatial interpolation
- Cartographic analysis

## Statistical Methods

- Getis-Ord Gi*
- Spatial clustering analysis
- Hot Spot and Cold Spot interpretation
- Spatial significance analysis

# Repository Contents

- Precipitation trend maps
- Hot Spot analysis maps
- GIS visualizations
- Spatial statistical outputs
- Cartographic layouts
- Climate trend interpretation maps

# Contact

For additional methodological details, collaboration opportunities, or GIS related research inquiries, feel free to connect with me on LinkedIn.

[LinkedIn Profile](https://linkedin.com/in/jelena-lukic-bb84232b5)

# Author

Jelena Lukić  
Environmental Monitoring Specialist | GIS & Spatial Analytics
