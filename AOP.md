# AOP(Aspect Oriented Programing)
AOP란 관점지향프로그래밍을 말하는 것으로 기존의 OOP의 대체개념이 아닌 보완의 개념으로써 도입된 시스템이다.
개발시에 발생되는 중복사항(log,transaction,Defensive programming 등)이 있는데 이런 사안들은
OOP만으로 개발을 할시 연결되는 대상에게 관여되는 부분을 완전히 배제할수 없었다.
그래서 AOP에선 cross cutting concerns(교차 관심점)과 핵심관점(수정하시요)로 구분하여
두개의 개념이 교차되어 관여되는 부분을 JoinPoint라 하였다.

# OOP(Object Oriented Programing)
- 객체지향프로그래밍으로 객체를 인스턴스화 시켜 사용하는 개념을 담음.
- 정보은닉, 추상화 ,상속, 다형성의 개념을 보유
- 모듈 개념
