## 지난 주 피드백 내용

- import에는 *사용을 자제하고 사용하는 가급적 사용하는 클래스만 import해줄 것

적용 중

<br>

- assertThat으로 검증 할경우 usingRecursiveComparison을 사용하는 건 어떤지

X

<br>

- given절의 값 세팅의 경우 private 메서드를 만들어서 재사용하거나 @Before을 사용하는 것은 어떤지

적용 중 (@Before -> @BeforeEach)

<br>

- Vue를 빨리 시작해라

시작

<br>

- Auditing 클래스 운영/관리 측면에서 좀 더 생각해볼것

X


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

-


<br>

## 선행 학습

- Vue.js 공부 (프론트엔드 개발)


<br>

## 질문 사항

- develop -> 브랜치로 merge 
- 백에서 프론트로 message 보낼 때 데이터 가공해서 보낼지
- 성공 응답, 에러 응답 DTO를 각각 만들어야할지
- 응답 Body의 code,message와 응답 Header의 code, message와 일치시키는지
- 값, 타입 체크 등을 컨트롤러, 서비스, DTO 등 어디에서 하는지
- 로그인 Api를 활용하여 로그인을 하고 추가 정보는 입력하는 방식으로 진행하면 좋을 것 같다.

<br>

## 발생 이슈

- N+1 문제

<br>

## 이슈 해결

- fetch join으로 해결

<br>

## 피드백 내용

- develop -> 브랜치 merge 권장 X
- 백, 프론트는 분리해서 생각 (백에서 동일한 메세지로 응답)
- 성공 응답, 에러 응답 동일하게 해도 괜찮음
- 응답 Body의 code, message와 Header의 code, message 동일
- 값, 타입 체크 등 -> 추후 매퍼 사용하게되면 그때 할 수도 있음

<br>

## 향후 개선 사항

- 이슈 크기 항상 고민

