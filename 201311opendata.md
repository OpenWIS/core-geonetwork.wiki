On the last  couple of years, open government and the use of open data has increased exponentially. There are new platforms highly focused on open data like CKAN. In that movement people focus on lean standards (DCAT). To solve the geometry usecase they looked for similar lean standards and embraced geojson. 

The ease of use of these protocols (and availability of free data) has gathered a large group of users willing to use and develop around this environment. This process has popularized multiple applications based on open data. 

GeoNetwork could profit from these developments and could implement some of their spin-offs (leafletjs/D3js). But also we should not abandon our xml users (OGC/Inspire). The challenge is to be lean where possible, and complient in other parts.

For example EU recently released a DCAT profile for open government data. It would be good to have it available as a schema plugin, but might be integrated in other parts of geonetwork also (harvester, csw-format) 

In the open data movement some new catalogues are set up (for example in git). Some new harvesters could be made to retrieve metadata from those kind of repositories.

Another development is the increased interest for linked data (also within inspire). 

GeoNetwork provides some RDF features
* search service returning response using RDF
* metadata export to RDF - ISO19139, dublin core mapping to DCAT/RDF are implemented.

See http://trac.osgeo.org/geonetwork/wiki/proposals/DCATandRDFServices 

Geonetwork currently does not provide SPARQL query support
Also there are currently limited ways to link to the actual data. One could imagine a component that uses a combination of iso19139 and feature-catalog metadata or WFS XSD to create RDF from WFS data.


GeoNetwork nodes describing opendata resources:
* GrandLyon using dublin core and a opendata category http://catalogue.data.grandlyon.com/geosource/apps/rechercher/?
* Région Aquitaine using ISO19139 and a opendata category http://ids.pigma.org/geonetwork/