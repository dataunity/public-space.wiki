# Getting the url of the ArcGis (Know Your Place) WMTS map server

To figure out the url for the map tiles layer, open Know Your Place in Chrome web browswer and open developer tools so you can see the web addresses of images loaded. Load the Know Your Place website and look at one of the tile images that appears in the site (e.g. http://maps.bristol.gov.uk/arcgis/rest/services/base/1880s_CSEpoch1_96dpi/MapServer/tile/6/21147/27459), then figure out the map server part of the url by taking off the tile information at the end (e.g. http://maps.bristol.gov.uk/arcgis/rest/services/base/1880s_CSEpoch1_96dpi/MapServer). Enter the map server url into the browser and look for the link to the WMTS server link, e.g. http://maps.bristol.gov.uk/arcgis/rest/services/base/1880s_CSEpoch1_96dpi/MapServer/WMTS/1.0.0/WMTSCapabilities.xml. Copy this url to add to QGIS (see below).

# Add the server and layer to QGIS

1. Open QGIS and select Layer -> Add Layer -> Add WMS/WMTS Layer
2. On the Layers tab, click New
3. Fill in Name and paste in the url for the WMTS server (see above)
4. Click connect, the server should connect and a list of tilesets should be displayed
5. Select the tileset and click 'Add' to add as a layer in QGIS
