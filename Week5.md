## 지난 주 피드백 내용

- ~~API 옵셔널하게 개발~~

-> 적용 예정

- ~~핵심 비즈니스 로직 엔티티에 구현~~

-> 적용 예정

- ~~JSON 포맷을 일치 시키는 것이 좋다~~

-> 적용 예정

- ~~테스트코드 작성을 잘하자~~

-> 적용 예정

<br>

## 해야 할 일
- Entity 설계 및 구현

- 기본 Repository 구현

- gitlab에 merge request 가이드라인에 맞춰 사용

- 테스트코드 작성

<br>

## 진행 상황

### Entity 설계 및 구현

- Entity 설계도 작성 완료 
- Entity 구현 완료 (일단 모두 단방향 관계 매핑을 하였으며 추후에 필요하다고 생각되는경우에만 양방향으로 설정해 줄 예정)
- 생성일, 수정일 자동화를 위한 Auditing 작성 완료

### 기본 Repository 구현

- Spring Data Jpa를 사용하기 위해 각 Entity 별 Repository 인터페이스 구현

### gitlab에 merge request 가이드라인에 맞춰 사용
- Entity MR 완료
- Repository MR 완료

### 테스트코드 작성
- Spring Data Jpa가 제공하는 기본 CRUD에 대한 테스트코드 작성 완료


<br>

## 선행 학습

- Vue.js 공부 (프론트엔드 개발)


<br>

## 질문 사항

- ~~OneToMany 단방향 관계 매핑?~~
- ~~DB 제약조건 때문에 테스트코드 작성시 given의 insert구문이 복잡~~
- 테스트 코드 then절의 assertThat 검증을 어느 범위까지 해줘야하는지


<br>

## 발생 이슈

- #2-entity-#23과 같은 브랜치 명을 사용하면 #23을 인식 못함
- 깃 이슈 -> 처음 clone을 develop만 해왔을 경우 문제 생김
- 이슈를 너무 잘게 쪼갬 (entity 를 엔티티, 엔티티 레포지토리, 엔티티 레포지토리 테스트로 쪼갬) -> develop에 반영 전에 테스트 코드 실행 불가

<br>

## 이슈 해결

- 브랜치 네이밍 규칙을 새로 검토 중
- 최초 clone을 하면 master밖에없는데 git checkout -t origin/develop으로 원격 브랜치를 끌어서 쓰면 해결
- 이슈를 나누는 것에 좀 더 신중히 생각

<br>

## 피드백 내용

- import에는 *사용을 자제하고 사용하는 가급적 사용하는 클래스만 import해줄 것
- assertThat으로 검증 할경우 usingRecursiveComparison을 사용하는 건 어떤지
- given절의 값 세팅의 경우 private 메서드를 만들어서 재사용하거나 @Before을 사용하는 것은 어떤지
- Vue를 빨리 시작해라
- Auditing 클래스 운영/관리 측면에서 좀 더 생각해볼것

<br>

## 향후 개선 사항

- 테스트 코드에서 연관된 객체를 생성할 때에 given절의 반복되는 값 세팅 과정을 메서드 등을 통해 최대한 재사용
