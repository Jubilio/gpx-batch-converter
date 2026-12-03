# Changelog

## 1.3.1 — 2026-12-03

- Made the main dialog resizable and kept Convert visible on smaller screens.

## 1.3.0 — 2026-09-28

- Added numeric latitude/longitude attributes to all GPX point layers.
- Added start/end latitude/longitude attributes to routes and tracks,
  including multipart tracks in their original segment order.
- Included coordinate fields in all five output formats and both
  individual and merged conversion modes, using WGS 84 decimal degrees.
- Preserved null coordinates for missing or empty geometry and added
  cancellation checks during coordinate population.

## 1.2.2 — 2026-07-14

### Security hardening

- Removed dynamic SQL construction from merged-output processing.
- Added provenance fields through the GDAL/OGR Python API.
- Restricted subprocess execution to the discovered absolute paths of
  `ogr2ogr` and `ogrinfo`.
- Explicitly set `shell=False` and pass command arguments as a tuple.
- Reject non-string arguments and null bytes before command execution.
- Replaced silent process-termination exceptions with explicit log messages.

All notable changes to GPX Batch Converter are documented here.

## 1.2.1 — 2026-07-14

- Added complete QGIS Plugin Repository metadata:
  homepage, repository, tracker and changelog.
- Updated the plugin description and About metadata.
- Documented the bundled GDAL command-line requirements.
- Added a public maintainer contact address.
- Added a minimal GPX test dataset to the source repository bundle.

## 1.2.0 — 2026-07-14

- Added a structured results panel.
- Added CSV export of conversion results.
- Added ESRI Shapefile, GeoPackage, GeoJSON, KML and CSV/WKT output.
- Added background conversion through `QgsTask`.
- Added safe cancellation of the active GDAL process.
- Added source provenance fields in merged outputs.

## 1.1.0 — 2026-07-14

- Added merged outputs by GPX layer type.
- Added configurable merged output prefixes.
- Improved result classification.

## 1.0.3 — 2026-07-14

- Declared QGIS 3.28–4.99 compatibility.
- Added Qt 6 support.
- Fixed the completion notification error.

## 1.0.0 — 2026-07-14

- Initial release.
