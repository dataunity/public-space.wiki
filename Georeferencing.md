# Adding GeoTiff to Leaflet js Map
Once you have created a GeoTiff, you can add it to a Leaflet js map. 

First create a smaller copy of the GeoTiff to use on the browser map (GeoTiffs can have big file sizes that aren't suitable for the web). You can use most image editors for this, just open the GeoTiff and save it as a png file.

Next you'll need to find the extents of the GeoTiff. You can use gdalinfo (part of GDAL) to find information about a GeoTiff file:

```
gdalinfo mypicture.tif
```

The coordinates for the corners of the image can be found under 'Upper Left', 'Lower Left', 'Upper Right' and 'Lower Right'. 

If the coordinates aren't in the right projection for the Leaflet map (normally WGS 84), you can export another copy of the GeoTiff in the right projection. To do this, open QGIS and import the GeoTiff (Layer -> Add layer -> Add Raster Layer). Right click on the image layer in QGIS and select 'Save as'. Leave the format as GTiff and change the CRS to the right one for the Leaflet map (e.g. WGS 84/EPSG:4326). You can run gdalinfo again on the new GeoTiff file.

Once you have the coordinates for the GeoTiff you can use them to add a layer in Leaflet with code similar to the following:

```
var imageUrl = './images/maps/TNA_IR_128_3_231.png',
                southWest = L.latLng(51.4528832, -2.5951183),
                northEast = L.latLng(51.4558068, -2.5875938),
                bounds = L.latLngBounds(southWest, northEast),
                attributionText = "TODO: Attribution";
L.imageOverlay(imageUrl, bounds, {attribution: attributionText}).addTo(mymap);
```