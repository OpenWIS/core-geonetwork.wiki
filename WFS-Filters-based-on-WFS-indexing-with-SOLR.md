<table>
  <tr>
      <td>Date</td><td>August 03 2015</td>
      <td>Contacts</td><td>Florent Gravin</td>
  </tr>
  <tr>
      <td>Status</td><td></td>
      <td>Release</td><td>Future</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Ifremer</td>
  </tr>
</table>

# Overview

We want to offer the mapviewer user a way to filter WFS datas from filters.
All available fields and operation to filter on will be retrieved from WFS describeFeatureType. For more advanced filtering, inspired by facets, we need to get all the WFS datas from the layer to build better filters. For this part, we propose to index WFS content in SOLR, and build facets from this index.

After the filters are designed by the user, a server part will generate an SLD file and send it to all getMap requests to only display features we filtered.


### SLD Generation
- We need to retrieve active SLD content.
- create SLD rules for filters
- merge custom rules in active SLD

Some code has already been implemented for [geOrchestra](http://www.georchestra.org/) project. This code generates SLD from styling rules definition.
https://github.com/georchestra/georchestra/tree/14.12/mapfishapp/src/main/java/org/georchestra/mapfishapp/ws/classif

### WFS indexing
We want to display filters in a advanced way that it can be very easy for user to use, inspired by facets :

For that, we need to get all datas from the layer. This process might be very long. Also, retrieving it client side and processing datas to built facets can be complex.
So we want here to use SOLR to index WFS and use SOLR request to build facets on the fly.
Also, the filter generation will be very fast, as data are already indexed.

The point here is when to reindex ? 
- add a button to request the index of the layer
- add a CRON that index every night
- add admin ui to manage WFS indexing

#### Related work
- [GN Solr migration plan] (https://docs.google.com/a/camptocamp.com/document/d/1wajKcNzQa-WDXa9I5S50s0ciWd75aIuXCmU1YFVSNDs/edit?usp=sharing)

- [Data indexing using Tika] (https://github.com/titellus/daobs/blob/master/tasks/data-indexer/src/main/resources/META-INF/spring/daobs-task-routes.xml#L137)

# Proposal Type:
* Type: Widget
* Module: Community

# Voting History
 * Vote Proposed: 


# Participants
 * Florent Gravin
 * Jesse Eichar