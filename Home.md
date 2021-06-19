# 공부용 위키

## GoF 디자인 패턴

### 종류
* 생성 패턴 - 생성방식 결정
    * Factory method - 컴파일 시점 결정
    * Singleton
    * Abstract factory
    * Builder
    * Protorype
* 구조 패턴 - 객체 조직화
    * Adapter - 컴파일 시점 결정
    * Bridge
    * Composite
    * Decorator
    * Facade
    * Fly weight
    * Proxy
* 행위 패턴 - 객체 행위 연관
    * Template method - 컴파일 시점 결정
    * Interpreter - 컴파일 시점 결정
    * Iterator
    * Command
    * Chain of Responsibility
    * State
    * Strategy
    * Mediator
    * Memento
    * Visitor
    * Observer

## 객체지향 프로그래밍(OOP:Object Oriented Programming)
개체 단위로 프로그램을 해석과 구성, 메시지를 주고받으면서 데이터를 처리함므로 모듈과, 추상화, 캡슐화
클래스와 클래스간의 사이에는 관계가 있고 객체와 객체사이에는 메시지가 있음
객체단위의 데이터 접근 제어는 캡슐화, 클래스단위 데이터 접근 제어는 추상화

### 요소
* 메서드 : 객체가 수행하는 기능
* 객체 : 클래스의 인스턴스, 고유의 데이터를 가지는 단위
* 클래스 : 공통된 객체들의 집합, 집단의 속성과 행위를 정의한 것, 객체의 명세
* 메시지 : 객체사이의 상호작용하는데 사용되는 수단으로 전통적인 함수 호출과는 다른 객체의 통신을 의미함

### 특징
* 캡슐화 : 속성과 메서드를 묶어 객체로 구성
* 추상화 : 공통적인 특성들을 추출해서 프로그램을 더 유연하게 구현함
* 다형성 : 동일한 이름의 메서드를 여러 사양으로 정의
* 정보은닉 : 객체의 일부분만 공개해서 의도하지 않은 동작을 거부함
* 상속성 : 부모 클래스의 속성과 메서드를 상속받아서 사용

## UML

### 관계
* 일반화(Generalization)(IS-A)
* 연관(Association)(HAS-A)
* 의존(Dependency)(use)
* 집합,집약(Aggregation)
* 복합,합성(Composition)
* 실체화(Realization)