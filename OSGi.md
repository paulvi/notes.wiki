http://www.aqute.biz/Bnd/Maven

> The Maven plugin is described at [Felix maven plugin](http://felix.apache.org/documentation/subprojects/apache-felix-maven-bundle-plugin-bnd.html). Defaults for Maven are:

```
 Bundle-SymbolicName: <groupId>.<artifactId>
 Bundle-Name:         project.getName();
 Bundle-Version:      <version>
 Import-Package:      *
 Export-Package:      <groupId>.<artifactId>.* (unless Private-package is set)
 Bundle-Description:  project.getDescription()
 Bundle-License:      project.getLicenses())
 Bundle-Vendor:       project.getOrganization();
 Include-Resource:    src/main/resources
```

http://stackoverflow.com/questions/15894066/adding-embeded-dependency-in-maven
