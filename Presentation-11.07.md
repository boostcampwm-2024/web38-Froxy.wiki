## 백엔드

### Docker Code 실행 환경

- 서비스의 핵심 기능은 gist에서 코드를 clone해서 도커 인스턴스를 만들어 실행하는 것
  - linux / node 환경
  - gist 주소를 통해 가져와서
  - 실행한 결과(로그)
  - 서버에 전달
- 프로토타입 테스트
  - gist 파일 코드를 clone
  - 실행 결과를 서버에 전달

### Octokit API

![octokit](https://github.com/user-attachments/assets/368b6ab4-c28e-4ff0-abad-1df24e18bd0f)

- https://github.com/octokit/octokit.js
- Github API를 타입과 함께 쉽게 사용하는 SDK

> 조건부 내보내기를 사용하므로 `tsconfig.json`을 조정해야 합니다: `"moduleResolution" : "node16", "module": "node16"`으로 설정합니다.

- nest.js는 `"module": "commonjs"` 설정을 사용

  - 호환성 이슈 발생

- nestjs-octokit
- https://github.com/overnested/nestjs-octokit
- 가장 최신 릴리즈 v0.2.0 , 2022년
- star 12개
- 관리되지 않는 라이브러리

- RESTAPI를 직접 사용하기로 결정

- https://toss.tech/article/commonjs-esm-exports-field

## 프론트엔드

### 폴더구조

```bash

├── api              # 백엔드와의 통신을 담당하는 코드
├── assets           # 사용되는 에셋 파일
├── components       # 공통으로 쓰이는 컴포넌트
├── config           # 애플리케이션의 설정 파일들
├── contents         # 문서나 파일
├── model            # 데이터 구조를 정의하는 인터페이스나 타입
├── hooks            # 컴포넌트에서 사용되는 hook 파일들
├── i18n             # 다국어 지원을 위한 번역 파일들
├── layout           # 전체 애플리케이션의 구조를 정의하는 컴포넌트들
├── libs             # 공통으로 사용되는 라이브러리
├── store            # 상태 관리 로직과 관련 파일들
├── service          # 비즈니스 로직을 처리하는 서비스 레이어
├── utils            # 공통으로 사용되는 유틸리티 함수들
├── pages            # 실제 라우팅되는 페이지 컴포넌트들을 포함
├── routes           # 라우팅 설정과 관련된 코드
├── server           # 서버관련 파일들
├── styles           # 전역 스타일이나 스타일 관련 설정
└── types            # 전역으로 사용되는 타입 정의
```

![계층](https://github.com/user-attachments/assets/5a430423-aa56-44b2-a47e-4eb29fa81170)

![aop](https://github.com/user-attachments/assets/88f5aa1e-2341-43a0-9f9a-900bde5bc255)

> **역할별로만 폴더를 나누다 보면 기능을 관리하기 어려워지기 때문에, 규모가 커지게 되면 기능 단위로 묶어 관리하는 것이 더 효율적이라는 인식이 확산된 것이죠.**

```bash
├── src
│   ├── app      // app을 구성하는 설정, Provider, style 계층
│   ├── page     // 라우팅을 구성하는 계층
│   ├── widget   // page에서 사용되거나 feature를 조합하는 계층
│   ├── feature  // 비즈니스 로직 계층
│   └── shared   // 비즈니스에 소속되지 않는 공통 로직 계층
```

- https://emewjin.github.io/feature-sliced-design/
- https://velog.io/@teo/separation-of-concerns-of-frontend
- https://medium.com/daangn/%EB%8B%B9%EA%B7%BC%ED%8E%98%EC%9D%B4-fe-4%EA%B0%9C%EC%9D%98-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EB%A5%BC-%ED%95%98%EB%82%98%EB%A1%9C-%ED%95%A9%EC%B9%98%EB%A9%B0-%EB%82%98%EB%88%88-%EB%8C%80%ED%99%94%EB%93%A4-b96f837230da

- https://feature-sliced.design/kr/
- https://github.com/feature-sliced/eslint-config

### 라이브러리

- **React + Vite**
  - Next.js : 별도의 서버를 구성해야한다.
  - Remix : 커뮤니티가 작다.
- **tailwindcss** + **shadcn/ui**
  - UI에 통일감이 필요하고 디자인의 영역이 서비스에서 크게 중요하지 않다고 생각.
  - 인터랙티브 UI가 매우 적을 것으로 생각.
- **TanStack Query**
  - 서버 상태관리를 위해 사용
  - key를 기반으로 cache관리
  - https://swr.vercel.app/ko
    - 기능이 많지 않고 endpoint 기반으로 cache관리
- **TanStack Router**
  - 클라이언트 라우팅 라이브러리
  - A fully type-safe 경로 관리
    - `DX를 손상시키지 않고 100% 유형 안전하도록 처음부터 다시 설계되었습니다.`
  - **TanStack Query**와 호환성이 좋음
    - `캐싱을 통한 내장 데이터 가져오기 탄스택 라우터의 로더 API로 데이터 가져오기 속도를 높이고 워터폴을 방지하고 내장 캐싱 및 자동 사전 로딩으로 즉시 탐색할 수 있습니다.`
  - Search Param 관리
    - `스키마, 유효성 검사, 완전한 유형 안전 및 사전/사후 조작을 통해 왜 모든 것을 URL에 상태 저장`
  - 폴더 라우팅 방식으로 코드 자동 생성
- **Vitest** + **React Testing Library**
  - https://vitest.dev/
  - Vite를 도구로 선택했기 때문에 Vitest 사용

<img width="734" alt="page" src="https://github.com/user-attachments/assets/98503103-0eb3-426b-b3ca-ab64f43db382">

리액트 환경에서 해볼 수 있는 다양한 경험을 해볼 예정

- Errorboundary, Suspense를 통한 선언적인 UI관리
  - react-error-boundary 라이브러리
- Compound Component Pattern을 사용한 컴포넌트 재사용
  - https://medium.com/@vitorbritto/react-design-patterns-compound-component-pattern-ec247f491294
- 단위테스트, e2e테스트, UI테스트
- 다양한 utils 커스텀 훅
- …. 커밍 쑨
