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