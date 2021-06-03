# 📋 HATEOAS

## 💡 Introduction 
### ❓ Question 
- REST API도 LEVEL 이 존재 한다.
- HATEOAS란?  : 가장 높은 등급 
- HATEOAS를 JAVA에서 어떻게 구현할 것인가?

### 🏁 목표
- 1) HATEOAS 의 Concept
- 2) HATEOAS 의 구현

## 💡 REST maturity model : REST 성숙도 모델
![image](https://user-images.githubusercontent.com/55049159/120597342-e235cf00-c47f-11eb-96e5-54a1d9b34c32.png)
- level 0 ~ 3 | 이전까지 구현 한 것은 level 2 
- level 2 : Resouces +  연산을 하기 위해 HTTP method를 지정  (대부분의 프로젝트가 level2에 기반)
- level 1 : url 뒷 부분에 연산에 관해 넣어준다. 액션에 대해 별도의 URL 을 넣어준다. 
- level 3 : HATEOAS (level 2 + extra links to navigate through API) request는 차이가 없지만, 링크가 들어간다. 
- 완벽한 RESTful API를 구현하기 위해 HATEOAS를 고려해야 한다.

## 💡 What is HATEOAS?
- Hypermedia As The Engine Of Application State
- One of the constraints of the REST architecture
  ![image](https://user-images.githubusercontent.com/55049159/120597953-a818fd00-c480-11eb-9254-8d1dedce5e7d.png)