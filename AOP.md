# AOP(Aspect Oriented Programing)
AOP란 관점지향프로그래밍을 말하는 것으로 기존의 OOP의 대체개념이 아닌 보완의 개념으로써 도입된 시스템이다.
개발시에 발생되는 중복사항(log,transaction,Defensive programming 등)이 있는데 이런 사안들은
OOP만으로 개발을 할시 연결되는 대상에게 관여되는 부분을 완전히 배제할수 없었다.
그래서 AOP에선 cross cutting concerns(교차 관점)과 core concerns(핵심 관점)로 구분하여
두개의 개념이 교차되어 관여되는 부분을 JoinPoint라 하였다.

# OOP(Object Oriented Programing)
- 정보은닉(encapsulation), 추상화(Abstraction), 상속(inheritance), 다형성(Polymorphism)의 개념을 보유
- 객체라는 요소로 실제 세상을 추상화하여 컴퓨터 시스템으로 구현하고자 하는 방향성
- 객체를 추상화하고 나온 것 을 캡슐화(encapsulation)한 뒤, 구체화(Specialization)와 일반화(Generaliztion)를 통해 계층구조(hierarchy)를 형성한 클래스인
  Bean과 Application을 상속(inheritance)또는 구현(implementations)하고 인스턴스화를 통해 다형성을 가지게되도록 하는 프로그래밍 방법론
- 재사용성+확장성을 위한 인터페이스(interface)를 통한 구현 방식
- interface를 통해 책임(Responsibility)를 줄여서 접근한다 ≒ coupling을 낮춘다