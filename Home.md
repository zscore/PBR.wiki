#PBR: Personalized Bike Routing
>**Bike routing as an alternative to commercial providers.**

##Goals
* Install [OSRM](http://project-osrm.org)
* Create a custom routing profile  
* Allow end users to create a custom routing profile

##Installing OSRM
+ Check out the installation [[guide|Server-Setup]] specific to this project

For general installation, try the following:
* [Introduction to OSRM](http://laurenbudorick.com/presentations/sotmus-cycling/) by [Lauren Budorick](https://github.com/lbud/presentations/tree/gh-pages/sotmus-cycling)
* [DigitalOcean tutorial to install on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-osrm-server-on-ubuntu-14-04)
* [Installing on Heroku](http://stackoverflow.com/questions/27915180/setting-up-osrm-open-source-routing-machine-on-heroku)
* Save Chicago OpenStreetMap planet [extract ](https://s3.amazonaws.com/metro-extracts.mapzen.com/chicago_illinois.osm.pbf)
* Show encoded [polylines on Leaflet](https://github.com/jieter/Leaflet.encoded)

##Resources
* Alternative programs to OSRM
* <https://github.com/Project-OSRM/osrm-backend/wiki>

***


###Loading in Data and Creating Custom Profiles
* https://github.com/sosm/cbf-routing-profiles
* We might be able to aggregate bumpiness into a square grid, load that up, and use that in our routing profile.
https://github.com/Project-OSRM/osrm-backend/wiki/Integrating-third-party-raster-data
* Here's some lua magic that integrates POSTGis data into the profile by querying a PostGres database https://github.com/Project-OSRM/osrm-backend/blob/develop/profiles/examples/postgis.lua
* Here's the raster class that reads in a text matrix and allows you to use values in profile. https://github.com/Project-OSRM/osrm-backend/blob/develop/src/extractor/raster_source.cpp
* Here's a description of external data that OSRM can read in via the raster interface http://resources.esri.com/help/9.3/arcgisdesktop/com/gp_toolref/spatial_analyst_tools/esri_ascii_raster_format.htm
* Alternatively, if we can assign bumpiness to road segments, we can update it via this mechanism:
https://github.com/Project-OSRM/osrm-backend/wiki/Traffic

###Avoidances and Preferences
* Heavy bus routes via CTA ridership data; actually, if the bus's average speed matches the bicyclist (because then it would mean that the bicyclist and the bus are tracking each other)
* Construction areas via Public Way Closures and rough grooved areas
* Open metal grate bridges
* Certain kinds of intersections
* Intersections that have slip lanes and no bike lanes
* Traffic signals are better than stops where "cross traffic does not stop"
* Tree cover to find shaded routes
* Prefer park paths
* [Avoiding certain land uses](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/examples/postgis.lua) (industrial) - there's a blog post or tutorial about this
* "Scenic" flag, to bike along rivers, lakes
* Lane width
* Cool shopping areas