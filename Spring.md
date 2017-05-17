[Docs summary](https://github.com/paulvi/spring-projects-links-to-docs-and-examples-summary/blob/master/README.md)

Examples

1. https://github.com/khoubyari/spring-boot-rest-example
2. https://github.com/jrodenbostel/beyond-the-examples [blog](https://justinrodenbostel.com/2014/05/13/part-4-internationalization-in-spring-boot/)
3. https://github.com/citerus/dddsample-core

## Spring Boot

http://stackoverflow.com/questions/23217002/how-do-i-tell-spring-boot-which-main-class-to-use-for-the-executable-jar

## Spring Data & Web

`HandlerMethodArgumentResolver` and `page`, `size` parameters  
http://stackoverflow.com/questions/15578555/spring-data-web-pagination-page-parameter-not-working

## Spring Data & JPA

JPA Inheritance https://en.wikibooks.org/wiki/Java_Persistence/Inheritance

http://stackoverflow.com/questions/27626825/spring-data-jpa-query-by-example

Auditing http://docs.spring.io/spring-data/jpa/docs/current/reference/html/#auditing

[DATAJPA-22 Provide access to EntityManager API for JPA repositories](https://jira.spring.io/browse/DATAJPA-22)
-> [custom example](https://github.com/spring-projects/spring-data-jpa/tree/master/src/test/java/org/springframework/data/jpa/repository/custom), but better look at latest reference

http://www.petrikainulainen.net/programming/spring-framework/spring-data-jpa-tutorial-part-four-jpa-criteria-queries/

### Specification vs Join

http://stackoverflow.com/questions/29348742/spring-data-jpa-creating-specification-query-fetch-joins

```java
@Query(value = "select g from Gene g left join fetch g.attributes join fetch g.aliases where g.symbol = ?1 order by g.entrezGeneId")
List<Gene> findBySymbol(String symbol);
```

### Spring Data repository unit testing

- http://stackoverflow.com/questions/23435937/how-to-test-spring-data-repositories -> https://github.com/mmnaseri/spring-data-mock
- http://g00glen00b.be/testing-spring-data-repository/ -> https://github.com/springtestdbunit/spring-test-dbunit
- http://www.petrikainulainen.net/programming/spring-framework/spring-data-jpa-tutorial-integration-testing/

## i18n

- http://viralpatel.net/blogs/spring-3-mvc-internationalization-i18n-localization-tutorial-example/
- http://stackoverflow.com/questions/9605828/email-internationalization-using-velocity-freemarker-templates
- http://www.mkyong.com/spring/spring-resource-bundle-with-resourcebundlemessagesource-example/

```
@EnableTransactionManagement
@SpringBootApplication
@EnableConfigurationProperties({ SysSettings.class })
public class Application extends WebMvcConfigurerAdapter {
 
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
 
    @Bean
    public LocaleResolver localeResolver() {
        SessionLocaleResolver slr = new SessionLocaleResolver();
        slr.setDefaultLocale(Locale.CHINA);
        return slr;
    }
 
    @Bean
    public LocaleChangeInterceptor localeChangeInterceptor() {
        LocaleChangeInterceptor lci = new LocaleChangeInterceptor();
        lci.setParamName("lang");
        return lci;
    }
 
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(localeChangeInterceptor());
    }
 
}
```
http://stackoverflow.com/questions/24786962/define-default-locale-and-treat-exceptions-for-spring-locale-interceptor
```
<bean id="localeChangeInterceptor"
   class="org.springframework.web.servlet.i18n.LocaleChangeInterceptor">
    <property name="paramName" value="lang" />
</bean>

<bean id="localeResolver"
    class="org.springframework.web.servlet.i18n.CookieLocaleResolver">
    <property name="defaultLocale" value="pt" />
</bean>
```


##　Ｔｅｍｐｌａｔｅ　Ｅｎｇｉｎｅｓ

http://stackoverflow.com/questions/3168559/why-would-i-use-a-templating-engine-jsp-include-and-jstl-vs-tiles-freemarker

## Tomcat

https://github.com/wacai/spring-boot-starter-logback-access

Use Java 6

        <tomcat.version>7.0.59</tomcat.version> <!-- for Java6: default Tomcat 8 requires Java 7-->
        <!-- for Java6: JTA API compatibility - see dependencyManagement section
While the Java Transaction API itself doesn’t require Java 7 the official API jar contains classes that
have been built to require Java 7. If you are using JTA then you will need to replace the official JTA 1.2
API jar with one that has been built to work on Java 6. To do so, exclude any transitive dependencies
on javax.transaction:javax.transaction-api and replace them with a dependency on
org.jboss.spec.javax.transaction:jboss-transaction-api_1.2_spec:1.0.0.Final
         -->
    </properties>
 

    <dependencyManagement>
         <dependencies>
            <dependency>
                <!-- Import dependency management from Spring Boot -->
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- for Java6: from spring-boot-starter-tomcat -->       
            <dependency>
                <groupId>org.apache.tomcat.embed</groupId>
                <artifactId>tomcat-embed-core</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <dependency>
                <groupId>org.apache.tomcat.embed</groupId>
                <artifactId>tomcat-embed-el</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <dependency>
                <groupId>org.apache.tomcat.embed</groupId>
                <artifactId>tomcat-embed-logging-juli</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <dependency>
                <groupId>org.apache.tomcat.embed</groupId>
                <artifactId>tomcat-embed-websocket</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <!-- for Java6: 2 more from spring-boot-starter-jdbc--> 
            <dependency>
                <groupId>org.apache.tomcat</groupId>
                <artifactId>tomcat-jdbc</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <dependency>
                <groupId>org.apache.tomcat</groupId>
                <artifactId>tomcat-juli</artifactId>
                <version>${tomcat.version}</version>
            </dependency>
            <!-- for Java6: exclude any transitive dependencies on javax.transaction:javax.transaction-api 
            and replace them with a dependency on org.jboss.spec.javax.transaction:jboss-transaction-api_1.2_spec:1.0.0.Final -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-data-jpa</artifactId>
                <version>${spring-boot.version}</version>
                <exclusions>
                    <exclusion>
                        <groupId>javax.transaction</groupId>
                        <artifactId>javax.transaction-api</artifactId>
                    </exclusion>
                </exclusions>
            </dependency>
            <dependency>
                <groupId>org.jboss.spec.javax.transaction</groupId>
                <artifactId>jboss-transaction-api_1.2_spec</artifactId>
                <version>1.0.0.Final</version>
            </dependency>
```