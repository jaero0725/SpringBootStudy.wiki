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