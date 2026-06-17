# Washington State EHD Routing Analysis

## Overview

This project identifies Washington State census tracts with cumulative Environmental Health Disparities (EHD) scores greater than or equal to 9 and develops optimized visitation routes for two vehicles located at:

* University of Washington Seattle (Seattle, WA)
* Gonzaga University (Spokane, WA)

The objective is to assign each selected census tract centroid to exactly one vehicle and generate efficient routes that minimize estimated travel time while ensuring all selected census tracts are visited.

Because the analysis covers the entire state of Washington and includes hundreds of census tract centroids, a computationally efficient routing heuristic was adopted. The final solution consists of a nearest-depot assignment followed by independent route optimization for each vehicle.

---

# Repository Structure

```text
.
├── Get_centroids_latlon.ipynb
├── Find_shortest_traveltime.ipynb
├── requirements.txt
├── README.md
└── qgis_vehicle_routes.gpkg
```

## Files

### Get_centroids_latlon.ipynb

Generates latitude and longitude coordinates for census tract centroids.

Main functions:

* Read census tract centroid layers.
* Convert coordinate reference systems (CRS) to WGS84 (EPSG:4326).
* Extract latitude and longitude coordinates.
* Export centroid locations for routing analysis.

### Find_shortest_traveltime.ipynb

Performs routing analysis and route optimization.

Main functions:

* Read centroid and depot locations.
* Calculate pairwise distances using the Haversine formula.
* Estimate travel times.
* Assign centroids to vehicle depots.
* Optimize visitation order using Google OR-Tools.
* Export route summaries and route geometries.

### qgis_vehicle_routes.gpkg

GeoPackage containing all GIS layers used in the analysis, including:

* Washington State EHD census tracts.
* Census tract centroids.
* Vehicle depot locations.
* Optimized route geometries.

---

# Data Sources

## Environmental Health Disparities (EHD)

Washington State census tract Environmental Health Disparities (EHD) data obtained from WSDOT.

Only census tracts with cumulative EHD scores greater than or equal to 9 were selected for routing analysis.

## Vehicle Depot Locations

Two vehicle depots were defined:

### Vehicle 1

University of Washington Seattle

Coordinates:

```text
47.6545, -122.3086
```

### Vehicle 2

Gonzaga University

Coordinates:

```text
47.6672, -117.4025
```

## Census Tract Centroids

Centroids were generated from census tract polygons and used as representative visit locations.

A total of 356 selected census tract centroids were included in the analysis.

---

# Methodology

## Step 1: Census Tract Selection

Select all Washington census tracts with cumulative EHD scores greater than or equal to 9.

## Step 2: Centroid Generation

Generate centroid coordinates from census tract polygons and convert all coordinates to WGS84 latitude and longitude coordinates (EPSG:4326).

## Step 3: Distance and Travel Time Estimation

Pairwise distances between all depots and centroids are calculated using the Haversine formula.

To approximate roadway travel distance, a roadway circuity factor is applied:

```text
Road Distance = 1.25 × Haversine Distance
```

Estimated travel time is then calculated as:

```text
Travel Time = Road Distance ÷ 55 mph
```

where:

* 1.25 represents roadway circuity.
* 55 mph represents an assumed statewide average travel speed.

The resulting travel-time matrix serves as the routing cost matrix.

## Step 4: Depot Assignment

Each census tract centroid is assigned to the depot with the lower estimated travel time.

This creates two mutually exclusive service territories:

* UW Seattle service area.
* Gonzaga University service area.

Each centroid is assigned to exactly one vehicle.

## Step 5: Route Optimization

After depot assignment, route optimization is performed independently for each vehicle.

For each service area:

* Start at the assigned depot.
* Visit each assigned centroid exactly once.
* Return to the same depot.

Google OR-Tools is used to solve a Traveling Salesman Problem (TSP) for each vehicle.

The objective is to minimize cumulative estimated travel time for each route.

## Step 6: Route Export and Visualization

Optimized route sequences are exported as:

* Ordered route points.
* Route summary tables.
* GIS route geometries.

Final route layers are stored in:

```text
qgis_vehicle_routes.gpkg
```

and can be visualized directly in QGIS.

---

# Computational Approach

The original problem can be formulated as a Multi-Depot Vehicle Routing Problem (MDVRP).

To improve computational efficiency, a decomposition heuristic was adopted:

```text
Nearest Depot Assignment
          +
Independent TSP Optimization
```

This approach reduces computational complexity while maintaining reasonable route quality for statewide planning applications.

---

# Assumptions and Simplifications

The following assumptions were adopted:

1. Haversine distance is used instead of actual roadway routing.
2. A roadway circuity factor of 1.25 is applied.
3. A constant statewide travel speed of 55 mph is assumed.
4. Traffic congestion is not considered.
5. Time-of-day effects are not considered.
6. Weather and roadway restrictions are not considered.
7. Census tract centroids are used as representative visit locations.
8. Depot assignment is performed prior to route optimization.

These assumptions allow the routing problem to remain computationally tractable while producing reproducible planning-level results.

---

# Exact vs. Heuristic Solution

The final solution is a heuristic approximation of the original multi-depot routing problem.

The optimization consists of two stages:

1. Depot assignment using estimated travel times.
2. Independent TSP optimization within each depot-assigned service area.

Because depot assignment is fixed prior to route optimization, the methodology does not guarantee a globally optimal solution to the original multi-depot vehicle routing problem.

However, it provides a transparent, reproducible, and computationally efficient routing workflow suitable for statewide analysis.

---

# Software

The project was developed using:

* Python 3.11
* Pandas
* NumPy
* GeoPandas
* Shapely
* Haversine
* Google OR-Tools
* Jupyter Notebook
* QGIS

---

# Installation

Install required Python packages:

```bash
pip install -r requirements.txt
```

or

```bash
conda create -n vrp python=3.11
conda activate vrp
pip install -r requirements.txt
```

---

# AI Disclosure

Generative AI (ChatGPT) was used as a programming and documentation assistant during development of this project.

AI assistance was used for:

* Python code development.
* Algorithm discussion and debugging.
* Route optimization workflow design.
* Documentation drafting and revision.

All data preparation, parameter selection, computational execution, validation, interpretation of results, and final methodological decisions were performed by the author. AI-generated content was reviewed and verified prior to inclusion in the final workflow.
