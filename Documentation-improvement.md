<table>
  <tr>
      <td>Date</td><td>2014-01-10</td>
      <td>Contacts</td><td>François Prunayre</td>
  </tr>
  <tr>
      <td>Status</td><td>On going</td>
      <td>Release</td><td>2.12</td>
  </tr>
  <tr>
      <td>Resources</td><td>François, Jean Pommier, Etienne Taffoureau</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">N/A</td>
  </tr>
</table>

**Draft proposal**

# Overview

The goals of this proposal on the documentation are:
* better access to the documentation from the application
* update the doc to the new user interface
* clean out of date information


Documentation guides:
* user & admin guide (using GN, standards docs)
* sysadmin guide (installing, updating)
* developer guide
 * markdown page on github for each module
 * service level documentation - a GeoNetwork API ? (could be based on a better service docs in the configuration (eg. https://github.com/geonetwork/core-geonetwork/blob/refactor_editorui/web/src/main/webapp/WEB-INF/config/config-service-statistics.xml#L26)
 * JS level API - for building custom apps

Languages: At least like currently english and french (for user & admin guide)


Documentation access:
* online website
* application

![Need help links](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWaUlJZlVZRUdOOXc)




Sections to be added to the doc:
* https://github.com/geonetwork/core-geonetwork/wiki/Multinodes-mode
* TODO


Formats: 
* rst ? for guides
* jsdoc for JS level API (eg. https://github.com/geonetwork/core-geonetwork/blob/develop/web-ui/src/main/resources/catalog/components/edit/FieldsDirective.js#L36)
* small videos ?

Build doc:
 * Sphinx is used for RST format
 * JS API : https://github.com/geonetwork/core-geonetwork/tree/develop/web-ui-docs
 * Service level API : Use XSLT (https://github.com/geonetwork/core-geonetwork/blob/develop/web-ui-docs/generate-jeeves-services-doc.xsl) to extract documentation from WEB-INF/config/*.xml.
 * To evaluate ? http://maven.apache.org/doxia/
 * To evaluate ? https://read-the-docs.readthedocs.org/en/latest/getting_started.html



# Proposal Type
* Type: Documentation
* Module: docs

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All