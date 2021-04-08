http://andyader.blogspot.com/2013/11/c-private.html


결론

private 는 인스턴스 단위가 아니라 클레스 단위이다.

즉, 인스턴스 A와 인스턴스 B가 결국 같은 클레스라면, A의 맴버함수에서 B의 인스턴스를 참조할 때

private 맴버 또한 참조가능 한 것이다. (자기자신이 자신의 맴버를 참조하는 것 처럼)



마치 같은 클레스의 인스턴스 끼리는 기본 friend 모드로 동작하는 것이다.


friend 란 ?

https://genesis8.tistory.com/98

