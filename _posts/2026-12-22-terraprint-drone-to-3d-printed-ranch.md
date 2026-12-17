---
title: "Terraprint: Drone Survey Planning and 3D-Printed Terrain in One Pipeline"
date: 2026-12-22
categories: [Projects, Hardware]
tags: [drones, photogrammetry, 3d-printing, gis, opendronemap, terrain, agtech, buffalo-jump-forge]
description: "Terraprint plans drone surveys, pushes WPML missions over USB to an iPhone, and turns elevation data into watertight, printer-sized STL tiles. The design."
---

**Summary.** Terraprint is an open pipeline with two halves: a terrain side that turns a place name, bounding box or GeoTIFF into watertight STL tiles sized to a 3D printer's bed, and a drone side that plans photogrammetry surveys and pushes the missions over USB into the flight app on an iPhone — no cloud, no Wi-Fi. For reconstruction it generates five passes per survey, one nadir and four 45-degree obliques, with the gimbal angle commanded at every waypoint. At its default settings, a 50-acre square area comes to 228 waypoints and about 9 minutes of flight per pass; a 640-acre square comes to 4,320 waypoints and about 173 minutes per pass. The source is public at [irjudson/terraprint](https://github.com/irjudson/terraprint).

## Background

The original goal was a physical model of Buffalo Jump Ranch, near Three Forks, Montana: a desk object to point at when a fence line or a new tank site is being discussed. A GeoTIFF-to-STL script grew into the terrain pipeline; the limits of public elevation data then pulled in the drone half.

## Terrain From Public Elevation Data

The terrain side accepts a place name (geocoded through Nominatim), a latitude/longitude bounding box, or a local GeoTIFF. It wraps TouchTerrain and the Earth Engine API in a Docker container, fetches the DEM, repairs the mesh with trimesh so the output is watertight, and writes STL tiles into `data/terrain/`. Fetched GeoTIFFs are cached, so a repeated run skips the Earth Engine call.

Tiling is driven by printer profiles in `configs/printers/`. The included profile is for an Anycubic Kobra 3 Max: 400×400 mm bed, 380 mm tile width. The default DEM is USGS 3DEP at 10 m; SRTM, ALOS and several other sources can be selected for coverage outside the United States.

Everything runs in containers because GDAL installations drift: apt, pip wheels and conda disagree on library versions, and a container pins all of them in one reproducible layer.

The limit of this path is resolution. A 10 m DEM shows the hill and not the barn. Features below DEM resolution — a building, an eroded coulee, the line of a two-track — are what pushed the project into photogrammetry.

## The Mission Planner

The drone side is a progressive web app with a FastAPI backend (`docker compose up web`, port 8001). A survey area is drawn as a polygon or rectangle on a satellite basemap; altitude, front and side overlap, and speed are tunable. The planner computes a lawnmower path, previews it, and reports waypoint count, distance and estimated flight time. Missions already on the phone can be synced back, and deleted — locally, with optional phone-side removal; a deleted mission is blocklisted so a later sync does not re-import it.

### Pushing Missions Over USB

The flight app used is Skyrover X1 on iOS. It stores waypoint missions in a SQLite database inside its app sandbox. With a trusted USB connection, that sandbox is reachable over AFC (Apple File Conduit), and `pymobiledevice3` speaks the protocol from Python. The planner generates a KMZ containing the mission, opens an AFC session, and injects it into the app's mission database. When the app is opened, the mission is there. The requirements are an unlocked, trusted iPhone, Developer Mode on, and the app opened once with at least one saved mission so the database exists.

## WPML and the Per-Waypoint Gimbal

The mission format is WPML, DJI's waypoint-mission XML (namespace `www.dji.com/wpmz/1.0.2`), which the app consumes. Each waypoint carries an action group executed on arrival.

For reconstruction, photogrammetry pipelines produce more accurate models when oblique imagery is added to nadir imagery. Terraprint therefore generates five missions per survey:

| Pass | Gimbal pitch | Heading mode |
|:---|:---|:---|
| nadir | −90° | `followWayline` |
| north | −45° | `fixed`, 0° |
| east | −45° | `fixed`, 90° |
| south | −45° | `fixed`, 180° |
| west | −45° | `fixed`, 270° |

A gimbal left at its last commanded angle stays there, so the angle is commanded explicitly at every waypoint: each action group is a sequence of `gimbalRotate` followed by `takePhoto`, triggered on reaching the point.

```xml
<wpml:actionGroup>
  <wpml:actionGroupMode>sequence</wpml:actionGroupMode>
  <wpml:actionTrigger>
    <wpml:actionTriggerType>reachPoint</wpml:actionTriggerType>
  </wpml:actionTrigger>
  <wpml:action>
    <wpml:actionActuatorFunc>gimbalRotate</wpml:actionActuatorFunc>
    <wpml:actionActuatorFuncParam>
      <wpml:gimbalRotateMode>absoluteAngle</wpml:gimbalRotateMode>
      <wpml:gimbalPitchRotateAngle>-45.0</wpml:gimbalPitchRotateAngle>
      ...
    </wpml:actionActuatorFuncParam>
  </wpml:action>
  <wpml:action>
    <wpml:actionActuatorFunc>takePhoto</wpml:actionActuatorFunc>
  </wpml:action>
</wpml:actionGroup>
```

Photogrammetry mode generates all five KMZs and pushes them in a single USB session.

## Flight Cost

The following was computed with the planner's own grid function at its defaults: 80 m altitude, 80% front and side overlap, 8 m/s, and the default camera model (82.1° × 61.9° field of view, a 139 × 96 m ground footprint at 80 m, 19.2 m between photos along track). Square areas were used; a real polygon will differ.

| Area | Waypoints per pass | Flight time per pass | Five passes |
|:---|:---|:---|:---|
| 50 acres | 228 | ~9 min | ~46 min |
| 640 acres | 4,320 | ~173 min | ~14 h |

The time estimate is distance at cruise speed; the planner does not model battery capacity, so battery counts and swap time are not included. A full section is a multi-day project; a small test area is the recommended starting point.

## Reconstruction

Photos from a flight go in `data/00_raw/<flight>/`. `make odm FLIGHT=<flight>` runs OpenDroneMap in its container and writes the outputs, including a DSM, under `data/01_odm/<flight>/`. With `FLIGHT` set, `make terrain` takes that DSM instead of the Earth Engine path and produces the terrain STLs — the same tiling and printer profiles as the public-data path, at photogrammetry resolution.

## Tests

The repository carries 55 pytest cases: 18 in `test_generate_survey.py`, covering the survey generator, and 37 in `test_db.py`, covering the mission database. A wrong gimbal angle is cheaper to catch in a test than on an SD card after a 20-minute flight.

## Status and Roadmap

The terrain pipeline (MVP 0) is complete. The mission planner, the USB push and the OpenDroneMap service are in place. Planned next, in order: building extraction from DSM−DTM differencing (MVP 2); magnet pockets and parametric OpenSCAD pieces, so a large model prints as tiles that click together (MVP 3); per-flight configuration (MVP 4); a print-staging step wrapping OrcaSlicer's CLI so the pipeline ends at G-code (MVP 5); and an optional WebODM GUI (MVP 6).

## Availability

The source is public at [irjudson/terraprint](https://github.com/irjudson/terraprint): the planner, the WPML generator, the USB bridge, the terrain pipeline, and the printer profiles. It runs on Linux or macOS with Docker and Compose.
