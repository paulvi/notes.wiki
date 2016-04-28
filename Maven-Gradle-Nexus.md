
# Maven, Gradle, Nexus

by Paul Verest 微保罗   
商旅事业部  高级架构师  
Business Travel Division   Senior Architect  

2016-3-9, 2016-3-17

### About Demo

Using 

- STS 3.7.3 (Gradle IDE, m2e) + Gradle IDE Pack (Gradle (Enide), Gradle Editor, StartExplorer)
- Gradle 2.10
- Maven 3.3.9
- markdown (*.md)

https://spring.io/tools/sts 
http://marketplace.eclipse.org/content/gradle-ide-pack
http://marketplace.eclipse.org/content/markdown-text-editor
Maven <http://maven.apache.org/> and Gradle <http://gradle.org/>

## Intro

In bee2c project that has been sticking for too long with Ant build,
we are to switch to Gradle skipping Maven.
Are we first within ZTE Java development to adopt Gradle?

Maven has become standard for Java builds, e.g. by default supported in IDEs, 
CI servers like Jenkins. So why Gradle?

Gradle is continuation. Many standards set by Maven, e.g. standard folder layout (`src/main/java`),
running all unit test (in `src/test/java`) are defaults in Gradle.

Gradle is growing. After Google selected gradle as main build system for Android the adoption has quickened.
And before that Gradle substituted Maven in Spring framework and Hibernate open source projects.
So many companies that want universal approach for server and Android adopt Gradle.

Gradle is flexible. For Maven it is often "is there plugin", if not, then it is impossible.
With Gradle one can do anything using Gradle DSL (based on Groovy).
Not recommended to go too dip, but after some year you can quickly find a snippet that can solve independent problem.

Gradle is not breaking. For start Gradle can be as second build, 
because unlike Maven it is easier configured to use non-standard folders layout,
and use jars from libs folder. (While Maven build often makes build dependent on network connection )

Read more about Maven <http://maven.apache.org/> and Gradle <http://gradle.org/>

## Maven

Maven is now used in 60-80% of projects worldwide.
We are to skip it in 

1) Maven standard folder layout

![](images/maven-standard-folder-layout.png)

<https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html>

2) Running unit test by default

	(terminal demo)

3) Declarative Dependency Management

	(m2e demo)

4) (Jar) Repositories
local Maven repo -> (company Nexus server ->) Maven Central


If you know how to build one Maven project, you know how to build any
	`mvn package`

## Gradle
1) Maven standard folder layout is default (convention over configuration) 


Android Gradle Eclipse Compatible

	sourceSets {
		main {
			manifest {
				srcFile 'AndroidManifest.xml'
			}
			java {
				srcDir 'src'
			}
			res {
				srcDir 'res'
			}
			assets {
				srcDir 'assets'
			}
			resources {
				srcDir 'src'
			}
			aidl {
				srcDir 'src'
			}
		}
	}
	
2) Running unit test by default (the same)

	:compileJava
	:processResources
	:classes
	:jar
	:assemble
	:compileTestJava
	:processTestResources
	:testClasses
	:test
	:check
	:build

3) Declarative Dependency Management	

	dependencies {
		compile 'org.hibernate:hibernate-core:4.1'
		testCompile 'junit:junit:4.+'		
	}

4) (Jar) Repositories

	repositories{
		mavenCentral()
		//mavenLocal()
		//maven {url "url:http://repo.company.com"}
	}


## Nexus

	Nexus <http://www.sonatype.org/nexus/>, has many features 
	but I would recommend only use it as mirror (jar cache)
	
	You can use its UI for searching jar  (similar to <http://mvnrepository.com> and <http://search.maven.org/> )


### Usage

Configure `~/.m2/settings.xml` for Maven, `~/.gradle/init.gradle` for Gradle

#### Nexus usage with maven

`~/.m2/settings.xml`

	<settings>
	  <mirrors>
	    <mirror>
	      <!--This sends everything else to /public -->
	      <id>nexus</id>
	      <mirrorOf>*</mirrorOf>
	      <url>http://nexusserver:8081/nexus/content/groups/public</url>
	    </mirror>
	  </mirrors>
	</settings>  

#### Nexus usage with gradle

	// https://docs.gradle.org/current/userguide/init_scripts.html
	allprojects {
	    repositories {
			maven {
				url "http://nexusserver:8081/nexus/content/groups/public"
			}
		}	
	}

When you build some non team projects, you may disable Nexus usage by renaming those files.

That's all, folk!

### If you want to learn more

Open <http://10.204.36.32:8081/nexus> (listed in Jenkins <http://10.18.223.236:8080/>)

- browse for something, e.g. `spring-core` (will be much faster than <http://10.204.36.32:8081/nexus>, and of course <http://search.maven.org/>)

Talk to Paul or 周文彦 


## More about Gradle Special features

### Installing

[download](http://gradle.org/gradle-download/) Complete distribution e.g. `gradle-2.11-all.zip`, see `getting-started.html`:

	put `%JAVA_HOME%\bin;%GRADLE_HOME%\bin;%MAVEN_HOME%\bin;` in `Path`

### Gradle GUI	

	gradle --gui

### Gradle tasks

	$ gradle dep
	
	task showUsedRepos << {
		println "All used repos:"+repositories.collect { it.name }
	}

	$ gradle show
	
	task copyLibs(type: Copy) {
		from configurations.compile into 'lib' // ! not libs
	}

	$ greadle copyLibs	
	
## Conclusion

Maven and Gradle are mostly replacable build tools.
Nexus is repository mamanger we use to mirror/cache jars from remote repositories.

## Android 

docs about gradle android plugin
<http://tools.android.com/tech-docs/new-build-system/user-guide>

Examples on GitHub

1. <https://github.com/Goddchen/Android-Gradle-Examples> 	
	
## Links


http://viralpatel.net/blogs/introduction-apache-maven-build-framework-build-automation-tool/
http://www.infoq.com/news/2008/08/van-zyl-eclipse-sonatype-maven	

https://cwiki.apache.org/confluence/display/MAVEN/Roadmap
http://books.sonatype.com/mvnref-book/reference/pom-relationships-sect-pom-best-practice.html

TODO
<http://www.infoq.com/presentations/gradle-maven>
<http://www.infoq.com/presentations/gradle-scale>

http://www.infoq.com/presentations/spring-boot-microservices

Quotes "https://www.go.cd/2016/01/17/not-done-unless-its-done.html" https://www.go.cd/2016/01/17/not-done-unless-its-done.html
