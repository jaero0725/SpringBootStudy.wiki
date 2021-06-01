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