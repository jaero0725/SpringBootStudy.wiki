## :clipboard: 4. More on Component Scanning 

![image](https://user-images.githubusercontent.com/55049159/120267897-d57a7500-c2df-11eb-9208-9a5a929189a3.png)
- 모든 패키지를 를 root 패키지에 넣으면 default scanning 으로 괜찮지만,
- 다른곳에 있는 패키지를 빈 등록 하고 싶다면, 구체적으로 어떤 패키지가 있는지 명시해줘야 한다. 
- 루트 패키지 안에 entrypoint class를 넣으면 문제가 없음.
- entryPoint class가 있는 패키지만 빈으로 등록해준다는 뜻. 