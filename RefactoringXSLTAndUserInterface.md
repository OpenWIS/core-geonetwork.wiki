-- **Draft proposal** --

* Date: 2013-06-06
* Contact(s): François Prunayre
* Status: Under discussion
* Assigned to release: ?
* Resources: Available for most of the admin
* Ticket #: 
* Github dev branch: https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui

# Overview

Due to different issues (eg. Ext.JS 4 update would require a major rewrite of the widgets, OpenLayers 3 and GeoExt future, legacy UI based on XSLT hard to customize), this proposal aims to propose a major cleaning and refactoring of the GeoNetwork user interface and services.

Main goal:
 * Provide one user interface easier to customize with HTML templating for most of the application (ie. probably not for the editing form)
 * Reduce JS size and number of libraries used
 * Clean configuration
 * Simplify XSLT
 * Support search engine indexing
 * Provide basic functionnalities (search) if no JS available

Tasks:
 * Review all services and check the one required
 * Classify all services (ui, admin, search, metadata)
 * Structure UI admin, search and metadata
 * Remove Styling, extra-HTML (eg. tables, divs, ...) and JS from XSLTs
 * Move translation to the client side (https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web-ui/src/main/resources/catalog/locales)
 * Easier UI configuration (it's now easier to add settings)

# Proposal Type

* Type: User interface
* App: GeoNetwork client

# Voting History

# Proposal

The basic idea is like the widgets, rely on a JS client communicating with GeoNetwork services. Only the editor will remain on service using XSLT transformation.

The GeoNetwork services produce JSON output when "@json" flag is added to the service name. Jeeves takes care of the XML to JSON conversion.


## Library use
 * Bootstrap 3 http://getbootstrap.com/
 * AngularJS http://angularjs.org
 * d3.js http://d3js.org/ for data visualization
 * nvd3.js http://nvd3.org/ for charts
 * Closure https://developers.google.com/closure/ for JS linter, dependencies, minifify
 * Less http://lesscss.org/

## Client side user interface

### Demo

Demo http://apps.titellus.net/geonetwork provides really simple search and focus more on the administration refactoring (currently working: users & groups management, statistics, tools > batch processing, settings).

Development branch: https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui

### Javascript

A new "web-ui" module is added.

Closure utilities needs to be installed. See https://developers.google.com/closure/utilities/docs/linter_howto for installation

Maven take care of checking JS
 * jsfixstyle https://github.com/fxprunayre/core-geonetwork/blob/refactoring/ui/web-ui/pom.xml#L107
 * gjslint https://github.com/fxprunayre/core-geonetwork/blob/refactoring/ui/web-ui/pom.xml#L124
 * JS dependencies - Made with closure and python https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web-ui#dependency
 * minify JS - Made with closure and python https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web-ui#dependency TODO using Maven
 * compile less - TODO using Maven

Search engine could index Angular app (TODO : see what's the best options):
 * http://www.yearofmoo.com/2012/11/angularjs-and-seo.html

### Build

```
mvn clean install
cd web
mvn jetty:run -Pui
```

## Service refactoring

### Service configuration in WEB-INF

Service configuration is defined in WEB-INF/config/config/*.xml to reduce the number of config* files in WEB-INF that the end-user never change.

WEB-INF/config.xml include service configuration using
 (https://github.com/fxprunayre/core-geonetwork/blob/refactoring/xslt-and-angularjs/web/src/main/webapp/WEB-INF/config.xml#L1539)
```
    <include>config/config-services-*.xml</include>
    <include>config/config-ui.xml</include>
    <include>config/config-ui-search.xml</include>
    <include>config/config-ui-metadata.xml</include>
    <include>config/config-ui-admin.xml</include>
```

The user interface use JSON service using the "@json" flag after service name.

Service return JSON error using the following configuration:
```
        <service name="admin.user.remove">
            <documentation>Remove a user.</documentation>
            <class name=".services.user.Remove" />
            <error sheet="../xslt/error/error-json.xsl"/>
        </service>
```

During cleaning, a documentation tag could be added to the service in order to improve service documentation ?


### XSLT folder

During review all XSLTs are moved from the xsl folder to the xslt one (https://github.com/fxprunayre/core-geonetwork/tree/refactoring/xslt-and-angularjs/web/src/main/webapp/xslt).


## XSLT refactoring

### User Interface

* xslt/base-layout.xsl: The main entry point for all user interface generated from XSLT
* xslt/base-layout-cssjs-loader.xsl: Template to load CSS and Javascript
* xslt/layout-core.xsl: Rendering templates for creating HTML elements.
* xslt/common/base-variables.xsl: Global XSL variables about the catalog and user session.
* xslt/common/base-variables-metadata.xsl: Global XSL variables about the metadata record. This should be included for service dealing with one metadata record (eg. viewing, editing).
* xslt/common/base-variables-metadata-editor.xsl: Global XSL variables for metadata editing.
* xslt/common/profiles-loader.xsl: The profile loader using the oasis-catalog to load layout/core.xsl in each activated schema plugins.

See https://github.com/fxprunayre/core-geonetwork/tree/refactoring/ui/web/src/main/webapp/xslt


## Note

That change should not affect legacy or widget apps and could be done in parallel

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



# Participants

* François Prunayre
* Arnaud De Groof
* Florent Gravin
