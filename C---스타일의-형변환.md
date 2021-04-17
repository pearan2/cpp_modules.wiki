https://vallista.tistory.com/entry/C-C-Style-Cast-C-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BA%90%EC%8A%A4%ED%8A%B8



## CPP [형변환](https://mynameisdabin.tistory.com/20)

- C언어에서 사용하던 (int)value; 와 같은 형태의 연산은 오래된 형변환 또는 C스타일 형변환 이라고 함.
    - 위 방법의 경우 여러가지 에러가 발견해도 디버깅이 어렵고 그저 소괄호만 있기에 가독성이 떨어질 수 있음
- C++에서는 4가지 형변환 연산자를 제공
    - static_cast
    - dynamic_cast
    - reinterpret_cast
    - const_cast

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/38bd41a7-e808-42e1-b38c-f77d247f8ce7/_2021-04-01__3.57.08.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/38bd41a7-e808-42e1-b38c-f77d247f8ce7/_2021-04-01__3.57.08.png)

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/11497ddf-0a0e-4b28-a196-24bd3f4ca23d/_2021-04-01__6.50.19.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/11497ddf-0a0e-4b28-a196-24bd3f4ca23d/_2021-04-01__6.50.19.png)

### [static_cast](https://blockdmask.tistory.com/236)

- 기본적인 형변환. 컴파일타임에 에러를 띄워줌

### [const_cast](https://blockdmask.tistory.com/240?category=249379)

- 상수형 변수에 사용했을 때 상수형 특징을 없애서 변수에 접근할 수 있게 해줌

### [reinterpret_cast](https://blockdmask.tistory.com/242?category=249379)

- 임의의 포인터 타입끼리의 형변환을 가능하게 해줌
- 가장 위험하므로 정말 필요할 때에만 써야함

### [dynamic_cast](https://blockdmask.tistory.com/241?category=249379)

- 클래스 포인터의 다운캐스팅이 가능하게 해줌
- 물론 업캐스팅도 가능
- 부모클래스의 포인터에 자식객체를 넣었을 때 이를 역추적해서 대입이 가능함.
- 만약 캐스팅 했을 때 캐스팅하려는 객체가 자식객체가 아닐 경우에는 NULL을 반환함
- 물론 반대로 자식 → 부모로도 가능함
- 단 관련이 없는 클래스끼리의 캐스팅은 불가능