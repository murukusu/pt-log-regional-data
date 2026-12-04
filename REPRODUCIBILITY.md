# Reproduce the regional assets

## Basemaps

Both archives are unchanged Protomaps vector-tile extracts made with go-pmtiles 1.31.2. The upstream file is the 3 December 2026 Protomaps v4.15.2 daily build, built from OSM replication through 04:00 UTC. Upstream BLAKE3 is 7a5877b665aea4b4bf2bb5fefd5e0e38dc85130529eb20d348611249b08a60e5.

    pmtiles extract https://build.protomaps.com/20261203.pmtiles uusimaa-protomaps-v4.15.2-20261203-z0-15.pmtiles --region=uusimaa-coverage.geojson --maxzoom=15
    pmtiles extract https://build.protomaps.com/20261203.pmtiles varkaus-protomaps-v4.15.2-20261203-z0-15.pmtiles --bbox=27.50,62.04,28.54,62.63 --maxzoom=15

The published regional extracts are the byte-identity reference for verification once the upstream daily archive ages out. Their metadata, source boundary and hash accompany the inventories.

## Contours

Select the exact NLS 10 m GeoTIFFs in the source receipt. The retained-sheet tar contains the original sheet bytes by official sheet name. Use the public CSC mirror URL and the pinned checksum for each remaining sheet. Align their published pixel-centre grid in ETRS89 / TM35FIN (EPSG:3067) and use N2000 elevations. Read tile-native missing values and distinguish absent cells from water using the regional clipping mask. Run marching squares every 5 m, with the mean of the cell's corners resolving saddle cells. Interpolate crossings between adjacent DEM pixel centres. Join across the full mosaic including common edges between processing windows. Apply the 60 m ring threshold, 20 m open-line threshold and 0.5 m Douglas–Peucker simplification. Clip to the supplied land mask and convert to WGS84 at 7 decimal places. Preserve integer ele and binary m10, m25, m50 divisibility attributes.

Tile with Planetiler 0.11.1 using the accompanying schema. The source layer is contours. Emit 50 m levels from z11, 10 m levels from z12 and all remaining 5 m levels from z14. The app overzooms z14. Apply 25 m majors in 5 m mode and 50 m majors in 10 m mode. These settings use one archive per region.

    planetiler planetiler-contours.yml --contours_geojson=contours.geojson --output=REGION-contours-nls10m-5m-z11-14.pmtiles --bounds=WEST,SOUTH,EAST,NORTH --minzoom=11 --maxzoom=14 --threads=4 --memory=2g --color=false
    pmtiles edit REGION-contours-nls10m-5m-z11-14.pmtiles --header-json=REGION-pmtiles-header.json
    pmtiles verify REGION-contours-nls10m-5m-z11-14.pmtiles

The header edit sets the initial zoom to 11 and keeps the archive bounds. The exact regional inputs, coverage, artifact identities and production checks accompany each release. The masks are the layer-independent ODbL source offer for the OSM-derived clipping. The free complete data outputs, source receipts and parameterized transformations are the reproducibility references.

## Routing bundle source access

The offered raw topology is the full original machine-readable derivative database from the frozen bundle. Extract any payload from the bundle at byte offset 16 + manifest length + payloadOffset, where manifest length is the big-endian unsigned integer stored at bytes 12 through 15. Use the byteLength from the manifest and verify the wholeFileSha256. The topology carries its exact source lineage and mapper identity. The Varkaus source extract is finland-260912.osm.pbf with SHA-256 57593e59794a397551a6815c74edb3917143e247d1d2fa2e605cddeefe6137d6. The routing manifest includes the original November 2026 NLS sheet identities. The free source offer is the complete, byte-identical topology and the bundle gives machine-readable access to both height payloads. The upstream Finland archive is identified for provenance; the derivative source offer stays available independently of upstream snapshot retention.

The PMTiles headers retain the original producer metadata. Use the versioned release manifest for public package identity. The basemaps cover zooms 0–15. The contour overlays cover zooms 11–14 with the 10 m presentation available by filtering m10.
