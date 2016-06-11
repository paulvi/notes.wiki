[Docs summary](https://github.com/paulvi/spring-projects-links-to-docs-and-examples-summary/blob/master/README.md)

Examples

1. https://github.com/khoubyari/spring-boot-rest-example
2. https://github.com/jrodenbostel/beyond-the-examples [blog](https://justinrodenbostel.com/2014/05/13/part-4-internationalization-in-spring-boot/)
3. https://github.com/citerus/dddsample-core

## Spring Boot

http://stackoverflow.com/questions/23217002/how-do-i-tell-spring-boot-which-main-class-to-use-for-the-executable-jar

## Spring Data & JPA

JPA Inheritance https://en.wikibooks.org/wiki/Java_Persistence/Inheritance

http://stackoverflow.com/questions/27626825/spring-data-jpa-query-by-example

Auditing http://docs.spring.io/spring-data/jpa/docs/current/reference/html/#auditing

[DATAJPA-22 Provide access to EntityManager API for JPA repositories](https://jira.spring.io/browse/DATAJPA-22)
-> [custom example](https://github.com/spring-projects/spring-data-jpa/tree/master/src/test/java/org/springframework/data/jpa/repository/custom), but better look at latest reference

http://www.petrikainulainen.net/programming/spring-framework/spring-data-jpa-tutorial-part-four-jpa-criteria-queries/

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