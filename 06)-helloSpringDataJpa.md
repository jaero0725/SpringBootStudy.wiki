
## :clipboard: Spring Data JPA

#### 4. Query Method

- id를 기반으로 해서 조회하기 보다는, 검색을 통해서 조회할 경우가 있다.
- 그 부분에 대해서는 추가적으로 구현해야 한다.
- Spring Data JPA 는 CRUD operations를 제공한다.
- method names에 따라 동적으로 쿼리를 제공한다. 

ex) 
- User findByEmail(String email), 이메일을 기준으로 조회하는 메서드 
 내부적으로 SQL 자동적으로 만들어진다. 이름을 바탕으로 메서드를 자동으로 만들어준다는점. 
- User findByEmailAndPassword(String email, String password) 도 마찬가지로 만들어준다. 
 