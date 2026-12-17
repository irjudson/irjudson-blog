Terraprint is an open pipeline with two halves: one turns a place name, bounding box or GeoTIFF into watertight STL tiles sized to a 3D printer's bed; the other plans drone photogrammetry surveys and pushes the missions over USB into the flight app on an iPhone. No cloud, no Wi-Fi — the KMZ is injected into the app's mission database over Apple File Conduit via pymobiledevice3.

For reconstruction it generates five missions per survey: one nadir pass and four 45-degree obliques with fixed headings north, east, south and west. The gimbal angle is commanded at every waypoint — a gimbalRotate then a takePhoto on arrival — because a gimbal left at its last angle stays there.

Computed with the planner's own grid function at its defaults (80 m altitude, 80% overlap, 8 m/s, square areas):

→ 50 acres: 228 waypoints and about 9 minutes of flight per pass; about 46 minutes for all five.
→ 640 acres: 4,320 waypoints and about 173 minutes per pass; about 14 hours for all five.

The estimate is distance at cruise speed; battery capacity is not modeled. The terrain side wraps TouchTerrain, Earth Engine and GDAL in Docker, repairs meshes to watertight with trimesh, and tiles STLs to printer profiles — the included one is for a 400×400 mm bed.

The design, the per-waypoint WPML, and the derived numbers are in the article:
https://irjudson.org/projects/hardware/2026/12/17/terraprint-drone-to-3d-printed-ranch.html

The source is public:
https://github.com/irjudson/terraprint

#Drones #Photogrammetry #3DPrinting #GIS #OpenDroneMap
