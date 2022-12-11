The SAGTA Map downloader web UI and LizMap/QGIS map layouts produced by printing must meet these specifications

# Standard template for all maps

* NGI graticule (no grid)
* Attribution
* MD (Pro only, not in Lite)
* North arrow
* Logos
* Title
* Legend
* List of map sheets this intersects with

# Lite

Auth: no

Print map: Topo 

Print map EXCLUDES: magnetic declination

Web functionality: All EXCEPT measure, draw (redlining) and elevation profile  

This shows the correct initial Lite web view (with overlays and base layers expanded). Note available layers and functions: 
![Screenshot 2022-12-11 at 12 37 22](https://user-images.githubusercontent.com/496911/206898879-41f235c2-411b-4812-a57b-b744aa8b6aac.png)

This shows the correct template and content for Lite Topo map, [except for graticule labels missing on the RH side](https://github.com/kartoza/SAGTA/issues/8#issuecomment-824607734) :
![Screenshot 2022-12-11 at 12 28 18](https://user-images.githubusercontent.com/496911/206898510-a9a3988e-9d6e-4b09-a1f6-a6ec87456fd1.png)

# Pro

Auth: yes (SAGTA members only)

Print maps: all

Web functionality: all

This shows the correct initial Pro web view (with overlays and base layers expanded). Note available layers and functions. The only visible difference between Pro and Lite is that Pro has more tools in the LH toolbar:
![Screenshot 2022-12-11 at 13 24 40](https://user-images.githubusercontent.com/496911/206900733-7e85ffb8-683b-410d-acd9-28d1323d5960.png)

## Print Maps (pdfs from QGIS Layouts)

### Topo

Map layers:
* 1:50k topo (from OSM or NGI servers)

Available scales:
* 1:10000  (not while OSM NGI topo is in use, it does not render at this scale)
* 1:25000
* 1:50000
* 1:100000

Template for topo
* standard template
* Index grid

Note MD in here, which is not in Lite:
![Screenshot 2022-12-11 at 13 37 50](https://user-images.githubusercontent.com/496911/206901314-3b93054f-f4cd-4eab-a3d6-578190130a3a.png)

### Ortho

Map layers:
* NGI aerial (OSM servers)
* 5m contours from Kartoza GeoServer where available: 1:10000 and larger scales must draw 5m (NOT filtered for 10m) AND 20m contour layers. 5m must draw over 20m. 
* The 20m layer is just there for areas where there is no 5m data and for scales smaller than 1:10000. If you can set up rules to NOT draw 20m contours where there is 5m data then do so.
* Spot heights and trig beacons

Available scales:
* 1:5000
* 1:10000
* 1:25000

note ERRORS: no contours (even though 20m contours drew in web map). No trig beacons or spots heights. Graticule has a different style to Topo (use a template file!). 
![Screenshot 2022-12-11 at 13 47 25](https://user-images.githubusercontent.com/496911/206901794-60123a72-9285-42ce-b846-70e02a677ef2.png)

### Hybrid

Map layers:
* 1:50k topo (with ‘multiply’ blending)
* NGI aerial

Available scales:
* 1:10000 (not while OSM NGI topo is in use, it does not render at this scale)
* 1:25000
* 1:50000

![Screenshot 2022-12-11 at 13 56 09](https://user-images.githubusercontent.com/496911/206902153-42874e59-c9da-45b9-a87d-f4d1c5bc2405.png)