https://m.blog.naver.com/PostView.nhn?blogId=ktm0122&logNo=20167641378&proxyReferer=https:%2F%2Fwww.google.com%2F

```C
template< typename C >
void Print2nd( const C& container )
{
    C::iterator* x;
    ...
}
```


이러한 상황에서, 

언뜻 보면, 

C::iterator에 대한 포인터인 지역 변수로서 x를 선언하고 있는 것 같지만, 

우연히 const_iterator라는 이름을 가진 정적 데이터 멤버가 C에 들어있고, 

x가 다른 전역 변수의 이름이라면 그냥 C::const_iterator와 x를 피연산자로 한 곱셈 연산이 된다.


즉 여기서 C::iterator 가 그냥 값인지, 아니면 type 인지 가르쳐줄 필요가 있다.

가르쳐주지 않는다면 C::iterator 를 기본적으로 타입이 아니라고 생각하기 때문에, 

typename C::iterator *x;

이런식으로 typename 키워드를 붙여서 타입이라는 것을 정확히 명시 해준다.