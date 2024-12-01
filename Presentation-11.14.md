# 프로젝트 소개

<aside>
⭐

Froxy는 개구리를 뜻하는 ‘Frog’와 ‘Proxy’의 합성어로, 사용자가 직접 코드를 실행하지 않고도 결과를 빠르게 확인할 수 있는 서비스입니다. 🐸💻

</aside>

![nestgist](https://github.com/user-attachments/assets/f40ea6df-5135-4295-b502-0bdc5a1cb164)

## ❓왜 만드는지?

저희 몇달전만 해도 피곤해도 그룹원들을 위해 clone해서 실행하고~ 확인해보고~ 체크포인트하고~ 코드리뷰하고~ 너무 힘들었잖아요 그래서 체크포인트 빨리빨리할 수 있게! 서비스하려고합니다

## 동작 흐름

![동작흐름](https://github.com/user-attachments/assets/c50dd934-0bf2-469c-b74a-8bd67690bf5e)

## 프로젝트 아키텍처

![아키텍처](https://github.com/user-attachments/assets/40020e42-eb15-49fa-9e9c-1174273306f1)

<aside>
⚠️ 현재의 아키텍처는 상단의 이미지와 다를 수 있습니다.

</aside>

### **현재 아키텍처**

- git action을 통한 ci-cd 구축
- 하나의 인스턴스에 mysql을 도커로 세팅

### **미래 아키텍처**

- 서버 인스턴스 분리
- nginx로 https보호
- 무중단 배포

# 진행 상황

## 프론트엔드

![목록페이지](https://github.com/user-attachments/assets/c231e809-a258-4ec3-80d4-c3e0e8b3d161)

Lotus 목록 페이지

![디테일페이지](https://github.com/user-attachments/assets/40e42a56-2cbd-4ac8-8e81-2b74226e9d37)

Lotus 디테일 페이지

![사용자정보페이지](https://github.com/user-attachments/assets/db935dbb-f6c5-4b1a-b150-498de9b250ce)

사용자 정보 페이지

## 백엔드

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

다른 분들의 테스트케이스도 받아보려고 데모버전으로 하나 가져와봤습니다.

1. **api 요청 횟수**가 정해져있어서 마구마구 요청하면 오늘 개발하다가 막힐지도 모릅니다
2. 아직 ⭐데모버전이라 불안정할 수 있습니다. 그래도 나타난 오류는 공유 부탁드립니다
3. 입력값이 처음에 한번 더 나올 수 있는데 이는 정상입니다
4. 아래 처럼 배열로 넣으려면 `,`를 넣으시면 됩니다.
5. 없으면 `input=` 으로 해주세요 오류처리가 따로 안되어 있습니다.
6. **postMan**이 깔끔하게 return 될겁니다.

- 테스트 url
  제일 끝에있는 uuid가 `gist_id`에요
  [`http://211.188.48.24:3000/docker/test?`](http://localhost:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1)
  [`gist_id=](http://localhost:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1)gist_id&`
[`filename=FunctionDivide&`](http://localhost:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1)
[`input=1](http://localhost:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1) 1 1 1,2 2 2 2,3 3 3 3`
  [http://211.188.48.24:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1](http://localhost:3000/docker/test?gist_id=0fd9d1999eae1c272bd071dc95f96f99&filename=FunctionDivide&input=1) 1 1 1,2 2 2 2,3 3 3 3

### Docker Error

**의도한 결과**

<img width="391" alt="의도" src="https://github.com/user-attachments/assets/dc1e2e10-32b8-4512-9dbe-aa23451d28b1">

**코드로 실행된 결과**

![에러](https://github.com/user-attachments/assets/e0d4f7fb-ebf3-40d6-91b6-f00164b8403a)
