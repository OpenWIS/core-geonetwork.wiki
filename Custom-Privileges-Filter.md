<table>
  <tr>
      <td>Date</td><td>2014604614</td>
      <td>Contacts</td><td>Francois Prunayre / Florent Gravin</td>
  </tr>
  <tr>
      <td>Status</td><td>Done</td>
      <td>Release</td><td>2.11</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td>See PR</td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">{A link to the source code}</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Ifremer</td>
  </tr>
</table>

# Overview

This proposal provides customization of the filter to be applied to the download/dynamic privileges which currently only apply to file uploaded to the catalog for the download one and to WMS for dynamic.

Download and dynamic may have a different meaning depending on the record encoding rules eg. download could be WFS links.

This proposal define per schema configuration of the element to be filtered when a user access a record.


# Technical Details:

Filter configuration for each type of operation is defined in schema-ident.xml. 

```
  <filters>
    <filter xpath="*//*[@gco:nilReason='withHeld']"
            ifNotOperation="editing"/>
    <filter xpath="*//gmd:onLine[*/gmd:protocol/gco:CharacterString = 'WWW:DOWNLOAD-1.0-http--download']"
            ifNotOperation="download"/>
    <filter xpath="*//gmd:onLine[starts-with(*/gmd:protocol/gco:CharacterString, 'OGC:WMS')]"
            ifNotOperation="dynamic"/>
  </filters>
```

The filters are applied in XMLSerializer according to user privileges.

Note: like current implementation it does not filter information returned by the search services. It only applies when user access a record in view mode, xml, csw, ...


# Proposal Type:

* Type: Schema configuration
* Module: SchemaLoader

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
* Francois Prunayre
* Florent Gravin
* Mickael Treguer
