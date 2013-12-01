<table>
  <tr>
      <td>Date</td><td>30 November 2013</td>
      <td>Contacts</td><td>Francois Prunayre / Jesse Eichar</td>
  </tr>
  <tr>
      <td>Status</td><td>In progress</td>
      <td>Release</td><td>2.12</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td>See PR</td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">https://github.com/jesseeichar/core-geonetwork/tree/feature/multinode</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">BRGM</td>
  </tr>
</table>

# Overview

The multinodes mode add the capability to setup more than one catalog using the same web application.
Each catalogs have its own:
* data directory (index, files)
* databases

All catalogs share the same schemas and thesaurus (to save memory). This could be configured.


# Technical Details:

## Configuration



# Proposal Type:
* Type: Server
* Module: Webapp

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * Jesse Eichar
 * Francois Prunayre
 * Etienne Taffoureau

Based on previous work made on Jeevlet (https://github.com/geosource-catalogue/jeevlet/) and draft multinode implementation (https://github.com/geosource-catalogue/core-geonetwork/tree/feature/multisite) by:
 * Mathieu Coudert
 * Thierry Chevalier
 * Jean Pascal Boignard
 