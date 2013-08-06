-- **Draft proposal** --

Due to different issues (eg. Ext.JS 4 update would require a major rewrite of the widgets, OpenLayers 3 and GeoExt future, legacy UI based on XSLT hard to customize), this proposal aims to propose a major cleaning and refactoring of the GeoNetwork user interface and services.

## Goal:
 * Provide one user interface easier to customize (HTML templating)
 * Provide basic functionnalities if no JS available

Tasks:
 * Review all services and check the one required
 * Classify UI services and other services
 * Classify admin, search and metadata UI
 * Remove Styling, extra-HTML (eg. tables, divs, ...) and JS from XSLTs
 * Move translation to the client side (https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web-ui/src/main/resources/catalog/locales)
 * Define a UI configuration (TODO: could start in XSL variable but could be nice to move that to Settings or even User Settings ?)



## Library use
 * Bootstrap 3 http://getbootstrap.com/
 * AngularJS http://angularjs.org
 * Closure https://developers.google.com/closure/ for JS linter, dependencies
 * Less http://lesscss.org/

## Client side user interface

## Service refactoring

### XSLT folder

During review all XSLTs are moved from the xsl folder to the xslt one (https://github.com/fxprunayre/core-geonetwork/tree/refactoring/xslt-and-angularjs/web/src/main/webapp/xslt).


### WEB-INF / Service config

Service configuration is defined in WEB-INF/config/config/*.xml.

WEB-INF/config.xml include service configuration using
 (https://github.com/fxprunayre/core-geonetwork/blob/refactoring/xslt-and-angularjs/web/src/main/webapp/WEB-INF/config.xml#L1539)
```
    <include>config/config-services-*.xml</include>
    <include>config/config-ui.xml</include>
    <include>config/config-ui-search.xml</include>
    <include>config/config-ui-metadata.xml</include>
    <include>config/config-ui-admin.xml</include>
```


## Note

Note: That change should not affect legacy or widget apps and could be done in parallel

After refactoring, we should be able to safely remove :
* images/* (not harvesting, category, logo)
* loc/*/*/* (not i18n.xml)
* scripts
* WEB-INF/config-*
* xsl

Dev branch: https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web-ui



## Dev rules

* Remove all styling, uneeded HTML and JS from XSLT
* All CSS classes MUST start with "gn-" (to avoid collision when mixed in other portal, CMS, ...)
* Icons MUST come from ? eg. http://fortawesome.github.io/Font-Awesome/ or http://thenounproject.com/
* Create global variables (https://github.com/fxprunayre/core-geonetwork/blob/refactoring/xslt-and-angularjs/web/src/main/webapp/xslt/common/base-variables.xsl), functions or template to make XSLT simpler. 
* Formatter: 
 * JS: All JS files are formatted by fixjsstyle 
 * XML common format ?



## Current experiments screenshots

### web-ui dev branch

* Content statistics
![Content statistics](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWbFR1dXlsdUlFWms)

* Groups management

![Groups management](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWZW00Q1FlUHkzUDQ)

* Users management

![Users management](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWaURtRUphbDlHOGs)

### Bolsena codesprint

* GeoNetwork prototype UI using AngularJS and Bootstrap
http://www.youtube.com/watch?v=5R3XnMZFdug
* Prototyped dashboard using AngularJS and d3.js
http://www.youtube.com/watch?v=UJKrbUZCSVI
* Add a no-javascript mode to GeoNetwork AngularJS prototype (some
people are looking for pure HTML apps !)
http://www.youtube.com/watch?v=2YfF24j7t4o