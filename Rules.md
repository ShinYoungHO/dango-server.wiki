
<br>

## Team Position
 
 - 지주현: Front-end, 팀장
 - 안유원: Front-end
 - 권순기: Front-end
 - 신영호: Back-end

<br></br>
 
## Team Rule

* 10시 ~ 10시 30분: 간단 보고
* 11시 ~ 24시: 모각코
* 24시 ~ 2시: 코드 리뷰 및 회의
<br></br>

  * 2시에는 무조건 모각코 shutdown
  * 토요일은 모각코 안함(파업 방지)


<br></br>
 
## Commit Rule

* Branch 이름: 이슈번호-이슈명  _ex) 8-mainPage_

* commit 규칙: [#이슈번호] 넣고 커밋 _ex) [JAWS-8][Add] LoginPage_

  * Add - 처음 생성 구현

  * Fix - 버그 등을 수정

  * Update - 기능 업데이트

  * Feat - 기능 추가

  * Style - 스타일링

  * Refactor - 리팩토링

<br></br>

## Coding Rule
* Eslint, Prettier

* 함수
  * 모든 기능을 함수로 나누기
    * 최대한 **작은 단위**로, **재사용** 가능하게, **독립적**으로
  * 컴포넌트를 함수로 작성할 때 :  함수 선언식 사용(화살표 함수 X)
  * 내부 함수를 작성할 때 :  화살표 함수 사용

* 변수

  * 상수 : 스네이크 케이스(SNAKE_CASE)

  * 컴포넌트, 컴포넌트 파일 이름 : 파스칼 케이스(PascalCase)

  * 그 외: 카멜 케이스(camelCase)

  * 파라미터 또한 누구나 알아볼 수 있게 작성
    * EX) event.target(o) e.target(x)

* 주석
  * 주석으로 변수 설명
  * 다른 사람이 봤을 때 잘 모를 것 같으면 주석 작성