# 공부용 위키

[디자인 패턴](https://github.com/hcwd01/hcwd01/wiki/%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4)

[객체지향 프로그래밍(OOP:Object Oriented Programming)](https://github.com/hcwd01/hcwd01/wiki/%EA%B0%9D%EC%B2%B4%EC%A7%80%ED%96%A5-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D(OOP:Object-Oriented-Programming))

[통합 모델링 언어(UML:Unified Modeling Language)](https://github.com/hcwd01/hcwd01/wiki/%ED%86%B5%ED%95%A9-%EB%AA%A8%EB%8D%B8%EB%A7%81-%EC%96%B8%EC%96%B4(UML:Unified-Modeling-Language))

[객체지향 분석 방법론](https://github.com/hcwd01/hcwd01/wiki/%EA%B0%9D%EC%B2%B4%EC%A7%80%ED%96%A5-%EB%B6%84%EC%84%9D-%EB%B0%A9%EB%B2%95%EB%A1%A0)

## 코드 부여 방식

* 연상코드 : 명칭이나 약어등 대상의 특성을 표시
* 블록코드 : 일정 블록(자리수)의 구분으로 그룹화
* 순서코드 : 단순 일련번호
* 블록순서코드 : 블록코드로 종류를 구분하고 순서대로 번호부여
* 그룹분류코드 : 여러 블록으로 구분, 각 자리수별로 의미가 있음
* 10진분류코드 : 그룹분류코드의 응용, 분류가 증가할 때마다 맨뒤에 숫자가 추가됨
* 끝자리분류코드 : 덧붙인 코드
* 표의숫자코드 : 대상 자료의 물리적인 수치를 코드화, 연상코드와 비슷함
* 합성코드 : 여러 코드를 같이 사용

## 성능지표
* 응답시간(Response Time) : 사용자 측면에서 요청보낸시점부터 결과가 화면에 보여질 때까지 시간
* 업무량/처리량(Throughput) : 피크 타임(최대부하시간대)에 시스템이 처리해야하는 단위시간단 최대 업무처리 건수
* 가용성(Availability) : 시스템을 정상적으로 사용할 수 있는 시간
* 사용율(Utilization) : 시스템 자원 사용 척도

## 자료사전 기호
* = : 자료 정의
* \+ : 자료 연결
* () : 자료 생략가능
* [|] : 자료 선택
* {} : 자료 반속
* ** : 자료 설명

## 요구사항 검증 방법
* 동료 검토(Peer Review) : 2~3명이 요구사항 명세서를 설명하고 설명을 들으면서 오류를 발견
* 워크 스루(Walk Through) : 시스템 개발 단계 마다 모구사항 명세서를 미리 배포 해서 검토하고 짧은 검토 회의로 오류를 발견
* 인스펙션(Inspection) : 개발단계 산출물을 공식적인 자리에서 검토 및 오류를 발견

## CASE
계획 수립에서 부터 요구사항, 설계 개발 유지보수까지 소프트웨어 생명주기 전과정을 자동화할 수 있도록 지원하는 자동화 도구

## 에자일 방식 개발 방법론 중 XP(eXtreme Programming) 5가치
* 의사소통
* 단순함
* 피드백
* 용기
* 존중

## DBMS 분석시 주요 고려사항
* 가용성
* 성능
* 상호호환성
* 구축비용

## HIPO(Hierarchy Input Process Output)
시스템 분석용 디자인 도구 및 문서화 기법, 모듈들을 계층적으로 표시하고 문서화함, 모듈을 계층적으로 나타낸 도표
* 가시적 도표 : 시스템 전체의 기능과 흐름
* 총체적 도표 : 기능의 입력, 처리, 출력
* 세부적 도표 : 기능의 기본 요소들

## UI 설계원칙
* 직관성 : 쉽게 이해
* 유효성 : 목적 달성
* 학습성 : 쉽게 학습
* 유연성 : 기능 달성과 오류 최소

## 데이터 흐름도(DFD)
### 구성
* 처리(process)
* 자료흐름(data flow)
* 자료 저장소(data store)
* 단말기(terminator)