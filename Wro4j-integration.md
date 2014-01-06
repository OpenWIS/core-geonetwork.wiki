<table>
  <tr>
      <td>Date</td><td>2014-01-06</td>
      <td>Contacts</td><td>Jesse Eichar</td>
  </tr>
  <tr>
      <td>Status</td><td>Proposed for Vote</td>
      <td>Release</td><td>2.12</td>
  </tr>
  <tr>
      <td>Resources</td><td>Jesse Eichar</td>
      <td>Ticket #</td><td><a href="https://github.com/geonetwork/core-geonetwork/issues/337">https://github.com/geonetwork/core-geonetwork/issues/337</a></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">
<a href="https://github.com/geonetwork/core-geonetwork/tree/javascript_build">https://github.com/geonetwork/core-geonetwork/tree/javascript_build</a></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">N/A</td>
  </tr>
</table>

# Overview

Use Wro4j (Web Resource Optimization for Java) for Javascript develop/test/minification/build in Geonetwork.

At the moment YUI-compressor is used in web-client and web modules. Closure compiler, less and python are used in web-ui.

This makes the build process difficult and introducing new developer to the system can be confusing because they won't know what technology to use or how to debug.

We propose using Wro4J as the unified solution.  Wro4J will be integrated into the build as a Servlet Filter bound to the /static/* path.  

The benefits of Wro4J over the current technologies are as follows:

* YUI
  * YUI configuration is hardcoded in pom.xml 
   * Wro4j has the configuration in external file
    * This means that Configuration overrides can be used in the future to modify the javascript minification build
    * It also simplifies the pom files and makes the build simpler to understand
  * Rebuilding the module is required for new minified files
   * Wro4j minifies when a file is changed (in development mode)
 * 
  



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