## :clipboard: Spring Security in Spring Boot Application
#### Introduction
- SpringSecurity is a framework for securing java-based applications with great flexibility and customizability
- Spring Security provides authentication and authorization support

#### Set up Spring security

~~~xml
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>

<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-security</artifactId>
</dependency>
~~~ 

- 기본적인 설정이 깔림
- AuthenticationManager bean을 등록 -> in-memory 에 user라는 single user를 자동으로 생성 
- static resources를 ignore 한다. ex) /css** , /js/**, ...
- CSRF, XSS, caching 등을 활성화 시킨다. 

#### Defaut user 변경
~~~
spring.security.user.name=alice
spring.security.user.password=alicepw
spring.security.user.roles=USER, ADMIN
~~~

### Configure Spring MVC
- compact 하게 넣어줄 수 있다. 

~~~java

@Configuration
public class WebConfig implements WebMvcConfigurer{
 @Override
 public void addViewControllers(ViewControllerRegistry registry){
   registry.addViewController("/").setViewName("home");
 }

 @Bean
 public SpringSecurityDialect securityDialect() {
   return new SpringSecurityDialect();
 }
}

~~~