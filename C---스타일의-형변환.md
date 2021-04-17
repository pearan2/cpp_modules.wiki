https://vallista.tistory.com/entry/C-C-Style-Cast-C-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BA%90%EC%8A%A4%ED%8A%B8


정리

double b = 1.1;

int a = (int) b;

이런식의 C 스타일 형변환이 존재하는데, C++ 형변환이 새로 나왔다 그 이유는 ..?

>> C 스타일의 강제 형변환이 연산과정에서 부하를 주고, 또한 안전성을 배제한 채 형변환 되기 때문에 (수많은 런타임 에러를 유발한다)

따라서 C++ 에서는 새로운 형변환을 제공하는데, 아래와 같이 4가지 형변환이 있다. 

- static_cast
- dynamic_cast
- reinterpret_cast
- const_cast


사용법은 

캐스트연산자<데이터 타입> (대상)

이다.



static_cast  >>  기본적인 자료형에 대한 형변환을 제공

dynamic_cast >> 클레스에 대한 형변환을 제공, 자식 -> 부모 의 업캐스팅은 당연히 가능, 부모 -> 자식의 다운캐스팅의 경우 실제 자식객체가 아니였던 것이면 에러를 뱉음.

const_cast >> const 속성을 제거하여, 데이터를 수정 할수 있도록 해줌.

reinterpret_cast >> 포인터와 관련있는 모든 포인터 관련있는 모든 자료형을 캐스팅해줌. c스타일에서 포인터를 서로 강제 캐스팅하던것과 비슷한듯. 아마 거의 쓰지 않아야 할것같다
