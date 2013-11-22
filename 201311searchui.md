# Search User Interface

The public facing website will be developed using the same frameworks as the Administration and Metadata editor interfaces. 

The frameworks are [Angular.js](http://angularjs.org) [Bootstrap](http://getbootstrap.com), [D3](http://d3js.org) and [OpenLayers 3](http://ol3js.org).

* The basic design will mimic the current HTML5 default design.
* The metadata viewer requires development (can a configuration file be used to provide this view?)
* Make use of OpenLayers 3 for the map viewer. Possibly integrate the SwissTopo new [geomap](https://github.com/geoadmin/mf-geoadmin3) viewer as map view connected to the catalog(?).
* Modular development to ensure people can re-use the building blocks to build custom sites
* Ensure that the search page supports all browsers, only the map page will require IE9+ and other newer browsers.
* Use the regions API from GeoNetwork to show bounding boxes 

