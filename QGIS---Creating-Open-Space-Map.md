This is the methodology for creating the map of open spaces in Bristol.

## Get OS Open Maps
Download the [OS Open Map Local](https://www.ordnancesurvey.co.uk/business-and-government/products/os-open-map-local.html) files from the Ordnance Survey website for the area you're interested in. Bristol is area ST. Unzip the contents.

## Load the roads vector layer
Open QGIS and add the roads vector layer by going to Layers->Add Layer->Add Vector Layer... then navigate to the 'OSOpenMapLocal (ESRI Shape File) ST/data' directory that you downloaded above and select the file 'ST_Road.shp'. Set the CRS (Coordinate Reference System) to 'OSGB 1936 / British National Grid' (EPSG:27700).

## Load the buildings layer
Carry out the same procedure as above for buildings, using the file 'ST_Building.shp' instead of 'ST_Road.shp'.

## Create a new layer for Open Space
Create a new layer to store the open space polygon - Layer->Create Layer->New Shapefile Layer... Select the 'polygon' radio button in the 'type' area, and set the CRS to 'OSGB 1936 / British National Grid' (EPSG:27700). Click OK, then save under the filename 'BristolOpenSpace'.

With the new layer selected, click on the pencil icon in the toolbar to turn on editing mode. Use the 'Add Feature' button to turn on point drawing then left click to create a polygon for the area you want to map as open space. Once you have all the points you need, right click once to cancel the polygon drawing (enter an arbitrary id if requested). Turn off layer editing by clicking the pencil icon again.

## Turn the roads lines into polygons
The road lines need to be turned into polygons to give them a bit of surface area. Go to Vector->Geoprocessing Tools->Buffer(s). In the dialogue box select the road centre line layer as the 'Input vector layer'. Put 6 for 'Buffer distance'. Under 'Output shapefile' choose an output directory and enter the filename 'RoadCentreLinePolygon'. Make sure 'Add results to canvas' is selected. Press OK to start processing, then close the dialog when done.

## Create the open spaces polygon
Subtract the roads polygon from the open space polygon by going to Vector->Geoprocessing Tools->Difference... . Select the BristolOpenSpace layer as the 'Input vector layer' and the RoadCentreLinePolygon as the 'Difference layer'. Save to file BristolOpenSpaceMinusRoads.

