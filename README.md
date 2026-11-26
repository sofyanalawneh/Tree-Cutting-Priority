# Tree Cutting Priority – Fire Creek

## Objective
This project determines priority zones for dead-tree removal in the Fire Creek area using five factors:

- Tree mortality
- Community features
- Egress routes
- Populated areas
- Electric utilities

## Software
- QGIS

## CRS
- EPSG:26711

## Analysis Workflow
1. Prepare/rasterize the input layers.
2. Reclassify tree mortality.
3. Reclassify population.
4. Generate community-feature priority.
5. Generate egress-route priority.
6. Combine electric utility features and calculate distance.
7. Reclassify electric utility distance.
8. Align the five final raster criteria to the same 30 × 30 grid.
9. Combine the five criteria using equal weights of 20% each.
10. Produce the final Tree Cutting Priority raster.
11. Apply Zonal Statistics using `CuttingGrids`.
12. Calculate the mean priority for each zone.
13. Store the result in `prio_mean`.
14. Symbolize `CuttingGrids_Priority` using graduated priority classes.

> The assignment did not specify different percentage weights, so equal weighting of 20% per factor was used as the analysis assumption.

## Priority Map Interpretation
- 🟢 Green = lower priority
- 🟡 Olive/yellow = moderate priority
- 🟠 Orange = high priority
- 🔴 Red = highest priority

## Final Output
Every `CuttingGrids` zone receives a numerical tree-cutting priority using the mean (`prio_mean`) of the final priority raster.

## QGIS Project
[`qgis/Tree_Cutting_Priority.qgz`](qgis/Tree_Cutting_Priority.qgz)

## Report
[`report/Tree_Cutting_Priority_Report_Final_Map_First.pdf`](report/Tree_Cutting_Priority_Report_Final_Map_First.pdf)

## Screenshots

### Final priority map
![Final map in QGIS](screenshots/final_map_qgis.png)

### Raster preparation
![Raster preparation](screenshots/step_raster_prepare.png)

### Align rasters
![Align rasters](screenshots/step_align_success.png)

### Zonal statistics / `prio_mean`
![Zonal statistics table](screenshots/step_zonal_table.png)

## Repository Structure
```
Tree-Cutting-Priority/
├── README.md
├── .gitignore
├── report/
│   └── Tree_Cutting_Priority_Report_Final_Map_First.pdf
├── qgis/
│   └── Tree_Cutting_Priority.qgz
├── screenshots/
│   ├── final_map_qgis.png
│   ├── step_raster_prepare.png
│   ├── step_align_success.png
│   └── step_zonal_table.png
└── outputs/
    └── .gitkeep
```
