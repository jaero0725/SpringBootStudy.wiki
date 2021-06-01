## :clipboard: 1. Spring Boot project 생성 방법
###  Spring Initializr 
> 1)  http://start.spring.io <br>
> : online Spring Boot application generator  (온라인으로 부트 페이지 만들기 가능) <br>
> 2) the zip file was downloaded <br>
> 3) upzip the file <br>
> 4) inport maven project into our IDE <br>

###  Using Intellij IDEA
> you can create a Spring Boot project from Intellij IDEA by selecting File  <br>
> new -> project -> spring Initializr <br>

## :clipboard: Spring Boot project Structure
![image](https://user-images.githubusercontent.com/55049159/120262239-664b5380-c2d4-11eb-83b3-43f154c0a861.png)
![image](https://user-images.githubusercontent.com/55049159/120262268-6ea38e80-c2d4-11eb-8d49-95827f107558.png)

> static folder is used for serving web static content, all the html, css, js, etc <br>
> templates folder is a place where you put all the thymeleaf templates  <br>

> #### <span style="color:red">주의사항</span>
> JAR 파일로 패키징할때 /src/main/webapp 디렉토리를 사용하면 안된다. <br> 
> 따라서 JAR파일로 generate 할때 ignore 된다. 

## :clipboard: 2. Looking at SpringBoot Project (pom.xml)
![image](https://user-images.githubusercontent.com/55049159/120262638-030df100-c2d5-11eb-9db1-04d9564e92d8.png)
> pom.xml 자체가 계층 구조로 이루어져있다. <br>
> spring-boot-starter-parent : ctrl + 마우스클릭 -> 들어가짐 <br>
> spring-boot-dependendies  : 버전을 다 명시해 놓음. <br>
> dependencyManagement : 각각의 dependency 버전 등을  설정해주는 부분, 상속을 받음. <br> 
> 부모가 설정해둔 값을 properties 에서 재정의가 가능한다. <br>
> pluginManagement : plugin에 관한 설정 정보  <br>
> 일반적으로 다 설정해놓은 것을 상속받아서 사용한다.  <br> 


![image](https://user-images.githubusercontent.com/55049159/120262712-305a9f00-c2d5-11eb-9f98-95a3892212a3.png)
> spring-boot-starter-web : 웹개발하는데 필요한 라이브러리, 설정 자동적으로 구축 

![image](https://user-images.githubusercontent.com/55049159/120265281-a281b280-c2da-11eb-8bd0-19eb2178dae3.png)
> The Spring Boot Maven Plugin provides Spring Boot support in Maven, letting you <br> 
> 1) package executable jar or war archives  <br> 
> 2) run spring boot applications <br> 

> Fat jar를 만든다. (기존 JAR에 각종 의존성, tomcat이 들어감) 

![image](https://user-images.githubusercontent.com/55049159/120265546-43706d80-c2db-11eb-9dbb-7cd2991e9ad7.png)
> repackage 해서, Fat jar 가 만들어짐 - spring-boot와 관계된 jar 파일  

## :clipboard: 3. Application entryPoint Class 

![image](https://user-images.githubusercontent.com/55049159/120266488-f8eff080-c2dc-11eb-98a3-f2e50e5a65c5.png)

> @SpringBootApplication annotation is a composed annotation <br> 
> @EnableAutoConfiguration enables SpringBoot’s auto-configuration support <br> 
> @ComponentScan enables component scanning of current package <br>  
> Also recursively scans sub-packages <br>  
> @Configuration indicates that this class is a Spring configuration class. <br>  

#### WebApplicationType 
- NONE : the application should not run as a web application and should not start an embedded web server
- REACTIVE : the application should run as a reactive web application and should start an embedded reactive web server
- SERVLET : the application should run as a servlet-based web application and should start an embedded servlet web server
- default : 라이브러리를 확인하고 설정 

## :clipboard: 4. More on Component Scanning 
![image](https://user-images.githubusercontent.com/55049159/120267897-d57a7500-c2df-11eb-9208-9a5a929189a3.png)
- 모든 패키지를 를 root 패키지에 넣으면 default scanning 으로 괜찮지만,
- 다른곳에 있는 패키지를 빈 등록 하고 싶다면, 구체적으로 어떤 패키지가 있는지 명시해줘야 한다. 
- 루트 패키지 안에 entrypoint class를 넣으면 문제가 없음.
- entryPoint class가 있는 패키지만 빈으로 등록해준다는 뜻. 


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

## :clipboard: 6. Spring MVC 
![image](https://user-images.githubusercontent.com/55049159/120278729-9acd0880-c2f0-11eb-9faf-b600ea1a4ded.png)
- thymeleaf 사용 

#### Static Content 
- 정적인 자원
- /static or /public directory로 만든다.
- HTML, CSS, Javascript, images, etc, ...

#### Templates
![image](https://user-images.githubusercontent.com/55049159/120279208-23e43f80-c2f1-11eb-81fc-ce50c0d53adc.png)
- template engines : Thymeleaf, FreeMarker, Mustache
- Thymeleaf is a popular template engine
- Thymeleaf Engine will parse Thymeleaf Template.
- It uses Java data to replace the positions marked on the Thymeleaf Template 
- 데이터와 틀을 컴비네이션해서 view를 만든다. 

## :clipboard: 7. Application Properties  
