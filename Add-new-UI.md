The cleanest way to add a new UI is with an external maven project.

## Source code

The source code will have the same structure as in the catalog. The views have to be placed inside a catalog/views folder on src/main/resources

## Configuration

### web-ui-wro-sources.xml

### jetty plugin configuration

### Activate by default

To activate this new UI by default, make sure there is a row on the settings table with the identifier **system/ui/defaultView**. For example: "system/ui/defaultView";0;"n";10100;"myNewUI"