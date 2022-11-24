The SAGTA Map downloader web UI and LizMap/QGIS map layouts produced by printing must meet these specifications

# Lite

auth: no
map: Topo
Functionality: All EXCEPT profile, MD,  

# Members

Auth: yes (SAGTA)
Maps: all
Functionality: all

# Maps

## Web

Base maps
* OSM
* NGI ortho
* NGI topo

Overlays
* 1:10k grid


## Prints (pdfs from QGIS layouts)

### Template for all maps

* NGI graticule
* Attribution
* MD
* North arrow
* Logos
* Title
* Legend

### Topo

Map layers:
* 1:50k topo (from OSM or NGI servers)

Available scales:
* 1:10000 to 1:100000

Template for topo
* Index grid

### Ortho

Map layers:
* NGI aerial (OSM servers)
* 5m contours from Kartoza GeoServer where available
* 20m contours from Kartoza GeoServer where 5m not available
* Spot heights and trig beacons

Available scales:
* 1:5000 to 1:25000

### Hybrid

Map layers:
* 1:50k topo (with ‘multiply’ blending)
* NGI aerial

Available scales:
* 1:10000 to 1:25000

