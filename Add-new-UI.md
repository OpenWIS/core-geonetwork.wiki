The cleanest way to add a new UI is with an external maven project.

## Source code

The source code will have the same structure as in the catalog. The views have to be placed inside a catalog/views folder on src/main/resources

## Configuration

### web-ui-wro-sources.xml

You have to add your folders to this file so wro4j knows they are there:

     <require pathOnDisk="web-ui/src/main/resources" >
        <jsSource webappPath="myStyle/js"  pathOnDisk="${project.basedir}/../myStyle/src/main/resources" />
        <jsSource webappPath="myStyle/components" pathOnDisk="${project.basedir}/../myStyle/src/main/resources" />
    
        <jsSource webappPath="catalog/js" pathOnDisk="${project.basedir}/../web-ui/src/main/resources" />
        <jsSource webappPath="catalog/views" pathOnDisk="${project.basedir}/../web-ui/src/main/resources" />
        <jsSource webappPath="catalog/components" pathOnDisk="${project.basedir}/../web-ui/src/main/resources"     />
    
        <jsSource webappPath="catalog/views/myStyle"  pathOnDisk="${project.basedir}/../myStyle/src/main/resources" />
    
        <cssSource webappPath="catalog/views" pathOnDisk="${project.basedir}/../web-ui/src/main/resources" />
        <cssSource webappPath="catalog/style" pathOnDisk="${project.basedir}/../web-ui/src/main/resources" />
    
        <cssSource webappPath="myStyle/style" pathOnDisk="${project.basedir}/../myStyle/src/main/resources" />
        <cssSource webappPath="catalog/views/myStyle" pathOnDisk="${project.basedir}/../myStyle/src/main/resources" />
      </require>

### web/pom.xml

### jetty plugin configuration

### Activate by default

To activate this new UI by default, make sure there is a row on the settings table with the identifier **system/ui/defaultView**. For example: "system/ui/defaultView";0;"n";10100;"myNewUI"