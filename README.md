# Mapping Heat Vulnerability and Cooling Gaps in NYC

Where in my city do high temperatures, social vulnerability, and limited cooling resources overlap? I built an eight-stage Python workflow to put those layers on the same neighborhood map. The Bronx had the highest mean composite score in the [borough summary](Outputs/Statistics/borough_summary.csv), about 0.86. That number describes its position on this index. It is not an 86% chance of heat illness.

[Open the index map](Outputs/Figures/chvi.png) or [compare the three components](Outputs/Figures/chvi_component_scatter.png). The separate views matter because two neighborhoods can get a similar score for different reasons.

## How I built the index

I joined NYC neighborhood boundaries to modeled heat estimates, CDC social vulnerability data, and local cooling and green infrastructure. I scaled heat, vulnerability, and the inverse of adaptive capacity, then averaged the three with equal weights. The [neighborhood results](Outputs/Statistics/neighborhood_summary.csv) include the component values so you can see what went into each score.

The heat layer uses simulated neighborhood estimates from coarser inputs. Neighborhoods in a borough share its social vulnerability value. Facility density also leaves out walking time, opening hours, and capacity. I would want to check those before using a score to argue for a particular cooling site.

## Follow the code

Run the numbered scripts from the repository root in order. Check local paths in the scripts and [configuration](config.json) first. Some point to the original Windows checkout.

1. [Initialize](00_Initialization.py), [clean the geographies](01_Preprocessing.py), and [import the data](02_DataImport.py).
2. [Estimate heat](03_WbgtCalculation_.py) and [calculate infrastructure density](04_AdaptiveCapacity.py).
3. [Build the composite index](05_CompositeHeatVulnerabilityIndex.py), [draw the maps](06_Visualization.py), and [summarize the results](07_SummaryStatistics.py).
4. [Additional exploration](08_Extra.ipynb) is separate from the eight scripts.

## Data sources

- [2020 Census Tracts Shapefile from NYC Department of City Planning](https://www.nyc.gov/content/planning/pages/resources/datasets/census-tracts)
- [2020 Neighborhood Tabulation Areas (NTAs) Shapefile from NYC Department of City Planning](https://www.nyc.gov/content/planning/pages/resources/datasets/neighborhood-tabulation)
- [2020 Community Districts Shapefile from NYC Department of City Planning](https://www.nyc.gov/content/planning/pages/resources/datasets/community-districts)
- [1982-2020 30-year nominal climate data from PRISM](https://prism.oregonstate.edu/normals/)
- [2020 NYC Social Vulnerability from CDC/ATSDR Social Vulnerability Index](https://www.atsdr.cdc.gov/place-health/php/svi/svi-data-documentation-download.html?CDC_AAref_Val=https://www.atsdr.cdc.gov/placeandhealth/svi/data_documentation_download.html)
- [Historical Redlining dating 1970s from NYC GOV](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-stories/redlining/)
- [Urban Building design from NYC Department of City Planning](https://data.cityofnewyork.us/City-Government/BUILDING/3g6p-4u5s)
- [Green Infrastructure from Department of Environmental Protection](https://data.cityofnewyork.us/Environment/DEP-Green-Infrastructure-Point-Layer-/df32-vzax/about_data)
- [Cooling centers (Indoors) from NYC.DATA.MAPS](https://www.arcgis.com/home/item.html?id=a0643f21b5e24d1ea3ba1406775c4e52)
