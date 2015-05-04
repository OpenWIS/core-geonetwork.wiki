<table>
  <tr>
      <td>Date</td><td>2014-01-10</td>
      <td>Contacts</td><td>François Prunayre</td>
  </tr>
  <tr>
      <td>Status</td><td>On going</td>
      <td>Release</td><td>3.0.1</td>
  </tr>
  <tr>
      <td>Resources</td><td>François, Jean Pommier, Etienne Taffoureau</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">BRGM</td>
  </tr>
</table>


# Overview

The goals of this proposal on the documentation are:
* better access to the documentation from the application
* update the doc to the new user interface
* clean out-of-date information



# Proposal

* Start a new documentation from scratch (drop the old one)
* Create a dedicated repository on github with a documenter team (which will be a submodule in core-geonetwork) in order to have a simple repository to make contribution easy
* Table of content (see demo web site http://docs.titellus.net/geonetwork/en/)
* Add link in the application to the doc (to be done once the documentation written)

![Need help links](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWaUlJZlVZRUdOOXc)


* All page in the documentation contains a link to the corresponding page in the github repository

![Edit on github](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWLTl6cFU5STE0WlE)


* Use rst format
* Use readthedoc theme for sphinx

![Them](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWZ050LXdQOFI4MU0)

* Build the documentation using sphinx and maven (no need for make as we do now - easier build)
* Languages: at least in English and optionally in French
* Publication:
 * online website http://geonetwork-opensource.org/
 * with the application

Demo repository: https://github.com/geosource-catalogue/doc


# Proposal Type
* Type: Documentation
* Module: docs

# Voting History
 * Vote Proposed: TBA

# Participants
 * Etienne Taffoureau
 * Francois Prunayre