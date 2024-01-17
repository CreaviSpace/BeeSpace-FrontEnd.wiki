# 컨벤션

## 네이밍 컨벤션

### 폴더

- 폴더명은 카멜 케이스로 구성되어야 한다.
- `.ts` 파일

```
 💡 ex) `hooks/useHook`
```


### 파일

- 파일명은 카멜 케이스로 구성되어야 한다.
- `.tsx` 파일
```
 💡 ex) `camelCase`
```



### 변수

- 변수명은 카멜 케이스로 구성되어야 한다.

```
💡 ex) `camelCase`
```


### 함수
    
    익명 함수(anonymous function)는 화살표 함수로(arrow function), 이름 있는 함수(named function)는 function 키워드로 정의한다.
    
- 함수 컴포넌트는 파스칼 케이스(pascal case)의 형태로 구성되어야 한다.

```
  💡 ex) `fuction PascalCase()`
```

- 함수명은 동사+명사 형태로 구성되어야 한다.
        
```
  💡 ex) `fuction getUserInfomation()`
```
        
- **이벤트 리스너 관련 함수**는 (`handle~`)로 구성되어야 한다.
- **어떤 값을 가져오는 것과 관련된 함수**는 (`get~`)로 구성되어야 한다. (Read)
- **어떤 값을 세팅하는 것과 관련된 함수**는 (`set~`)로 구성되어야 한다. (Create, Update, Delete)
- **Boolean값**은 전부 `is~`으로 구성되어야 한다.

<br/>

---

<br/>

## 커밋 컨벤션

### 구조

기본 적인 커밋 메시지 구조는 **`제목`,`본문`,`꼬리말`** 세가지 파트로 나누고, 각 파트는 빈줄을 두어 구분한다.

```jsx
type : subject

body

footer

```

### Commit Type

타입은 태그와 제목으로 구성되고, 태그는 영어로 쓰되 첫 문자는 대문자로 한다

- `feat` : 새로운 기능 추가
- `modify` : 코드 수정 작업
- `fix` : 버그 수정
- `docs` : 문서 추가 및 수정
- `design` : UI / style 추가 및 수정
- `style` : 기능에 영향을 주지 않는 사소한 코드 또는 언어 변경
- `refactor` : 코드 리펙토링
- `test` : 테스트 코드, 리펙토링 테스트 코드 추가
- `chore` : 빌드 업무 수정, 패키지 매니저 수정
- `rename` : 파일 혹은 폴더명을 수정하거나 옮기는 작업
- `remove` : 파일을 삭제하는 작업
- `setting` : 세팅 관련된 작업


### footer
 
- 꼬리말은 `optional`이고 `이슈 트래커 ID`를 작성한다.
- 꼬리말은 `"유형: #이슈 번호"` 형식으로 사용한다.
- 여러 개의 이슈 번호를 적을 때는 `쉼표(,)`로 구분한다.
- 이슈 트래커 유형은 다음 중 하나를 사용한다.
- `Fixes`: 이슈 수정중 (아직 해결되지 않은 경우)
- `Resolves`: 이슈를 해결했을 때 사용
- `Ref`: 참고할 이슈가 있을 때 사용
- `Related to`: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
- **`ex) Fixes: #45 Related to: #34, #23`**

<br/>

```
💡 ex) 🎨design: 로그인 모달 UI 수정

     Resolves: #45
```

<br/>

---

<br/>

## Branch

1. lssues 생성
    - 작업 내용 작성
    - 해당 작업 내용

<br/>

2. 이슈에 대한 Branch 생성
    - 이슈 작성
    - Development에서 Create a branch
    - branch에 추가 후 PR

<br/>

3. PR
    

