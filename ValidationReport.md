<table>
  <tr>
      <td>Date</td><td>Jan 28 2014</td>
      <td>Contacts</td><td>Jesse Eichar</td>
  </tr>
  <tr>
      <td>Status</td><td>In Progress</td>
      <td>Release</td><td>2.12</td>
  </tr>
  <tr>
      <td>Resources</td><td>available</td>
      <td>Ticket #</td><td><a href="https://github.com/geonetwork/core-geonetwork/issues/369">https://github.com/geonetwork/core-geonetwork/issues/369</a></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">TDBD</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Camptocamp</td>
  </tr>
</table>

# Overview

Currently for a user to find the status of metadata the user has to do a search for valid/non-valid metadata.  Unfortunately to be able to see the which schematrons/validation files pass/fail one has to go into the metadata.  

This feature would allow a user to select several metadata and then do a "special" search which displays the selected metadata in the search view but the record is modified to display the validation status of each schematron file.

An alternative solution would to add a selector in the UI which allows the user to set if the validation status should be in the results.  This advantage of this solution is that the user would not need the selection phase.  The disadvantage is that the user does get a "report" of all the metadata he/she is interested in in a single search.

# Technical Details:

There are two parts needed for this change:

## Server side
The dump fields in config-lucene.xml would need to be modified to return all the schematron validation statuses in response to search requests.

The translated titles for the schematrons need to be added to the strings downloaded by search UI.

In the case where a special search is required to display all the selected metadata, the "q" (XmlSearch) service will need to be modified to have an option to return only the selected metadata.

## Client side

The search result template needs to be modified so that there is an optional section that will be displayed
when the show validation status flag is set.

In the first proposal where the selected metadata are shown in a search then an action will be added to the "Other Actions" which will trigger this special search.

If the validation status is to be shown as a search parameter then an option will be added to the UI to show the status.  When this option is enabled the hidden template section can be displayed without needing to perform a new search since the information is present in every search.

# Proposal Type:
* Type: Search UI
* Module: web-ui

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All