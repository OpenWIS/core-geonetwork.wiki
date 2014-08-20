<table>
  <tr>
      <td>Date</td><td>2014-08-20</td>
      <td>Contacts</td><td>Francois</td>
  </tr>
  <tr>
      <td>Status</td><td>In progress</td>
      <td>Release</td><td>3.0</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Wallonia region (metawal)</td>
  </tr>
</table>

# Overview

Currently, schema plugin are deployed in a GeoNetwork instance by copying the folder in the schema_plugins directory. Therefore, some parts of the application expect to mainly deal with ISO19139 or ISO19139 profiles. Current schema plugin architecture cover viewing, editing, indexing, processing of metadata records but some other aspects need improvements.

The current proposal add a Java bean for each schema plugin which will take care of some actions on the metadata which are currently only working with ISO19139 and are not pluggable with the current mechanism. This covers:
* search for relation (https://github.com/geonetwork/core-geonetwork/blob/develop/services/src/main/java/org/fao/geonet/guiservices/metadata/GetRelated.java#L209)
* multilingual editing (https://github.com/geonetwork/core-geonetwork/blob/develop/services/src/main/java/org/fao/geonet/services/metadata/EditUtils.java#L290)

Those changes will be required to add the ISO19115-3 plugin (https://github.com/geonetwork/schema-plugins/tree/master/iso19115-3).


# Technical Details:




# Proposal Type:
* Type: 
* Module:

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All