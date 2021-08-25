# Maven

`settings.xml` mirror configuration

    <mirror>
      <id>aliyun</id>
      <mirrorOf>*</mirrorOf>
      <name>Maven Aliyun</name>
      <url>https://maven.aliyun.com/repository/public</url>
    </mirror> 


Go Offline

    mvn dependency:go-offline

Download sources and javadocs

    mvn dependency:sources
    mvn dependency:resolve -Dclassifier=javadoc

https://stackoverflow.com/questions/2596655/how-do-i-suppress-maven-assembly-plugin-skipping-files-that-are-already-added-o

edit `MAVEN_HOME/conf/logging/simplelogger.properties`  
add
`org.slf4j.simpleLogger.log.org.codehaus.plexus.archiver.jar.JarArchiver=warn`

https://github.com/juven/maven-bash-completion ; https://github.com/jdillon/mvnsh

Read Maven version

- http://stackoverflow.com/questions/14934299/how-to-get-package-version-at-running-tomcat/14950571#14950571
- http://stackoverflow.com/questions/3532135/using-maven-to-output-the-version-number-to-a-text-file/15330577#15330577

## Template

```xml
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <java.version>1.8</java.version>
    </properties>

    <dependencies>
        <!-- Your dependencies -->
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                    <encoding>${project.build.sourceEncoding}</encoding>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <version>3.1.0</version>
                <configuration>
                    <encoding>${project.build.sourceEncoding}</encoding>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

## versions & skipTests

- `versions-maven-plugin` see http://www.mojohaus.org/versions-maven-plugin/ or `mvn versions:help`

http://www.mojohaus.org/build-helper-maven-plugin/usage.html

mvn clean install -DskipTests

## Roadmap

https://cwiki.apache.org/confluence/display/MAVEN/Maven+4.0.0

## Notes

Install File Using POM instead of commandline
https://stackoverflow.com/questions/9892612/install-file-using-pom-instead-of-commandline  
https://stackoverflow.com/questions/13237022/maven-pom-file-for-installing-multiple-3rd-party-commercial-libraries

http://stackoverflow.com/questions/15894066/adding-embeded-dependency-in-maven

           <Embed-Dependency>
                groupId=org.hibernate;artifactId=hibernate-core,
                groupId=org.hibernate;artifactId=hibernate-entitymanager,
                groupId=org.hibernate.common;artifactId=hibernate-commons-annotations
            </Embed-Dependency>

from [add-a-dependency-in-maven](http://stackoverflow.com/questions/396245/add-a-dependency-in-maven), http://blog.valdaris.com/post/custom-jar/
https://olemortenamundsen.wordpress.com/2008/05/22/maven-dependency-hell/


http://stackoverflow.com/questions/3147714/how-to-skip-install-phase-in-maven-build-if-i-already-have-this-version-installe

       <plugin>
          <artifactId>maven-install-plugin</artifactId>
          <version>X.Y</version>
          <configuration>
            <skip>true</skip>
          </configuration>
        </plugin>


## Dependencies

https://stackoverflow.com/questions/364114/can-i-add-jars-to-maven-2-build-classpath-without-installing-them

from [add-a-dependency-in-maven](http://stackoverflow.com/questions/396245/add-a-dependency-in-maven):   http://blog.valdaris.com/post/custom-jar/
https://olemortenamundsen.wordpress.com/2008/05/22/maven-dependency-hell/

	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-compiler-plugin</artifactId>
		<configuration>
			<includes>
				<include>lib/*.jar</include>
			</includes>
		</configuration>
	</plugin>
	
		
	<dependency>
            <groupId>group</groupId>
            <artifactId>dependency</artifactId>
            <version>1.0.0</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/lib/TWL.jar</systemPath>
        </dependency>		

Super POM https://github.com/apache/maven/blob/trunk/maven-model-builder/src/main/resources/org/apache/maven/model/pom-4.0.0.xml#L53

http://www.ibm.com/developerworks/library/j-5things13/ (moify jar manifest, and copy dependencies into folder)

https://benkiew.wordpress.com/2015/01/20/maven-force-the-exclusion-of-dependencies/

    mvn versions:dependency-updates-report

https://github.com/juven/maven-bash-completion


from FAQ <http://maven.apache.org/general.html>

    mvn -Dplugin=test help:describe




### Some useful command

mvn help:all-profiles
mvn help:active-profiles 
mvn org.apache.maven.plugins:maven-help-plugin:2.0.2:active-profiles
that is longer full form ref and doc

mvn help:help

help:active-profiles
  Displays a list of the profiles which are currently active for this build.

help:all-profiles
  Displays a list of available profiles under the current project.
  Note: it will list all profiles for a project. If a profile comes up with a
  status inactive then there might be a need to set profile activation
  switches/property.

help:describe
  Displays a list of the attributes for a Maven Plugin and/or goals (aka Mojo -
  Maven plain Old Java Object).

help:effective-pom
  Displays the effective POM as an XML for this build, with the active profiles
  factored in.

help:effective-settings
  Displays the calculated settings as XML for this project, given any profile
  enhancement and the inheritance of the global settings into the user-level
  settings.

help:evaluate
  Evaluates Maven expressions given by the user in an interactive mode.

help:expressions
  Displays the supported Plugin expressions used by Maven.

help:help
  Display help information on maven-help-plugin.
  Call mvn help:help -Ddetail=true -Dgoal=<goal-name> to display parameter
  details.

help:system
  Displays a list of the platform details like system properties and environment
  variables.

# m2e

http://stackoverflow.com/questions/13040788/how-to-elimate-the-maven-enforcer-plugin-goal-enforce-is-ignored-by-m2e-wa

```xml
<build>
  <pluginManagement>
    <plugins>
      <plugin>
        <groupId>org.eclipse.m2e</groupId>
        <artifactId>lifecycle-mapping</artifactId>
        <version>1.0.0</version>
        <configuration>
          <lifecycleMappingMetadata>
            <pluginExecutions>
              <pluginExecution>
                <pluginExecutionFilter>
                  <groupId>org.apache.maven.plugins</groupId>
                  <artifactId>maven-enforcer-plugin</artifactId>
                  <versionRange>[1.0.0,)</versionRange>
                  <goals>
                    <goal>enforce</goal>
                  </goals>
                </pluginExecutionFilter>
                <action>
                  <ignore />
                </action>
              </pluginExecution>
            </pluginExecutions>
          </lifecycleMappingMetadata>
        </configuration>
      </plugin>
    </plugins>
  </pluginManagement>
</build>
```
 
### Spring Boot

     <packaging>${packaging.type}</packaging>

to the POM file and then setting different profiles for JAR and WAR:

      <profiles>
        <profile>
          <id>jar</id>
          <properties>
            <packaging.type>jar</packaging.type>
          </properties>
        </profile>
        <profile>
          <id>war</id>
          <properties>
            <packaging.type>war</packaging.type>
          </properties>
          <dependencies>
            <dependency>
              <groupId>org.springframework.boot</groupId>
              <artifactId>spring-boot-starter-tomcat</artifactId>
              <scope>provided</scope>
            </dependency>
          </dependencies>
        </profile>
      </profiles>

Not that both .jar and .war can be run with  
`java -jar name.war`

## Tycho

Version increase

`mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=1.1.0-SNAPSHOT`
