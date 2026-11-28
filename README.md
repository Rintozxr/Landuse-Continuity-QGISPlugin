# Land-Use Continuity  (QGIS Plugin)

**A lightweight research tool for assessing parcel-level spatial persistence across historical land-use datasets.**

![Landuse continuity interface](grainchecker.png)
[Video demonstration](https://www.youtube.com/watch?v=3ipKnXsKCno)

## Research Motivation

Longitudinal urban analysis frequently requires comparing spatial datasets produced at different points in time. However, historical maps may differ in boundary delineation, spatial resolution, feature identifiers and classification systems.

These inconsistencies make direct comparison difficult: a change in mapped geometry does not necessarily represent a corresponding change in the physical environment.

Land-Use Continuity was developed to address a methodological question:

> How can spatial persistence be identified across historical datasets when polygon boundaries and attribute structures are not directly comparable?

The plugin uses geometry-based matching to support longitudinal spatial analysis without relying on consistent feature identifiers across datasets.

## Key Features

- Geometry-based comparison of historical polygon layers.
- Spatial indexing for efficient candidate identification.
- Adjustable area-overlap threshold.
- Automated generation of persistence-related attributes.
- Integration into the QGIS environment.
- Support for historical datasets with inconsistent attribute structures.

## Methodology

The plugin compares historical polygon geometries against a selected reference layer.

The analytical workflow consists of:

1. Selecting a reference polygon layer.
2. Identifying candidate matches in comparison layers using a spatial index.
3. Calculating the geometric intersection between candidate polygons.
4. Evaluating the intersection area relative to the reference polygon area.
5. Applying a user-defined overlap threshold to identify qualifying matches.
6. Recording persistence-related information in the reference layer.

The overlap threshold allows researchers to examine spatial continuity while accommodating some differences in historical boundary delineation.

## Inputs and Outputs

| Inputs | Outputs |
| --- | --- |
| Reference polygon layer | Updated reference-layer attributes |
| Historical comparison layer(s) | Persistence-related counts |
| User-defined overlap threshold | Binary persistence classification |

The output attributes can support subsequent spatial visualisation, historical comparison and longitudinal environmental analysis.

## Installation

The current version is a research prototype intended for local installation in QGIS.

1. Download or clone this repository.
2. Rename the plugin folder to `landuse_continuity`.
3. Copy the folder into your QGIS profile's Python plugins directory.

   On Windows, this is typically:

       %APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\

4. Restart QGIS.
5. Open **Plugins → Manage and Install Plugins** and enable the plugin.
6. Launch Land-Use Continuity from the toolbar or Plugins menu.

## Usage

1. Load historical polygon datasets into QGIS.
2. Ensure the layers use a suitable common projected coordinate reference system.
3. Open Land-Use Continuity.
4. Select the reference and comparison layers.
5. Specify an area-overlap threshold.
6. Run the analysis and inspect the resulting persistence attributes.

The plugin updates attributes in the reference layer. Users should work with a copy of their original data.

## Interpreting the Results

The plugin identifies geometric persistence based on the selected reference layer and overlap threshold.

Spatial persistence can provide useful evidence of continuity across historical datasets, but geometric similarity alone does not establish that a parcel has retained the same land-use function.

Functional continuity should be investigated using additional evidence, such as land-use attributes, historical records or other independent data sources.

## Potential Applications

- Historical urban morphology.
- Longitudinal land-use analysis.
- Urban infrastructure continuity.
- Historical environmental exposure reconstruction.
- Life-course environmental health research.
- Spatial harmonisation of historical datasets.

## Limitations

- Input datasets must contain polygon geometries.
- The reference layer must support attribute editing.
- Results depend on the selected reference layer and overlap threshold.
- Geometric persistence is not equivalent to semantic or functional continuity.
- Complex parcel splits, mergers and multiple overlapping matches require additional validation.
- Historical map accuracy and geometric inconsistencies can affect the results.

## Project Status

Research prototype developed independently by Xinran Zhang.

The plugin explores reproducible methods for comparing historically layered spatial environments and provides a foundation for further longitudinal spatial analysis.

## Author

**Xinran Zhang**

[Personal Website](https://rintozxr.github.io/) |
[GitHub Profile](https://github.com/Rintozxr)
