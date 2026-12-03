# Lee County Rainfall Deficit Analysis: Comparative Spatial Interpolation  (2023–2025 Average vs. 2026 Water Year)

<img src="lee_rainfall_idw_map_image.png" style="max-width: 100%; height: auto; display: block; margin: 0 auto;">
<p style="text-align: center;"><em> Interpolation maps with equal intervals displaying the 2026 15% total rainfall deficit compared to the 2023-2025 total rainfall average. Scale and legend parameters are equal for both maps. </em></p>

### Overview
This project maps the spatial distribution of total rainfall across Lee County, Florida, comparing the long-term 2023–2025 water year average against the 2026 water year to quantify and visualize a severe precipitation deficit. Using spatial interpolation, the analysis reveals that the 2026 water year experienced a **15% reduction in total rainfall** compared to the prior three-year baseline, with coastal monitoring sites exhibiting a more pronounced decline than inland locations.

### Methods & Concepts
Rainfall data from a network of county-maintained monitoring stations (including Cecil Webb, Olga Water Plant, and Bonita Springs Utilities) was processed using **spatial interpolation**—a GIS technique that estimates values at unsampled locations by calculating weighted averages from nearby known data points. Specifically, an equal-interval interpolation method was applied to generate continuous surface maps, allowing for the identification of spatial trends and deficit hotspots across the county.

### Results
The side-by-side comparison of the 2023–2025 average and the 2026 water year highlights the following:
- A widespread **15% total rainfall deficit** across Lee County for the 2026 water year.
- **Coastal sites** (e.g., Bowman's Beach, Bonita Springs) experienced a greater magnitude of change compared to inland locations.
- The visual output provides a clear, spatially explicit tool for water resource managers and environmental scientists to assess drought impacts on local groundwater recharge and surface water systems.

### Data Sources & Citations
- **Rainfall Data:** Lee County Department of Natural Resources, via the Water Atlas Data Mapper (22 continuous monitoring stations)[reference:1].
- **Interpolation Methods:** Senapathi, V., Viswanathan, P. M., & Chung, S. Y. (2019). *GIS and Geostatistical Techniques for Groundwater Science*. Elsevier. (Provides foundational context for spatial interpolation techniques in hydrogeology).
- **Hydrogeology Reference:** Uliana, M. M. (2025). *Basic Hydrogeology: An Introduction to the Fundamentals of Groundwater Science*. The Groundwater Project. https://doi.org/10.62592/CBIQ7579[reference:3].
- **Recharge Context:** Cook, P., & Brunner, P. (2025). *Quantification of Groundwater Recharge*. The Groundwater Project. https://doi.org/10.62592/BAUS7081[reference:4].
- **Spatial Analysis Framework:** Woessner, W. W., Covitt, B. A., & Gardner, W. P. (2026). *An Interactive Physical Three-Dimensional Water Table Model Teaching Tool*. The Groundwater Project. https://doi.org/10.62592/IAAQ9558 (Discusses interpolation of water table elevation data)[reference:5].

### Tools Used
- **GIS Software:** QGIS (for raster interpolation and map layout)
- **Data Processing:** Spreadsheet and database management for rainfall gauge QA/QC
- **Visualization:** Equal-interval interpolation symbology for comparative mapping
