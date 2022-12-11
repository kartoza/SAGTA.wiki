The SAGTA Map downloader web UI and LizMap/QGIS map layouts produced by printing must meet these specifications

# Lite

Auth: no

Print map: Topo 

Print map EXCLUDES: magnetic declination

Web functionality: All EXCEPT profile  

This shows the correct initial Lite web view. Note available layers and functions: 
![Screenshot 2022-12-11 at 12 11 55](https://user-images.githubusercontent.com/496911/206898217-3366fe7d-1e52-446c-bb01-b8c31366ec0b.png)

This shows the correct template for Lite Topo map, :
![Screenshot 2022-12-11 at 12 28 18](https://user-images.githubusercontent.com/496911/206898510-a9a3988e-9d6e-4b09-a1f6-a6ec87456fd1.png)


# Pro

Auth: yes (SAGTA members only)

Print maps: all

Web functionality: all

***

## Web map

Base maps
* OSM
* NGI ortho
* NGI topo

Overlays
* 1:50k grid
* 1:10k grid

## Print Maps (pdfs from QGIS Layouts)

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
* 5m contours from Kartoza GeoServer where available: 1:10000 and larger scales must draw 5m (NOT filtered for 10m) AND 20m contour layers. 5m must draw over 20m. 
* The 20m layer is just there for areas where there is no 5m data and for scales smaller than 1:10000. If you can set up rules to NOT draw 20m contours where there is 5m data then do so.
* Spot heights and trig beacons

Available scales:
* 1:5000 to 1:25000

### Hybrid

Map layers:
* 1:50k topo (with ‘multiply’ blending)
* NGI aerial

Available scales:
* 1:10000 to 1:25000

