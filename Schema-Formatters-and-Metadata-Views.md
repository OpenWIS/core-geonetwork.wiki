<table>
  <tr>
      <td>Date</td><td>Oct 15, 2014</td>
      <td>Contacts</td><td>Jesse Eichar</td>
  </tr>
  <tr>
      <td>Status</td><td>In Progress</td>
      <td>Release</td><td>3.0</td>
  </tr>
  <tr>
      <td>Resources</td><td>@jesseeichar</td>
      <td>Ticket #</td><td>[650](https://github.com/geonetwork/core-geonetwork/issues/650)</td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">[https://github.com/jesseeichar/core-geonetwork/tree/formatter-function](https://github.com/jesseeichar/core-geonetwork/tree/formatter-function)s</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Swisstopo/Camptocamp</td>
  </tr>
</table>

# Overview

This proposal will change the formatter api:

* So that it will look in schema plugins formatters directory as well as the data directory's formatters directory in order to find all the registered formatters.  
* So that formatters can be grouped by putting several formatters together in a sub-directory of the root formatters directory.  In this case the formatter id will contain a / separator.  IE package/identification.  Note: A _group_ directory cannot contain a formatter view file.
* So that config.properties files can be shared by putting them in the root formatter directory.  This makes the most sense when it comes to schema plugins since they will likely share most if not all configuration properties.
* By adding a groovy based alternative formatter dialect.  This will permit more terse and readable formatter files.  

# Technical Details:

# Proposal Type:
* Type: Metadata Viewer
* Module: services, schemas

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All