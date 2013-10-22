Develop of a framework that will perform advanced analysis of metadata and system and provide reporting detected problems along with a links that will assist in fixing the issue.

Consider metadata linked to a WMS server. One could enable a validation plugin that will validate that all the layers in the WMS are represented in GeoNetwork and that all the layers in GeoNetwork are still present in the WMS.  If an inconsistency is detected then it can provide links to fix the issue.

Much of the server side code is already written (Bolsena) but testing needs to be completed and a UI is required.  A couple of example plugins also need to be developed in order to validate the API.