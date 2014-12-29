
<table>
  <tr>
      <td>Date</td><td>2014-12-01</td>
      <td>Contacts</td><td>Florent Gravin</td>
  </tr>
  <tr>
      <td>Status</td><td>OnGoing</td>
      <td>Release</td><td>3.0</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td></td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"><a href="https://github.com/geonetwork/core-geonetwork/tree/refactor_ui">https://github.com/geonetwork/core-geonetwork/tree/refactor_search</a></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Mainly supported by Ifremer, Swisstopo, GrandLyon</td>
  </tr>
</table>


# Overview

This proposal focus on a complete review of the search interface.

# Proposal Type

* Type: User interface
* App: GeoNetwork client / Admin

# Voting History
* CFV ... : results are 
 * ...

# Proposal

New search service : /geonetwork/srv/eng/catalog.search

#### On going task:

* Settings: to be loaded from DB (and injected in the XSL for fast load) Cf. https://github.com/geonetwork/core-geonetwork/blob/refactor_search/web-ui/src/main/resources/catalog/js/custom/default/config.js#L14
* Number of hits configuration using the pagination directive (remove https://github.com/geonetwork/core-geonetwork/blob/refactor_search/web-ui/src/main/resources/catalog/components/search/formfields/partials/hitsperpageCombo.html ?)
* Need a fix https://github.com/geonetwork/core-geonetwork/blob/refactor_search/web-ui/src/main/resources/catalog/components/search/resultsview/partials/templateswitcher.html#L2
* Why not importing table.less https://github.com/geonetwork/core-geonetwork/blob/refactor_search/web-ui/src/main/resources/catalog/style/gn_bootstrap.less#L14 ?


# Participants

* Florent Gravin
* Antoine Abt
* François Prunayre

This work was mainly supported by geocat.ch, ifremer & GrandLyon