# Outline

# Findings Source Material
- 1910: Doomsday records
- Present day: OpenStreetMaps and field work
- Maps at Kew
- Not all maps catalogued in BRO

# Turning paper maps into interactive maps (Georeferencing)
As part of the project we found some maps at the National Archives in Kew for the 1910 Doomsday records. We needed to load these maps into [GIS](https://en.wikipedia.org/wiki/Geographic_information_system) software so we could trace round the buildings. This means we needed to go through a process of taking paper maps and turning them into digital representations that match up to places in the real world. The process for doing this is known as [Georeferencing](https://en.wikipedia.org/wiki/Georeferencing).

The procedure we used was:

- Create an image of the map (i.e. take a photo with a digital camera)
- Open [QGIS](www.qgis.org) and load a background map that you can cross reference with your map image. We used the OS 1880 Epoch 1 map from [Know Your Place](http://maps.bristol.gov.uk/knowyourplace/) as it was the same map used as the basis for the Doomsday records map
- Use the [Georeferencer](http://docs.qgis.org/1.8/en/docs/user_manual/plugins/plugins_georeferencer.html) plugin in QGIS to load the map image
- Using the Georeferencer plugin, select points on your map image, then pick the corresponding points on the background map. This marks up you flat image of a map to points in the real world

# Making Shapefiles
Once we had our background map layers (e.g. the maps which show Bristol at the times we're interested in) we then drew outlines of the buildings. These buildings represent clickable areas of the interactive map where people can find out more about what was happening in the building at a point in time.

# Exporting to web format

# Enriching map material with other sources
- Transcribing Leech (BRS)
- Transcribing Doomsday
- Merging spreadsheet sources with map data

# Tools
- Leaflet JS
- QGIS