## 📌 FSD 아키텍처 도입 계기

### 역할별로 분류하는 보편적인 폴더 구조의 단점

---

이전에 제가 FE 프로젝트 폴더 구조로 사용하던 방식은 다음과 같았습니다.

```tsx
├── src
│   ├── assets
│   ├── components
│   ├── hooks
│   ├── pages
│   ├── styles
│   └── utils
```

역할별로 폴더를 분류하다보니 프로젝트의 규모가 커질수록 component 폴더에 너무 많은 컴포넌트들이 보관되었습니다. 원하는 컴포넌트를 찾아가려면 컴포넌트를 거치고 또 다른 컴포넌트를 거쳐서 찾아봐야했던 경험이 있습니다.

이처럼 파일들을 찾는 것이 어려워지고 유지보수하기 어려워지는 문제점들이 있었습니다.

이번 프로젝트에서는 FSD의 계층형 아키텍처를 도입해 이러한 문제를 해결하고자 했습니다.

### FSD(Feature-Slided Design)란?

---

> 기능을 중심으로 분류하고 각 기능을 계층별로 관리

![image](https://github.com/user-attachments/assets/589feb7b-880a-4db2-ba69-7cf087732ce4)

레이어 > 슬라이스 > 세그먼트로 폴더를 구분해나갈 수 있습니다.

1️⃣ **레이어**

> 최상위 디렉토리로 **책임**에 따라 분류되어 현재는 6가지(processes는 더 이상 사용되지 않음)로 분류됨

- `apps` : 애플리케이션의 초기화와 전역 설정을 담당
- `pages` : 애플리케이션의 각 페이지를 정의
- `widgets` : 페이지에 사용되는 독립적인 UI 컴포넌트
- `features` : 비즈니스 기능이나 사용자 시나리오를 처리
- `entities` : 애플리케이션에서 사용하는 비즈니스 엔티티를 정의
- `shared` : 비즈니스 로직에 종속되지 않고 여러 레이어에서 재사용 가능한 코드

<aside>
💡

레이어들은 각자 책임을 가지고 계층 구조로 분류됨

→ 계층이 높은 레이어만 낮은 레이어들을 활용할 수 있는 `선형적 흐름`을 가짐

| 레이어   | 사용할 수 있는 계층                        |
| -------- | ------------------------------------------ |
| app      | shared, entities, features, widgets, pages |
| pages    | shared, entities, features, widgets        |
| widgets  | shared, entities, features                 |
| features | shared, entities                           |
| entities | shared                                     |
| shared   | -                                          |

- 계층이 높은 레이어일수록 많은 비즈니스 로직이 포함됨
- 계층이 낮은 레이어일수록 추상화 수준이 높고 재사용성이 높아지게 됨
</aside>

2️⃣ **슬라이스**

> **도메인** 별로 분류, 레이어를 구성

3️⃣ **세그먼트**

> **기술적 관심사**에 따라 분류, 슬라이스를 구성

- 일반적으로 다음과 같이 분류될 수 있다고 합니다
  - `api` - 필요한 서버와 통신하는 로직
  - `ui` - 슬라이스의 UI 컴포넌트
  - `model` - 슬라이스의 비즈니스 로직, 즉 상태와의 상호 작용
  - `lib` - 슬라이스 내에서 사용되는 공통 유틸리티 함수
  - `config` - 슬라이스에서 필요한 특정한 설정값
  - `consts` - 슬라이스에서 사용할 상수값

**+) barrel 파일을 사용하자**

- 슬라이스 또는 세그먼트에서 필요한 기능만 외부로 export하는 **진입점 역할**을 할 수 있음
  → 외부에서 필요하지 않은 것은 격리시킬 수 있음
- Import문을 간소화할 수 있음
- 내부 구조 변경 시에 외부 코드의 import 경로를 일일이 변경할 필요가 없음

이렇듯 FSD를 통해 같은 기능끼리 모아두면서 기능 간의 결합은 느슨하게 응집력은 높게 만들 수 있습니다!

저희 프로젝트의 FE 폴더 구조를 다음처럼 계획하게 되었습니다.

```tsx
├── src
│   ├── app      // app을 구성하는 설정, Provider, style 계층
│   ├── page     // 라우팅을 구성하는 계층
│   ├── widget   // 페이지에서 사용되거나 feature를 조합하는 계층
│   ├── feature  // 비즈니스 로직 계층
│   └── shared   // 비즈니스에 소속되지 않는 공통 로직 계층
```

- 프로젝트의 규모가 작기 때문에 entity와 feature 계층을 병합해서 하나의 feature 계층으로 사용하고자 했습니다.

## 📌 Froxy의 FE 폴더 구조

계획한 대로 폴더 구조를 분류하고 개발하면서 계속 `“이 코드는 feature인가? widget인가?”` 라는 의문이 계속 들었습니다…

→ 특정 도메인이나 비즈니스 로직이 포함되어 있는 경우 feature 폴더에, 해당 feature들을 사용해서 화면을 구성하는 컴포넌트인 경우 widget 폴더 폴더에 배치했습니다.

슬라이스와 세그먼트의 경우 나누기 어려운 부분들은 일단 같은 폴더에 두다가 분리가 가능하면 새로운 폴더로 묶는 것으로!

→ shared 폴더 같은 경우에는 한 기능이 한 파일로만 관리되는 파일들을 common 폴더에 모아두었습니다

세그먼트의 경우는 다음처럼 분류했습니다

- api - 필요한 서버와 통신하는 로직
- query - tanstack query를 이용한 hook 정의
- component - 슬라이스의 UI 컴포넌트
- constant - 슬라이스에서 사용할 상수값
- hook - 슬라이스에서 사용할 훅
- model - 도메인 비즈니스 로직을 관리할 model class
- type - interface, type을 정의
- util - 공통 유틸리티 함수

이를 통해 최종적으로 결정된 폴더 구조는 다음과 같습니다.

- `app` 폴더 : 애플리케이션의 전반적인 설정 및 엔트리 포인트를 관리합니다.
- `page` 폴더 : 라우팅과 각 페이지별 뷰를 관리합니다.
  - tanstack router의 directory 기반 라우팅을 이용
- `widget` 폴더 : 독립적이고 재사용 가능한 UI 컴포넌트(위젯)를 관리합니다.
- `feature` 폴더 : 특정 기능(도메인)을 중심으로 비즈니스 로직이 포함된 컴포넌트 관리합니다.
- `shared` 폴더 : 전역적으로 공유되는 리소스와 유틸리티를 관리합니다.
  - 기능 단위로 슬라이스를 분리
  - common 폴더에는 한 기능이 한 파일로만 관리되는 경우들을 모아둠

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
│   │   ├── comment
│   │   ├── history
│   │   ├── lotus
│   │   │   ├── api.tsx
│   │   │   ├── component.tsx
│   │   │   ├── index.ts
│   │   │   ├── model.ts
│   │   │   ├── query.ts
│   │   │   ├── type.ts
│   │   │   └── util.ts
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

## 📌 결론

FSD 아키텍처의 개념이 익숙하지 않다보니 처음에 어려움을 많이 느꼈었습니다.

개발을 시작하기 전에 FSD 아키텍처를 참고해서 폴더 구조를 계획할 때 슬라이스와 세그먼트에 논의를 충분히 나누지 못했던 것 같습니다.

따라서 전체적인 폴더 구조를 함께 논의하며 저희 프로젝트의 각 레이어들의 역할을 정의하고 `레이어 > 슬라이스 > 세그먼트`를 어떻게 분리할 지에 대한 기준을 명확하게 세우는 시간을 가졌습니다.

엄격하게 분리하기 보다 작은 규모의 프로젝트에 맞게 저희만의 분리 기준을 정하려고 했습니다.

이를 통해 기능을 중심으로 폴더를 관리함으로써 특정 파일을 찾아가거나 디버깅하는 과정이 훨씬 수월해졌습니다.

만약 Lotus 목록 페이지에서 문제가 발생했을 때

- 페이지 자체에서 문제가 발생했다면 `page` 레이어로
- 컴포넌트에서 문제가 발생했다면 `widget` 레이어로
- API 호출과 관련된 문제라면 `feature` 레이어의 `api` 또는 `query`로
- 비즈니스 로직과 관련한 문제라면 `feature` 레이어의 `model`로

이동해서 문제의 위치를 빠르게 파악할 수 있었습니다.

또한 폴더 구조를 명확히 정한 후에는 이전의 느꼈던 헷갈림도 줄어들었고 프로젝트가 커지더라도 기존 구조를 확장하는 방식으로 쉽게 적용할 수 있을 것 같다고 느껴졌습니다.

## 📌 Reference

https://emewjin.github.io/feature-sliced-design/

https://velog.io/@teo/separation-of-concerns-of-frontend

https://feature-sliced.design/docs
