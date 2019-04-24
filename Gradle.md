
http://stackoverflow.com/questions/27349972/spring-boot-and-jpa-2-0

configurations.all {
    resolutionStrategy.eachDependency { DependencyResolveDetails details ->
        // Use Hibernate 4.2
        if (details.requested.name == "hibernate-entitymanager") {
            details.useTarget "org.hibernate:hibernate-entitymanager:4.2.16.Final"
        }
        // Use JPA 2.0
        if (details.requested.name == "hibernate-jpa-2.1-api") {
            details.useTarget "org.hibernate.javax.persistence:hibernate-jpa-2.0-api:1.0.1.Final"
        }
    }
}



- https://services.gradle.org/distributions

## plugins

- https://github.com/researchgate/gradle-release
- https://github.com/bmuschko/gradle-nexus-plugin
- https://github.com/johnrengelman/shadow (fat jar)


## extra

- http://stackoverflow.com/questions/13210037/how-to-use-sonatype-nexus-with-gradle-to-proxy-repsitories

// https://docs.gradle.org/current/userguide/init_scripts.html

Put a file called `init.gradle` (or `init.gradle.kts` for Kotlin) in the `USER_HOME/.gradle/` directory.

```gradle
/* add looking-up in local Maven repo, don't download twice! */
allprojects {
    repositories {
        mavenLocal()
    }
}
```

- http://stackoverflow.com/questions/22650353/publish-android-library-to-nexus-with-gradle

Fat Jars with Excluded provided Dependencies in Gradle http://www.tuicool.com/articles/aeMR7vi

## Jars

- http://stackoverflow.com/questions/20008324/gradle-multiple-jars-from-single-source-folder
- http://stackoverflow.com/questions/3445825/gradle-how-do-i-build-a-jar-with-a-lib-dir-with-other-jars-in-it

```gradle
task copyDeps(type: Copy) {
    from configurations.runtime into "${buildDir}/deps"
}
```

```gradle
//+ build in RAM drive
if ( file("r:/").exists() ) {
	rootProject.buildDir = 'r:/build/STS372/GradleSTSJavaQuickStart'
}
```

http://www.romseysoftware.co.uk/2012/03/12/gradle-and-utf-8/
```gradle
[ compileJava, compileTestJava ]*.options*.encoding = 'UTF-8'
```

`jar.manifest.writeTo("$buildDir/mymanifest.mf")` http://stackoverflow.com/questions/8973638/how-to-use-gradles-manifest-api-to-insert-a-manifest-mf-file-into-the-root-of