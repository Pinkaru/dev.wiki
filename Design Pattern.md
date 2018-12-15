# Design Pattern

## 디자인 패턴이란?

* 소프트웨어를 설계할 때 재사용을 목적에 두고 만들기 위함
* 이미 만들어져 잘 동작하는 것을 다시 만들 필요가 없음!
* 패턴이란
    * 공통되는 설계 문제 및 해결책의 유사점을 패턴이라 부른다
    * 패턴은 공통의 언어를 만들어준다

## 디자인패턴이 필요한 이유?

* 인터페이스에 맞춰서 변화에 열려있는 코드 작성
* 캡슐화를 이용, 바뀌는 부분과 바뀌지 않는 부분을 분리

### 디자인 패턴의 구성

* 컨텍스트 (Context)
    * 문제가 발생하는 상황 -> 패턴 적용 가능
* 문제 (Problem)
    * 해결해야 할 이슈
    * 제약사항 및 영향력 고려 필요
* 해결방법 (Solution)
    * 문제를 해결하도록 설계를 구성하는 요소 및 관계, 책임, 협력 관계 등을 기술
    * 구체적인 구현 방법이어야 함
    * 언어에 의존적이지 않아야 함
    * 다양한 상황에 적용가능한 템플릿이어야 함

### 디자인 패턴 종류

#### GoF 디자인 패턴
* Gang of Four
    * Erich Gamma, Richard Helm, Ralph Johnson, John Vissides
    * 디자인 패턴을 구체화 하고 체계화 함
    * 23가지 패턴 

|<center>Creational</center>|<center>Structural</center>|<center>Behavioral</center>|

|추상 팩토리(Abstract Factory)|어댑터(Adapter)|책임연쇄(Chain of Responsibility)|

| First Header | Second Header | Third Header | 

| :------------ | :-----------: | -------------------: | | First row | Data | Very long data entry | | Second row | **Cell** | *Cell* | | Third row | Cell that spans across two columns || [Table caption, works as a reference][section-mmd-tables-table1]

출처: http://poorman.tistory.com/352 [poorman]