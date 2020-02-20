## 지난 주 피드백 내용

- develop -> 브랜치 merge 권장 X


- 백, 프론트는 분리해서 생각 (백에서 동일한 메세지로 응답)

적용

- 성공 응답, 에러 응답 동일하게 해도 괜찮음

적용

- 응답 Body의 code, message와 Header의 code, message 동일

고민

- 값, 타입 체크 등 -> 추후 매퍼 사용하게되면 그때 할 수도 있음

적용 예정

- 로그인 Api를 활용하여 로그인을 하고 추가 정보는 입력하는 방식으로 진행하면 좋을 것 같다.

적용



<br>

## 해야 할 일

- API 개발

<br>

- 프론트 개발 및 API 연결

<br>

## 진행 상황

### API 개발

- 지난주 : Entity

- 이번주 : Controller, Service, DTO, TestCode, Exception, ResponseDTO ...


### 프론트 개발 및 API 연결

- 진행 중 -> 레이아웃 70%, API 연동 OK

<br>


## 질문 사항

- HttpStatus Code 4xx ~ 5xx 보내도 되는지 (Vue 단에서 try-catch로 에러를 캐치해야 함)

- 이미지 저장 (Vue vs Spring)

- url 통일 및 네이밍 규칙

- RequestDTO에서 객체처럼 전달해도 되는지

<br>

## 발생 이슈

-

<br>

## 이슈 해결

-

<br>

## 피드백 내용

- 어느 정도는 앞단(Vue)에서 처리할 수 있도록 하는 것도 괜찮음

- 검증 등의 것은 (Vue, Spring) 등 양쪽에서 해주는 것이 Best

- 매퍼 활용 (빌더 가독성 떨어짐)

- 필요한 곳에 양방향 적용

- @DataJpaTest 공부

- Tag의 경우 대문자, 소문자로 통일

<br>

## 향후 개선 사항

- api 서버 -> 코드 개선 (피드백 받은 내용, 코드 정리)

- Vue -> 코드 정리

