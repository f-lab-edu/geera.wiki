# Geera Query Language 문법

## 개요

Geera Query Language (GQL)는 프로젝트 관리 시스템에서 이슈를 관리하고 쿼리하기 위해 설계된 쿼리 언어입니다. 

간결함과 가독성에 중점을 두고 있습니다.

## 문법 구조

GQL 쿼리의 기본 구조는 다음과 같습니다 ([EBNF 표기법](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)으로 작성되었습니다)

```sql
query ::= [ condition ( keyword condition)* ]
```

쿼리는 하나 이상의 조건으로 구성되며, 키워드를 사용하여 결합할 수 있습니다.

### 조건 (Condition)
GQL에서 조건은 다음과 같이 형성됩니다

```sql
Condition ::= field op values
```
- `field`: 쿼리할 데이터 필드를 나타냅니다. 
유효한 필드는 아래와 같습니다

|field|설명|
|------|---|
|`ISSUE_ID`|이슈 ID|
|`PROJECT_ID`|프로젝트 ID|
|`ISSUE_TYPE`|이슈 유형|
|`ISSUE_STATUS`|이슈 상태|
|`ISSUE_DESCRIPTION`|이슈 설명|
|`ISSUE_DETAIL`|이슈 상세 정보|
|`ISSUE_CONTRACT_ID`|이슈 담당자 ID|
|`ISSUE_REPORTER_ID`|이슈 발행자 ID|
|`ISSUE_PRIORITY`|이슈 우선순위|
|`SPRINT_ID`|스프린트 ID|
|`CREATE_AT`|생성 시간|
|`TOP_ISSUE`|주요 이슈 여부|

- `op`: 필드에 수행될 연산을 정의합니다. 지원되는 연산에는 `>`, `<`, `>=`, `<=`, `NOT`, `IS`, `IN`, `NOT IN`이 있습니다.
- `values`: 필드와 비교할 값(들)입니다.

### 값 (Values)
값은 단일 값 또는 값 목록으로 지정할 수 있습니다

```sql
values ::= value | "(" value ( "," value )* ")"
```

- `value`: `STRING_LITERAL` 또는 `INT_LITERAL`일 수 있습니다.

### 키워드 (Keywords)
여러 조건을 결합하는 데 사용되는 키워드:

```sql
keyword ::= ( "AND" | "OR" )
```
- `AND`: 두 조건이 모두 참이어야 함을 지정합니다.
- `OR`: 조건 중 하나라도 참이면 됨을 지정합니다.

## 예시
다음은 몇 가지 예시 쿼리입니다:

- 특정 프로젝트의 모든 이슈 찾기: `PROJECT_ID IS 123`
- 높은 우선순위의 이슈 찾기: `ISSUE_PRIORITY > 3 AND ISSUE_STATUS IS "TODO"`
- 사용자 1이 보고한 이슈 또는 스프린트 5의 이슈 찾기: `ISSUE_REPORTER_ID IS 1 OR SPRINT_ID IS 5`