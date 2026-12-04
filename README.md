# PT Log regional data

This repository hosts versioned offline maps, elevation contours, and routing and terrain data for Uusimaa and the Varkaus area. [Download the data and its source-access files from GitHub Releases](https://github.com/murukusu/pt-log-regional-data/releases).

Each release includes a manifest with the asset filename, byte count, SHA-256, coverage, format, and data dates. The region, package ID, and version in that manifest identify the package. Verify the download against the manifest before importing it. A checksum verifies the bytes against the chosen manifest. The manifests are unsigned and do not authenticate a publisher.

The Uusimaa basemap already matches the fixed import identity in the December 2026 PT Log Full field build. Import of the new Uusimaa contour overlay and both Varkaus map archives requires a compatible Full build. The Varkaus routing and terrain bundle uses the separate Area data import. Map and contour rendering on a device awaits native acceptance.

Routing data reflects a dated source snapshot. It cannot establish current trail accessibility or safety. [Licences, attribution and source access](LICENCES.md) · [Reproduce the data](REPRODUCIBILITY.md)
