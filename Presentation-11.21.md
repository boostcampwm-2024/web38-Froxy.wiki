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

### Mocking을 통한 페이지 개발

- **LotusList**

![list](https://private-user-images.githubusercontent.com/125727432/386925321-01fa0ad7-f556-485f-b442-2b9a51161f0d.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTM5MjAsIm5iZiI6MTczMzA1MzYyMCwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg2OTI1MzIxLTAxZmEwYWQ3LWY1NTYtNDg1Zi1iNDQyLTJiOWE1MTE2MWYwZC5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ3MDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kZDkzMzNkMTA5MDM0ODQ1ZGM2NDEyOTZiYzgxYzEwNzE4MjQ1NDRlYjA4MGZjNzgzYjg3NTI2MjhiMTYyMzlmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.VxDHRXXSX1cVb_986bHKY-vpZFbKEfiJSIlWDsaErYk)

- **LotusDetail**

![detail](https://private-user-images.githubusercontent.com/125727432/386932777-46934276-3ad5-46dd-9a02-388830b2f0af.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTM5NTEsIm5iZiI6MTczMzA1MzY1MSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg2OTMyNzc3LTQ2OTM0Mjc2LTNhZDUtNDZkZC05YTAyLTM4ODgzMGIyZjBhZi5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ3MzFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00NGNiYTM0MWFhMmY0MTQxZDIyMjg0MGY3Njk1N2U3M2UzOTMzMWRkOGRiNzdlMmY1ZTg4ZmM1ZDk3ZjRkOTYwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.tsmYYsPVFB67yCXgoUCu_ems4ONC4qvbUcCxXLoRzn0)

- **UpdateDetail**

![update](https://private-user-images.githubusercontent.com/125727432/387268970-0c98c457-c168-4946-a7c6-ea2db60466dd.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTM5NjgsIm5iZiI6MTczMzA1MzY2OCwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3MjY4OTcwLTBjOThjNDU3LWMxNjgtNDk0Ni1hN2M2LWVhMmRiNjA0NjZkZC5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00OWRhYmFjYTBjZTA5M2M2NzU1MjQ5NTAwYjA3MzlkNTU4YTJmMzdlZWMzMjYwZjlkZDRkMmY0NzVlZDViY2FkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.MxfRh6YwyaTPYMGLV8sqLWc8m9XV89KCmCzmaa0h8z4)

- **RemoveDetail**

![remove](https://private-user-images.githubusercontent.com/125727432/387269012-20802a2e-0ad0-40c0-87bf-4adf8332b32e.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTM5NjgsIm5iZiI6MTczMzA1MzY2OCwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3MjY5MDEyLTIwODAyYTJlLTBhZDAtNDBjMC04N2JmLTRhZGY4MzMyYjMyZS5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMDVhYjk2NDk2YWE2NGNkMzVhMDljYWFkNWIzZDVlOTMyMjkwOTU0MWEyNzAzZDJjMzIxOWVhNThhMDQxNTI3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.syypuKG2Hg0lX3RU56i-lF6-Lq1lTg_Fc11hTc6ZHow)

- **CodeRun**

![coderun](https://private-user-images.githubusercontent.com/125727432/387269045-9042113b-8271-4393-9b90-191912254134.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTM5NjgsIm5iZiI6MTczMzA1MzY2OCwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3MjY5MDQ1LTkwNDIxMTNiLTgyNzEtNDM5My05YjkwLTE5MTkxMjI1NDEzNC5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNzM5ZjA0MDUwYjNjYjdiNjY2YWJhOGFmZWY4N2E4NDkzNjg1ODUyODQ4NjFiMzcyY2NmODFlODEzNjQ0YTI0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.fI2xxYQdR4EDLWiAAn0uKaIF3DgssDZFMN1ikVI5hJA)

### **애니메이션을 위한 useOverlay, useToast 훅**

- **`useOverlay`** : 프론트엔드 오버레이 (modal, toast, dropdown)을 관리하기 위한 훅

  ```tsx
  const Component = () => {
    const { open, close } = useOverlay();

    const handleClick = () => {
      open(<Modal />);
    };

    return <MainComponent />;
  };
  ```

- **`useToast`** : useOverlay 훅을 사용해 toast를 관리하는 훅

  ```tsx
  const Component = () => {
    const { toast, close } = useToast();

    const handleClick = () => {
      toast({
        title: "제목",
        description: "내용",
        variant: "success",
        action: <Button onClick={close}>닫기</Button>,
        duration: 3000,
      });
    };

    return <MainComponent />;
  };
  ```

- **Toast**

![기본](https://private-user-images.githubusercontent.com/125727432/387740825-059ccc0c-4263-4347-b06d-1fc9fb3b69ab.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQwMTUsIm5iZiI6MTczMzA1MzcxNSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3NzQwODI1LTA1OWNjYzBjLTQyNjMtNDM0Ny1iMDZkLTFmYzlmYjNiNjlhYi5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ4MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03MGYzOTVhNWE5OTQzODAwNWI2N2QzMDNiMGYyMGQ0NmU2NDI5Yzk1NDhhYTJkYTU5YTIzZjRkNjhhN2E1NGE5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.ULE8esna8FXvVdbIDQmtAZNqXiNUaTrs4b2p3jG4F58)
![성공](https://private-user-images.githubusercontent.com/125727432/387740883-666e5b5e-557e-45b0-a8b2-f19b7498d1b3.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQwMTUsIm5iZiI6MTczMzA1MzcxNSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3NzQwODgzLTY2NmU1YjVlLTU1N2UtNDViMC1hOGIyLWYxOWI3NDk4ZDFiMy5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ4MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kODQwOWJlMGFkNjQyZDQ0MjIxNDVkN2M2Mzk4NGE3M2Q2MGNmNmNjMDY4ZmJjMzIwOGJjYjllZGMxZmY5NzJkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.I32xAA3Z8hznp1xHZe17ZNriUThw0RxDgoWXzh9LkGQ)
![실패](https://private-user-images.githubusercontent.com/125727432/387740955-aebf7fb4-1ee1-4794-9950-b55bfcb611bb.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQwMTUsIm5iZiI6MTczMzA1MzcxNSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3NzQwOTU1LWFlYmY3ZmI0LTFlZTEtNDc5NC05OTUwLWI1NWJmY2I2MTFiYi5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ4MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05OTMwZTllODljN2VjMDk3YTVhNDEyMWJkOGZiMzkzOTdhM2EwMjFjNmJhMzlhYTg2MWM3NzAxZGJlMTI2ZWNmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.2q7tjOivBRNd4E6TMeCiFSgO1SlNq78FHzPzFccTaPI)
![타이머](https://private-user-images.githubusercontent.com/125727432/387740992-d64ca61f-6509-42c6-9321-9356aa6cd15f.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMwNTQwMTUsIm5iZiI6MTczMzA1MzcxNSwicGF0aCI6Ii8xMjU3Mjc0MzIvMzg3NzQwOTkyLWQ2NGNhNjFmLTY1MDktNDJjNi05MzIxLTkzNTZhYTZjZDE1Zi5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwMVQxMTQ4MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xMDIyMmJlZmZlMTQwZGVlZDVmYTE1YTE5YWVkNDZmOGUyZDIyNjg1NDZhOTNiZWNlYTNhZjQ2MzljNzdhNDJkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.jzPe8-NFZ-w_AKQtmRuLIga3rJ5qTvLgCQdyqiukubM)

### 프론트 폴더 구조 리팩토링

- FSD 아키텍쳐를 참고해서 리팩토링 진행
  - `app` 폴더 : 애플리케이션의 전반적인 설정 및 엔트리 포인트를 관리합니다.
  - `page` 폴더 : 라우팅과 각 페이지별 뷰를 관리합니다.
  - `widget` 폴더 : 독립적이고 재사용 가능한 UI 컴포넌트(위젯)를 관리합니다.
  - `feature` 폴더 : 특정 기능(도메인)을 중심으로 모듈화된 코드를 관리합니다.
  - `shared` 폴더 : 전역적으로 공유되는 리소스와 유틸리티를 관리합니다.
  ```
  ├── src
  │   ├── **app**
  │   │   ├── main.tsx
  │   │   ├── mock
  │   │   ├── query
  │   │   ├── router
  │   │   ├── style
  │   │   ├── test
  │   │   └── vite-env.d.ts
  │   ├── **feature**
  │   │   ├── codeView
  │   │   │   ├── api.ts
  │   │   │   ├── component.tsx
  │   │   │   ├── constant.ts
  │   │   │   ├── index.ts
  │   │   │   ├── query.ts
  │   │   │   └── type.ts
  │   │   ├── comment
  │   │   ├── history
  │   │   ├── lotus
  │   │   └── user
  │   ├── **page**
  │   │   ├── (main)
  │   │   ├── __root.tsx
  │   │   ├── index.lazy.tsx
  │   │   └── login
  │   ├── **shared**
  │   │   ├── boundary
  │   │   ├── common
  │   │   ├── index.ts
  │   │   ├── overlay
  │   │   ├── pagination
  │   │   └── toast
  │   └── **widget**
  │       ├── Header.tsx
  │       ├── history
  │       ├── lotusCodeRun
  │       ├── lotusCreate
  │       ├── lotusDelete
  │       ├── lotusDetail
  │       ├── lotusList
  │       ├── lotusUpdate
  │       ├── navigation
  │       └── user
  ```

### 백엔드와 api 연결 진행 중

- Suspense와 Error boundary를 이용한 skeleton 적용 (…ing)

  ```tsx
  <AsyncBoundary pending={<SuspenseLotusDetail.Skeleton />} rejected={() => <SuspenseLotusDetail.Error />}>
    <SuspenseLotusDetail id={id} />
  </AsyncBoundary>

  <AsyncBoundary pending={<SuspenseLotusFiles.Skeleton />} rejected={() => <SuspenseLotusFiles.Error />}>
    <SuspenseLotusFiles id={id} />
  </AsyncBoundary>

  <CodeRunButton lotusId={id} />

  <AsyncBoundary
    pending={<SuspenseLotusHistoryList.Skeleton />}
    rejected={() => <SuspenseLotusHistoryList.Error />}
  >
    <SuspenseLotusHistoryList id={id} />
  </AsyncBoundary>
  ```

![스켈레톤](https://github.com/user-attachments/assets/d701be93-783c-46fb-90a8-0f8b83d7d0cc)

---

## 💻 백엔드

### Gist Module

gist api를 위한 module 구현

- 전체조회
- 상세조회
- 파일조회
- 커밋조회

### Docker Manager

JS파일을 실행 및 확인

- JS파일을 node환경 Container에 "추가”
- Conatiner 실행 (node ./index.js)
- JS 실행이 끝나면 값을 출력하고 컨테이너 삭제

### 기능 module(우리 서버 api)

- user
  - /user : 사용자 정보 가져오기
  - /user : 사용자 정보 수정하기
  - /user/login : 로그인
  - /user/gist : 사용자의 gist 목록 가져오기
  - /user/lotus : 사용자의 lotus 목록 가져오기
    등등
    \*\* lotus? 게시글 단위. lotus 생성 시 사용자의 gist 목록을 가져와 선택하여 만들게 되는데, 그 시점의 gist를 기준으로 file 이미지들을 가져옵니다. public lotus는 타인도 쉽게 실행해볼 수 있습니다.
- lotus
  - /lotus : public lotus 목록 가져오기
  - /lotus : lotus 생성
  - /lotus/:lotusId : lotus 수정/삭제/조회
    등등
- history
  - 코드 실행
  - 코드 실행 history 조회

### swagger 추가

![스웨거](https://github.com/user-attachments/assets/56642d99-266a-4999-aef4-01079dcd6e54)
