# 프로젝트 소개

<aside>
⭐

Froxy는 개구리를 뜻하는 ‘Frog’와 ‘Proxy’의 합성어로, 사용자가 직접 코드를 실행하지 않고도 결과를 빠르게 확인할 수 있는 서비스입니다. 🐸💻

</aside>

![nestgist](https://github.com/user-attachments/assets/f40ea6df-5135-4295-b502-0bdc5a1cb164)

## ❓왜 만드는지❓

저희가 이미 겪어서 알다시피, 베이직&챌린지 과정을 거치다 보면 그룹원들을 위해 clone해보고 실행하고 구현 정도를 체크해보는 시간이 있었습니다. 그리고 해당 과정은 생각보다 시간도 많이 들고 번거로움이 상당히 있었다고 생각합니다.

⇒ 따라서 이 불편함을 해소하고자 gist를 대신 클론해주고 실행 결과를 구경할 수 있는 서비스를 만들고자 했습니다.

## 동작 흐름

![동작흐름](https://github.com/user-attachments/assets/c50dd934-0bf2-469c-b74a-8bd67690bf5e)

## 프로젝트 아키텍처

![아키텍처](https://github.com/user-attachments/assets/40020e42-eb15-49fa-9e9c-1174273306f1)

### **현재 아키텍처**

- git action을 통한 ci-cd 구축
- 하나의 인스턴스에 mysql을 도커로 세팅

### **미래 아키텍처**

- 서버 인스턴스 분리
- nginx로 https보호
- 무중단 배포

# 진행 상황

## 💻 프론트엔드

- QueryKey Factory를 통한 QueryKey 구조화

  - [Effective Query Key](https://www.notion.so/Effective-Query-Key-d79de4d73c614d53ad92d9f17baaa888?pvs=21)
  - 코드베이스에 산발적으로 작성되어있는 QueryKey를 구조화해 각 도메인마다 **SSOT**로 구성했습니다. 따라서 QueryKey 단일 출처를 통해 QueryKey의 정합성이 깨질 수 있는 문제를 해결했습니다.
  - 복잡한 구조의 쿼리키를 간편하게 사용하기 위해 QueryKeyFactiory를 구현했습니다.
  - 개발자는 API 계층의 코드를 통해서 바로 QueryOption을 만들어 사용할 수 있습니다.
    ![4-1](https://github.com/user-attachments/assets/f2a821f9-55bc-49e8-9c22-15f696f1239a)

  - 도메인(Post) 인터페이스 생성
  - 도메인 API 코드 생성
  - QueryFactory(createQueryOptions)에 API 코드 할당
  - 만들어진 Query Options 컴포넌트 Query Hooks에서 사용

- Adaptor 패턴과 도메인 Model Class를 활용한 프론트엔드 계층화
  - https://velog.io/@eunbinn/modularizing-react-apps
    ![4-2](https://github.com/user-attachments/assets/1ab52654-ff00-4bb6-b172-fd31faaa6599)
  - 프론트에서 서버의 응답 DTO를 각 도메인에 맞는 Model class로 사용
  - 도메인 비즈니스 로직을 모두 Model에서 관리하고, UI계층에서는 Model을 사용
  - 비즈니스 로직 응집, 산탄총 효과 방지
    ![4-3](https://github.com/user-attachments/assets/d287f1c5-c38b-454c-9bde-ed2f478106a7)

두 가지를 통합해 프론트엔드의 계층화 구현

```mermaid
sequenceDiagram
    participant UI
    participant Hooks
    participant Query
    participant API

    UI->>Hooks: useCustomHook 호출
    Hooks->>Query: 데이터 쿼리 요청 (fetch or mutate)
    alt Cache HIT
        Query->>Query: 캐시 데이터 반환
        Query-->>Hooks: 도메인 Model과 쿼리 옵션 전달
    else Cache MISS
        Query->>API: HTTP 요청 전송 (Axios, fetch 등)
        API-->>Query: 응답 데이터 반환 후 Model로 래핑
        Query-->>Hooks: 도메인 Model과 쿼리 옵션 전달
    end
    Hooks-->>UI: 도메인 Model과 상태 전달
    UI->>UI: UI 업데이트
```

- 퍼블리싱

  - 온보딩 페이지 캐러셀
    ![캐러셀](https://private-user-images.githubusercontent.com/125727432/390317794-382f6986-1b1b-4efb-a40e-997801612a74.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQzNzgsIm5iZiI6MTczMzA1NDA3OCwicGF0aCI6Ii8xMjU3Mjc0MzIvMzkwMzE3Nzk0LTM4MmY2OTg2LTFiMWItNGVmYi1hNDBlLTk5NzgwMTYxMmE3NC5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTU0MzhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hODdkNjc4NTViNTYyMjk1MzQ3MzhlNzhkMjFmMGEyYTU3OGU3NjE2NmI3NGQ1NWE4YzJjN2UwMjczNzVkNjRlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.z4EY6xBE9Ff3RFXJPzZPGlufzvsqlMOyUS3WA28i0j0)
  - History Pagination 추가
    ![pagination](https://private-user-images.githubusercontent.com/125727432/389847822-e28a7a31-f7c2-44d5-b3bf-c4dc6b4e7bac.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQzOTksIm5iZiI6MTczMzA1NDA5OSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg5ODQ3ODIyLWUyOGE3YTMxLWY3YzItNDRkNS1iM2JmLWM0ZGM2YjRlN2JhYy5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTU0NTlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02ZjE5YzRiOWViMzE5YjJjMTg2ZDhlMmU4ZGY1MjJmNjU4YTFkMTU4MmE3NTA5N2NjY2MwNzVlMmY4YzYyOTkxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.kg3AIJWSytEe-EgQMI2S24ZsIdjp61lgNk0vfVi5B-8)
  - 반응형 페이지 구현하기
    ![반응형](https://github.com/user-attachments/assets/3f268cb0-7f86-40fb-a79d-21c02c3337ef)

- 예외처리하기

  - 404 not found page 구현하기
    https://github.com/user-attachments/assets/df52268e-a547-441f-95ad-afcfdfaa6156
  - 로그인 loading 페이지 구현하기

    https://github.com/user-attachments/assets/afb08a25-5c0a-405a-8bcc-62477dbd1fd7

  - useSuspenseQuery 사용 시 error fallback 적용하기
    https://github.com/user-attachments/assets/c8d65ae0-451b-4bdb-817c-bdda637ca76a

---

## 💻 백엔드

- search 기능을 tag 말고 title로 필터링하기
- lotus 목록 최신순으로 수정
- 버그 수정
  - user 정보 수정 오류 고침
  - 비로그인 사용자가 서비스를 사용할 수 없던 버그 수정
  - tag를 지정하지 않은 public lotus가 목록에 보이지 않는 버그 수정
- docker resource 최적화(job scheduling)

  - 기존 요청마다 컨테이너를 생성하고 삭제하는 방식에서 ⇒ 컨테이너를 만들어 놓고 작업들을 할당하는 방식으로 변경
    ⇒ 요청들을 redis-queue에 저장(병렬 처리)
    ⇒ 생성해 놓은 컨테이너에 파일을 삽입하여 실행하고, 반납(stop) 후에 응답하는 방식으로 구현
    <img width="878" alt="4-4" src="https://github.com/user-attachments/assets/c074d33b-0283-4aea-a0d4-49cc33528022">

    ❗기존보다 코드실행 속도가 느려져서 개선이 필요하다고 생각

  1. 현재 자원 반환 후에 응답을 하는 방식 ⇒ 처리가 끝나면 자원 반환은 비동기 처리
  2. 컨테이너의 start,stop을 제거하고 파일 삽입,삭제만 처리하는 방법
  3. 단일 컨테이너에 요청마다 디렉토리를 만들어서 처리하고 해당 디렉토리를 삭제하는 방법

- 로그인 관련 로직 수정하기

  - 초기 계획(클라이언트가 로그인하면 콜백으로 하려했으나, 깃허브의 cors이슈로 변경)
    ![4-5](https://github.com/user-attachments/assets/d39239fd-9f57-42bd-b656-2a9921878e95)

  - 인가코드를 공개하는 것이 보안적인 이슈가 있지않을까?라는 의견으로 redirect방식으로 결정
    ![4-6](https://github.com/user-attachments/assets/f00feb43-906b-4722-aa69-228b27cfec7b)

  - 멘토링 결과 리다이렉트해서 액세스 토큰이 url에 공개되는 것보다, 일회용 인가코드를 받아서 토큰을 요청하는 것이 좋다.
    ![4-7](https://github.com/user-attachments/assets/929e4ef6-9bdb-4eb7-9b88-33f16bd632d1)
  - 새로고침 시에 로그인 상태 유지 못하는 에러 수정
  - github 로그인 클라이언트에서 인가코드 받는 것으로 수정
