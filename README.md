<h1 align="center">Bentley Openroads - Civil Infrastructure Design Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2b8a3e?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Bentley Openroads - road corridor modeling, terrain design, civil deliverables, OpenRoads Designer</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bentley Openroads on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Setup and Launch</h2>

<p align="center">
  <a href="https://hallselim53.github.io/bentley-openroads/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Bentley Openroads

Bentley OpenRoads is a civil infrastructure modeling application from Bentley Systems. It handles road and corridor design, terrain modeling, drainage layout, and construction documentation deliverables for transportation and site projects on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 16 GB | 32 GB |
| GPU | 2 GB VRAM, DirectX 11 | 4 GB VRAM, DirectX 12 certified |
| Storage | 40 GB free SSD | 100 GB free NVMe SSD |
| Workset access | Local or network share | Bentley ProjectWise connection |

## Recipes

### Recipe 1: Create a terrain model from survey points
​
Build a ground surface from field survey data to anchor all corridor design.

1. Open File > New and pick the 3D design file seed.
2. Go to Terrain > Create from File and select the ASCII survey point file.
3. Map the point columns (northing, easting, elevation) in the import dialog.
4. Set the feature name and press Create to generate the terrain model.

**Gotcha:** Point files with mixed units (feet and meters) produce a corrupted surface, so confirm units before import.

### Recipe 2: Model a road corridor from an alignment and profile

Turn a horizontal alignment and vertical profile into a 3D corridor with template drops.

1. Select the alignment and open Corridor > Create Corridor.
2. Choose the template from the Template library and set the station range.
3. Assign the profile as the vertical control and click Apply.
4. Use Corridor > View Corridor to inspect cross sections along the run.

**Gotcha:** Templates referencing missing point controls fail silently, so validate the template before corridor creation.

### Recipe 3: Extract cross sections for plan sheets

Generate station-based cross sections from the finished corridor for sheet production.

1. Open Drawing Production > Cross Section and define the stations.
2. Set the horizontal and vertical exaggeration in the dialog.
3. Pick the corridor and terrain as clipping references.
4. Place the sections into the sheet model and annotate offsets.

**Gotcha:** Exaggeration must match the sheet border scale or labels will misalign on print.
​
### Recipe 4: Create a drainage network with nodes and pipes

Lay out a storm sewer network tied to the corridor and terrain.

1. Open Drainage > Network and pick the node type from the catalog.
2. Place nodes along the corridor edge at the required stations.
3. Connect nodes with pipes using the Layout Pipe tool.
4. Run Drainage > Analyze to check slope and invert elevations.

**Gotcha:** Nodes placed outside the terrain boundary return blank invert values, so keep placement inside the surface extents.

### Recipe 5: Compute earthwork quantities between surfaces

Compare existing ground against the design surface to get cut and fill volumes.

1. Open Analysis > Volumes and select the two terrain models.
2. Set the computation method (end area or prismoidal).
3. Choose the station range and the report format.
4. Export the volume report to CSV for the quantity sheet.

**Gotcha:** Surfaces with differing boundaries produce a wrong volume, so clip both to the same limit first.

### Recipe 6: Publish a design package to PDF and DGN

Assemble plan, profile, and section sheets into a review-ready deliverable.

1. Open File > Print and select the sheet models to include.
2. Set the scale and pen table in the print dialog.
3. Choose PDF output or DGN export for the review package.
4. Verify the sheet index and page order before saving.

**Gotcha:** Sheets placed at different origins offset in the PDF, so confirm each sheet model uses the same origin.

## FAQ

### How do I move terrain data between OpenRoads and other civil tools?

Use LandXML export and import under File > Export and File > Import, which carries surfaces, alignments, and profiles between OpenRoads and other civil packages.

### Can I share a design model with a reviewer who has no license?

Publish to an iModel or export read-only PDF and DGN deliverables through the print and export tools, then share those files with the reviewer.

### Why does my corridor fail to update after a profile edit?

The corridor is usually not associated with the edited profile or the template lock is stale; open Corridor > Properties and re-link the profile, then rebuild.
​
### How do I manage standards across multiple projects?

Store templates, feature definitions, and pen tables in a shared workspace or ProjectWise datasource and point each project file to that standard set.

## Notes

Bentley OpenRoads and OpenRoads Designer are trademarks of Bentley Systems, Incorporated. Windows is a trademark of Microsoft Corporation. Feature names, menus, and file formats follow the current Bentley release; confirm specifics against the vendor documentation for your version.

<!-- m:33fa765f5f -->

