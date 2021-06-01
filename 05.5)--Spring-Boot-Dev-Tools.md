## :clipboard: 5. Spring Boot Dev Tools 
- 매번 mvn clean pacakge; mvn spring-boot:run 하기 불편함. 
- 자동화 시킬 필요
- 코드가 업데이트 되면, 자동적으로 애플리케이션을 restart해준다. 

- Simply add the dependency to your POM file

~~~xml
<dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-devtools</artifactId>
</dependency>
~~~

- In Eclipse or STS, as soon as you change the classpath resources and save them, devtools will restart the server
- In Intellij IDEA, you need to run Make Project to trigger a restart
