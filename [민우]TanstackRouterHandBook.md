<aside>

</aside>

> [!NOTE]
> Tanstack-Router가 나에게 매력적인 이유
>
> - full type-safe
> - 상태로 관리하는 searchParams
> - 코드기반, 파일기반, 폴더기반 다중 라우팅 형식 지원

## Tanstack-Router

TanStack 라우터는 React 애플리케이션을 구축하기 위한 라우터입니다.

- 100% 추론된 타입스크립트 지원
- 타입세이프 탐색
- 중첩 라우팅 및 레이아웃 라우팅
- SWR 캐싱이 포함된 내장 라우터 로더
- 클라이언트 측 데이터 캐시(TanStack Query, SWR 등)용으로 설계
- 자동 경로 프리페칭
- 비동기 경로 요소 및 오류 경계 (Suspnese, ErrorBoundary)
- 파일 기반 경로 생성
- 타입세이프 JSON 우선 검색 매개변수 상태 관리 API
- 사용자 지정 검색 매개변수 파서/직렬화기 지원
- 검색 파라미터 미들웨어
- 경로 매칭/로딩 미들웨어

## [**Why TanStack Router?**](https://tanstack.com/router/latest/docs/framework/react/overview#why-tanstack-router)

### [**100% Inferred TypeScript Support**](https://tanstack.com/router/latest/docs/framework/react/overview#100-inferred-typescript-support)

TanStack 라우터는 코드의 특정 지점에서 모든 경로와 그 구성을 완전히 인식합니다. 궁극적으로 앱의 모든 경로를 100% 유형 안전성과 링크 또는 내비게이션 호출이 성공할 것이라는 확신을 가지고 탐색할 수 있다는 의미입니다.

TanStack 라우터는 무손실 유형 추론을 제공합니다. 수많은 일반 유형 매개변수를 사용하여 사용자가 제공한 모든 유형 정보를 나머지 API와 궁극적으로 앱 전체에 적용하고 전파합니다.

이 정도 수준의 유형 안전성과 개발자의 신뢰를 제공하는 라우터는 **없습니다**.

### [**1st Class Search Parameters**](https://tanstack.com/router/latest/docs/framework/react/overview#1st-class-search-parameters)

가장 '최신'인 프레임워크와 라우터조차도 `Search parameters` 상태를 관리하는 방법을 사용자에게 맡기고 있습니다. 때로는 검색 문자열을 객체로 구문 분석해 주기도 하고, 때로는 `URLSearchParams`를 사용하여 사용자가 직접 처리해야 할 때도 있습니다.

한 걸음 물러나서 `Search parameters`는 **전체 애플리케이션에서 가장 강력한 상태 관리자라는 점을 기억해 봅시다.** 전역, 직렬화, 북마크, 공유가 가능하므로 페이지 새로 고침이나 소셜 공유 후에도 살아남아야 하는 모든 종류의 상태를 저장하기에 완벽한 장소입니다

이러한 책임에 부응하기 위해, 검색 매개변수는 TanStack Router에서 일류 시민입니다. 여전히 표준 `URLSearchParams`를 기반으로 하면서도 TanStack Router는 강력한 `parser/serializer`를 사용하여 검색 매개변수의 더 깊고 복잡한 데이터 구조를 관리하면서 동시에 유형 안전성과 작업 편의성을 유지합니다.

URL에 바로 `useState`가 있는 것과 같습니다!

- 자동으로 구문 분석되어 JSON으로 직렬화됨
- 유효성 검사 및 입력
- 상위 경로에서 상속된 경로
- 로더, 컴포넌트 및 후크에서 액세스 가능
- 사용검색 후크, 링크, 탐색, 라우터.탐색 API를 사용하여 쉽게 수정할 수 있습니다.
- 사용자 지정 검색 필터 및 미들웨어로 사용자 지정 가능
- 효율적인 리렌더링을 위해 세분화된 검색 매개변수 선택기를 통해 구독합니다.

### [**Built-In Caching and Friendly Data Loading**](https://tanstack.com/router/latest/docs/framework/react/overview#built-in-caching-and-friendly-data-loading)

TanStack 라우터는 캐싱과 데이터 로딩에 대한 두 가지 접근 방식으로 기존 API들의 문제를 해결합니다:

- **Build-in Cache** : TanStack 라우터는 라우터와 원활하게 작동하는 경량 빌트인 캐싱 레이어를 제공합니다. 탄스택 쿼리와 마찬가지로 단순하지만 강력한 기본값을 통해 데이터가 재사용을 위해 캐시되고, 필요 시 무효화되며, 사용하지 않을 때는 가비지 수집이 이루어지도록 보장합니다. 또한 필요할 때 캐시를 수동으로 무효화할 수 있는 간단한 API도 제공합니다.
- **Flexible & Powerful Data Lifecycle APIs** : 탄스택 라우터는 유연하고 강력한 데이터 로딩 API로 설계되어 타사 data-fetching API(TanStack Query, SWR, Apollo, Relay)와 쉽게 통합할 수 있습니다.

### [**Inherited Route Context**](https://tanstack.com/router/latest/docs/framework/react/overview#inherited-route-context)

TanStack 라우터의 라우터 및 경로 컨텍스트는 경로에 특정한 컨텍스트를 정의한 다음 모든 하위 경로에 상속할 수 있는 강력한 기능입니다. 라우터와 루트 경로 자체도 컨텍스트를 제공할 수 있습니다. 컨텍스트는 동기식 및 비동기식으로 구축할 수 있으며, 경로와 경로 구성 간에 데이터, 구성 또는 기능을 공유하는 데 사용할 수 있습니다. 이는 다음과 같은 시나리오에 특히 유용합니다:

- 인증 및 권한 부여
- 하이브리드 SSR/CSR 데이터 가져오기 및 사전 로드
- 테마
- 싱글톤 및 글로벌 유틸리티
- 프리로드, 로딩 및 렌더링 단계 전반에서 커리 또는 부분 적용

또한, 라우트 컨텍스트가 타입 안전하지 않다면 어떻게 될까요? 탄스택 라우터의 라우트 컨텍스트는 **완전히 `type-safe` 하며 비용 없이 추론할 수 있습니다**.

### [\*\*File-based and/or Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/overview#file-based-andor-code-based-routing)\*\*

TanStack 라우터는 파일 기반 라우팅과 코드 기반 라우팅을 동시에 지원합니다. 이러한 유연성 덕분에 프로젝트의 요구 사항에 가장 적합한 접근 방식을 선택할 수 있습니다.

TanStack 라우터의 파일 기반 라우팅 방식은 사용자 친화적입니다. 라우팅 구성은 Vite 플러그인 또는 TanStack 라우터 CLI를 통해 생성되며, 생성된 코드의 사용은 사용자에게 맡겨집니다! 즉, 파일 기반 라우팅을 사용하더라도 항상 경로와 라우터를 **완전히 제어**할 수 있습니다.

## [**File-Based Routing**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing)

대부분의 TanStack Router 문서는 파일 기반 라우팅을 위해 작성되었으며, 파일 기반 라우팅을 구성하는 방법과 작동 방식의 기술적 세부 사항을 보다 자세히 이해하는 데 도움을 주기 위해 작성되었습니다. 파일 기반 라우팅이 TanStack 라우터를 구성하는 기본적이고 권장되는 방법이지만 원하는 경우 코드 기반 라우팅을 사용할 수도 있습니다.

TanStack Router의 File-Based Routing은 [**Directory Routes**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#directory-routes)와 **[Flat Routes](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#flat-routes)**를 모두 지원합니다. 이를 통해 깊게 중첩된 몇 개의 경로에 대한 디렉터리를 만들지 않고 더 넓은 경로 계층 구조에 디렉터리를 계속 사용할 수 있습니다.

| Flat Routes          | Directory Routes | **Route Path**            | **Component Output** |
| -------------------- | ---------------- | ------------------------- | -------------------- |
| ʦ \_\_root.tsx       | ʦ \_\_root.tsx   |                           | <Root>               |
| ʦ index.tsx          | ʦ index.tsx      | / (exact)                 | <Root><RootIndex>    |
|                      | ʦ about.tsx      | /about                    | <Root><About>        |
| ʦ posts.tsx          | ʦ posts.tsx      | /posts                    | <Root><Posts>        |
| ʦ posts.index.tsx    | 📂 posts         |
| ┄ ʦ index.tsx        | /posts (exact)   | <Root><Posts><PostsIndex> |
| ts posts.$postId.tsx | 📂 posts         |
| ┄ ʦ $postId.tsx      | /posts/$postId   | <Root><Posts><Root>       |

물론 두 방식을 함께 사용할 수 있습니다.

### [**Dynamic Path Params**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#dynamic-path-params)

동적 경로 매개변수는 플랫 경로와 디렉터리 경로 모두에서 URL 경로의 동적 세그먼트와 일치할 수 있는 경로를 만드는 데 사용할 수 있습니다. 동적 경로 매개변수는 파일 이름에 $ 문자로 표시됩니다:

### [**Pathless Routes**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#pathless-routes)

경로가 없는 경로는 URL 경로 없이 로직이나 컴포넌트로 하위 경로를 래핑합니다. 경로가 없는 경로는 파일 이름에 \_ 문자로 표시됩니다:

### [**File Naming Conventions**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#file-naming-conventions)

파일 기반 라우팅을 사용하려면 경로가 올바르게 생성되도록 몇 가지 간단한 파일 명명 규칙을 따라야 합니다. 이러한 규칙이 지원하는 개념은 경로 트리 및 중첩 가이드에 자세히 설명되어 있습니다.

> 기억하세요: 프로젝트의 파일 이름 지정 규칙은 tsr.config.json에 구성된 옵션에 따라 영향을 받을 수 있습니다. 기본적으로 `routeFileIgnorePrefix` 옵션은 -로 설정되어 있으므로 -로 시작하는 파일 및 디렉터리는 라우팅에 고려되지 않습니다.

- **`__root.tsx` :** 루트 경로 파일의 이름은 `__root.tsx`여야 하며, 구성된 `routesDirectory`의 루트에 위치해야 합니다.
- **`.` Separator** : 문자를 사용하여 중첩된 경로를 나타낼 수 있습니다. 예를 들어 blog.post는 blog의 하위 항목으로 생성됩니다.
- **`$` Token :** 토큰이 있는 경로 세그먼트는 매개변수화되어 URL 경로명에서 값을 경로 매개변수로 추출합니다.
- **`_` Prefix :** 접두사가 `_`인 라우트 세그먼트는 레이아웃 라우트로 간주되며 하위 경로를 URL 경로 이름과 일치시킬 때 사용되지 않습니다.
- **`_`** **Suffix :** 접미사가 붙은 경로 세그먼트는 경로가 상위 경로 아래에 중첩되지 않도록 제외합니다.
- **`(folder)` folder name pattern** : 이 패턴과 일치하는 폴더는 경로 그룹으로 취급되어 이 폴더가 경로의 URL 경로에 포함되지 않도록 합니다.
- **`index` Token : `index`** 토큰으로 끝나는 경로 세그먼트(파일 유형 앞)는 URL 경로명이 상위 경로와 정확히 일치하는 경우 상위 경로와 일치하는 데 사용됩니다. 이는 `indexToken` 구성 옵션을 통해 구성할 수 있습니다(옵션 참조).
- **`.route.tsx` File Type :** 디렉터리를 사용하여 경로를 구성하는 경우 `route` 접미사를 사용하여 디렉터리 경로에 경로 파일을 만들 수 있습니다. 예를 들어 `/blog/post` 경로의 경로 파일에 `blog.post.route.tsx` 또는 `blog/post/route.tsx`를 사용할 수 있습니다. 이는 `routeToken` 구성 옵션을 통해 구성할 수 있습니다(옵션을 참조하세요).
- **`.lazy.tsx` File Type :** `lazy` 접미사는 경로의 컴포넌트를 코드 분할하는 데 사용할 수 있습니다. 예를 들어 `blog.post.lazy.tsx`는 `blog.post` 경로의 구성 요소로 사용됩니다.

옵션에 대한 설정은 [**Configuration**](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing#configuration)를 참고하세요.

## [\*\*The Outlet Component](https://tanstack.com/router/latest/docs/framework/react/guide/outlets#the-outlet-component)\*\*

`<Outlet />` 컴포넌트는 잠재적으로 일치하는 다음 하위 경로를 렌더링하는 데 사용됩니다. `<Outlet />`은 `props`를 사용하지 않으며 경로의 컴포넌트 트리 내 어디에서나 렌더링할 수 있습니다. 일치하는 하위 경로가 없는 경우 `<Outlet />`은 `null`로 렌더링됩니다.

> 경로의 `component`가 `undefined`면 `<Outlet />`이 자동으로 렌더링됩니다.

## [**Navigation**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#tooptions-interface)

믿기 어렵겠지만, 명시적인 상대 경로 구문(`../../somewhere`)을 사용하지 않더라도 앱 내의 모든 탐색은 상대 경로입니다. 링크를 클릭하거나 필수 탐색 호출을 할 때마다 항상 출발 경로와 목적지 경로가 있으므로 한 경로에서 다른 경로로 이동하고 있는 것입니다.

TanStack 라우터는 모든 탐색에 대해 상대 탐색이라는 지속적인 개념을 염두에 두고 있으므로 API에서 두 가지 속성을 지속적으로 볼 수 있습니다:

- `from` - 출발지 경로 ID
- `to` - 도착지 경로 ID

> `from` ID가 제공되지 않으면 라우터는 루트 `/` 경로에서 탐색하는 것으로 가정하고 절대 경로만 자동 완성합니다. 결국, 어디로 가는지 알기 위해서는 어디에서 왔는지 알아야 합니다.

### [**Absolute Links**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#absolute-links)

```tsx
import { Link } from "@tanstack/react-router";

const link = <Link to="/about">About</Link>;
```

### [**Dynamic Links**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#dynamic-links)

동적 링크는 동적 세그먼트가 포함된 링크입니다. 예를 들어 블로그 게시물에 대한 링크는 다음과 같이 표시될 수 있습니다:

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: "my-first-blog-post",
    }}
  >
    Blog Post
  </Link>
);
```

일반적으로 동적 세그먼트 매개변수는 `string` 값이지만, 경로 옵션에서 구문 분석하는 다른 유형일 수도 있다는 점에 유의하세요. 어느 쪽이든 컴파일 시 올바른 유형을 전달하고 있는지 확인하기 위해 유형을 확인합니다.

### [**Relative Links**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#relative-links)

기본적으로 모든 링크는 `from` 경로가 제공되지 않는 한 절대 링크입니다. 즉, 위 링크는 현재 경로에 관계없이 항상 `/about` 경로로 이동합니다.

현재 경로에 상대적인 링크를 만들려면 출발 경로 경로를 입력하면 됩니다:

```tsx
const postIdRoute = createRoute({
  path: "/blog/post/$postId",
});

const link = (
  <Link from={postIdRoute.fullPath} to="../categories">
    Categories
  </Link>
);
```

위에서 보았듯이 `route.fullPath`를 보낸 경로 경로로 제공하는 것이 일반적입니다. 이는 애플리케이션을 리팩터링하면 업데이트되는 참조가 `route.fullPath`이기 때문입니다. 그러나 경로를 직접 가져올 수 없는 경우가 있는데, 이 경우 경로 경로를 문자열로 직접 제공해도 괜찮습니다. 평소와 같이 형식 검사를 받습니다!

### [**Search Param Links**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#search-param-links)

검색 매개변수는 경로에 추가적인 컨텍스트를 제공할 수 있는 좋은 방법입니다. 예를 들어 검색 페이지에 검색 쿼리를 제공할 수 있습니다:

```tsx
const link = (
  <Link
    to="/search"
    search={{
      query: "tanstack",
    }}
  >
    Search
  </Link>
);
```

기존 경로에 대한 다른 정보를 제공하지 않고 단일 검색 매개변수만 업데이트하려는 경우도 흔합니다. 예를 들어 검색 결과의 페이지 번호를 업데이트하고 싶을 수 있습니다:

```tsx
const link = (
  <Link
    to="."
    search={(prev) => ({
      ...prev,
      page: prev.page + 1,
    })}
  >
    Next Page
  </Link>
);
```

검색 매개변수는 매우 동적인 상태 관리 메커니즘이므로 검색 매개변수에 올바른 유형을 전달하고 있는지 확인하는 것이 중요합니다. 검색 매개변수의 유효성을 검사하고 유형 안전성을 보장하는 방법과 다른 훌륭한 기능에 대해서는 뒷부분에서 자세히 살펴보겠습니다!

### [**Hash Links**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#hash-links)

해시 링크는 페이지의 특정 섹션으로 연결할 수 있는 좋은 방법입니다. 예를 들어 블로그 글의 특정 섹션으로 연결하고 싶을 수 있습니다:

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: "my-first-blog-post",
    }}
    hash="section-1"
  >
    Section 1
  </Link>
);
```

### [**Active & Inactive Props**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#active--inactive-props)

`Link` 컴포넌트는 활성 상태와 비활성 상태의 두 가지 추가 프로퍼티인 `activeProps`와 `inactiveProps`를 지원합니다. 이러한 프로퍼티는 링크의 `active` 및 `inactive` 상태에 대한 추가 프로퍼티를 반환하는 함수입니다. 여기에 전달된 스타일과 클래스 이외의 모든 `props`은 링크에 전달된 원래 `props`을 재정의합니다. 전달된 모든 스타일이나 클래스는 병합됩니다.

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: "my-first-blog-post",
    }}
    activeProps={{
      style: {
        fontWeight: "bold",
      },
    }}
  >
    Section 1
  </Link>
);
```

### [useNavigation](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#usenavigate)

> `Link` 컴포넌트에는 href, cmd/ctrl + 클릭 기능, 활성/비활성 기능에 대한 어포던스가 내장되어 있으므로 사용자가 상호 작용할 수 있는 모든 것(예: 링크, 버튼)에는 `useNavigate` 대신 `Link` 컴포넌트를 사용하는 것이 좋습니다. 그러나 부수적인 탐색(예: 성공적인 비동기 동작으로 인해 탐색이 발생하는 경우)을 처리하기 위해 `useNavigate`가 필요한 경우도 있습니다.

`useNavigate` 훅은 필수적으로 탐색하기 위해 호출할 수 있는 `navigate` 함수를 반환합니다. 이는 부작용(예: 성공적인 비동기 액션)에서 경로를 탐색하는 좋은 방법입니다. 다음은 예시입니다:

```tsx
function Component() {
  const navigate = useNavigate({ from: "/posts/$postId" });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    const response = await fetch("/posts", {
      method: "POST",
      body: JSON.stringify({ title: "My First Post" }),
    });

    const { id: postId } = await response.json();

    if (response.ok) {
      navigate({ to: "/posts/$postId", params: { postId } });
    }
  };
}
```

### [**Navigate Component**](https://tanstack.com/router/latest/docs/framework/react/guide/navigation#navigate-component)

가끔 컴포넌트가 마운트될 때 즉시 탐색해야 하는 경우가 있을 수 있습니다. 본능적으로 `useNavigate`와 즉각적인 사이드 이펙트(예: React.useEffect)를 사용하려고 할 수 있지만 그럴 필요는 없습니다. 대신 `Navigate` 컴포넌트를 렌더링하여 동일한 결과를 얻을 수 있습니다:

```tsx
function Component() {
  return <Navigate to="/posts/$postId" params={{ postId: "my-first-post" }} />;
}
```

## [Path Params](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#path-params-can-be-used-by-child-routes)

경로 매개변수는 단일 세그먼트(다음 /까지의 텍스트)를 일치시키고 그 값을 명명된 변수로 다시 제공하는 데 사용됩니다. 경로에 $ 문자 접두사를 사용하고 그 뒤에 경로를 할당할 키 변수를 사용하여 정의합니다. 다음은 유효한 경로 매개변수 경로입니다:

- `$postId`
- `$name`
- `$teamId`
- `about/$name`
- `team/$teamId`
- `blog/$postId`

### [**Path Params can be used by child routes**](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#path-params-can-be-used-by-child-routes)

경로 매개변수가 구문 분석되면 모든 하위 경로에서 사용할 수 있습니다. 즉, postRoute에 하위 경로를 정의하면 하위 경로의 경로에 있는 URL에서 postId 변수를 사용할 수 있습니다!

### [**Path Params in Loaders**](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#path-params-in-loaders)

경로 매개변수는 매개변수 객체로 로더에 전달됩니다. 이 객체의 키는 경로 매개변수의 이름이고 값은 실제 URL 경로에서 파싱된 값입니다. 예를 들어 `/blog/123` URL을 방문하는 경우 params 객체는 `{ postId: '123' }` 입니다:

```tsx
export const Route = createFileRoute("/posts/$postId")({
  loader: async ({ params }) => {
    return fetchPost(params.postId);
  },
});

export const Route = createFileRoute("/posts/$postId")({
  beforeLoad: async ({ params }) => {
    // do something with params.postId
  },
});
```

### [**Path Params in Components**](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#path-params-in-components)

`postRoute`에 컴포넌트를 추가하면 경로의 `useParams` 훅을 사용하여 URL에서 `postId` 변수에 액세스할 수 있습니다:

```tsx
export const Route = createFileRoute("/posts/$postId")({
  component: PostComponent,
});

function PostComponent() {
  const { postId } = Route.useParams();
  return <div>Post {postId}</div>;
}
```

### [**Path Params outside of Routes**](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#path-params-outside-of-routes)

전역 exported `useParams` 훅을 사용하여 앱의 모든 컴포넌트에서 파싱된 경로 매개변수에 액세스할 수도 있습니다. 모호한 위치에서 매개변수에 액세스하고 싶다는 것을 나타내는 `strict: false` 옵션을 `useParams`에 전달해야 합니다:

```tsx
function PostComponent() {
  const { postId } = useParams({ strict: false });
  return <div>Post {postId}</div>;
}
```

### [**Navigating with Path Params**](https://tanstack.com/router/latest/docs/framework/react/guide/path-params#navigating-with-path-params)

경로 매개변수가 있는 경로로 이동할 때 TypeScript는 매개변수를 객체로 전달하거나 매개변수 객체를 반환하는 함수로 전달해야 합니다.

```tsx
function Component() {
  return (
    <Link to="/blog/$postId" params={{ postId: "123" }}>
      Post 123
    </Link>
  );
}

// or function

function Component() {
  return (
    <Link to="/blog/$postId" params={(prev) => ({ ...prev, postId: "123" })}>
      Post 123
    </Link>
  );
}
```

## [Search Params](https://tanstack.com/router/latest/docs/framework/react/guide/search-params#why-not-just-use-urlsearchparams)

TanStack Query를 통해 React 애플리케이션에서 서버 상태를 손쉽게 처리할 수 있었던 것과 마찬가지로, TanStack Router는 애플리케이션에서 URL 검색 매개변수의 강력한 기능을 활용하는 것을 목표로 합니다.

### [**JSON-first Search Params**](https://tanstack.com/router/latest/docs/framework/react/guide/search-params#json-first-search-params)

이를 위해 TanStack 라우터에 내장된 첫 번째 단계는 URL의 검색 문자열을 구조화된 JSON으로 자동 변환하는 강력한 검색 매개변수 파서입니다. 즉, 검색 매개변수에 JSON 직렬화 가능한 데이터 구조를 저장하면 이를 파싱하여 JSON으로 직렬화할 수 있습니다. 이는 배열형 구조와 중첩된 데이터에 대한 지원이 제한적인 `URLSearchParams`에 비해 크게 개선된 기능입니다.

```tsx
const link = (
  <Link
    to="/shop"
    search={{
      pageIndex: 3,
      includeCategories: ["electronics", "gifts"],
      sortBy: "price",
      desc: true,
    }}
  />
);
```

다음 URL이 표시됩니다:

```tsx
/shop?pageIndex=3&includeCategories=%5B%22electronics%22%2C%22gifts%22%5D&sortBy=price&desc=true
```

이 URL이 구문 분석되면 검색 매개변수가 다음 JSON으로 정확하게 다시 변환됩니다:

```tsx
{
  "pageIndex": 3,
  "includeCategories": ["electronics", "gifts"],
  "sortBy": "price",
  "desc": true
}
```

- 검색 매개변수의 첫 번째 수준은 `URLSearchParams`와 마찬가지로 플랫 및 문자열 기반입니다.
- 문자열이 아닌 첫 번째 레벨 값은 실제 number와 boolean으로 정확하게 보존됩니다.
- 중첩된 데이터 구조는 URL 안전 JSON 문자열로 자동 변환됩니다.

> 🧠 다른 도구는 검색 매개변수가 항상 플랫하고 문자열 기반이라고 가정하는 것이 일반적이기 때문에, 저희는 첫 번째 수준에서 URLSearchParam을 준수하도록 선택했습니다. 이는 궁극적으로 TanStack 라우터가 중첩된 검색 매개변수를 JSON으로 관리하더라도 다른 도구는 여전히 URL에 쓰고 1단계 매개변수를 정상적으로 읽을 수 있다는 것을 의미합니다.

### [**Validating and Typing Search Params**](https://tanstack.com/router/latest/docs/framework/react/guide/search-params#validating-and-typing-search-params)

TanStack Router는 검색 매개변수를 신뢰할 수 있는 JSON으로 구문 분석할 수 있지만, 궁극적으로는 여전히 **사용자 대면 원시 텍스트** 입력에서 비롯됩니다. 다른 직렬화 경계와 마찬가지로, 이는 검색 매개변수를 사용하기 전에 애플리케이션이 신뢰할 수 있고 신뢰할 수 있는 형식으로 유효성을 검사해야 한다는 것을 의미합니다.

TanStack 라우터는 검색 매개변수의 유효성을 검사하고 입력할 수 있는 편리한 API를 제공합니다. 이 모든 것은 라우트의 `validateSearch` 옵션에서 시작됩니다:

```tsx
// /routes/shop.products.tsx

type ProductSearchSortOptions = "newest" | "oldest" | "price";

type ProductSearch = {
  page: number;
  filter: string;
  sort: ProductSearchSortOptions;
};

export const Route = createFileRoute("/shop/products")({
  validateSearch: (search: Record<string, unknown>): ProductSearch => {
    // validate and parse the search params into a typed state
    return {
      page: Number(search?.page ?? 1),
      filter: (search.filter as string) || "",
      sort: (search.sort as ProductSearchSortOptions) || "newest",
    };
  },
});
```

위의 예에서는 `allProductsRoute`의 검색 매개변수의 유효성을 검사하고 입력된 `ProductSearch` 객체를 반환하고 있습니다. 이렇게 입력된 객체는 **이 경로의 다른 옵션과 모든 하위 경로에서도** 사용할 수 있습니다!

다음은  [**Zod**](https://zod.dev/) 라이브러리(원하는 유효성 검사 라이브러리를 자유롭게 사용하세요)를 사용하여 검색 매개변수의 유효성을 검사하고 한 번에 입력하는 예제입니다:

```tsx
// /routes/shop.products.tsx

import { z } from "zod";

const productSearchSchema = z.object({
  page: z.number().catch(1),
  filter: z.string().catch(""),
  sort: z.enum(["newest", "oldest", "price"]).catch("newest"),
});

type ProductSearch = z.infer<typeof productSearchSchema>;

export const Route = createFileRoute("/shop/products")({
  validateSearch: (search) => productSearchSchema.parse(search),
});
```

`validateSearch`는 parse 속성이 있는 객체도 허용하므로 다음과 같이 단축할 수 있습니다:

```tsx
export const Route = createFileRoute("/shop/products")({
  validateSearch: productSearchSchema,
});
```

## [**Code Splitting**](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting#how-does-tanstack-router-split-code)

코드 분할 및 지연 로딩은 애플리케이션의 번들 크기와 로드 성능을 개선하는 강력한 기술입니다.

- 초기 페이지 로드 시 로드해야 하는 코드의 양을 줄입니다.
- 코드가 필요할 때 온디맨드 방식으로 로드됩니다.
- 브라우저에서 더 쉽게 캐시할 수 있는 더 작은 크기의 청크가 더 많이 생성됩니다.

> 🧠로더가 분할되지 않는 이유는 무엇인가요?

로더는 이미 비동기 경계이므로 청크를 가져오고 로더가 실행될 때까지 기다리는 데 두 번 비용을 지불해야 합니다. 로더는 컴포넌트보다 큰 번들 크기에 기여할 가능성이 적습니다.

> 로더는 경로에서 가장 중요한 프리로드 가능한 에셋 중 하나이며, 특히 링크 위로 마우스를 가져가는 것과 같은 기본 프리로드 인텐트를 사용하는 경우 추가적인 비동기 오버헤드 없이 로더를 사용할 수 있어야 합니다.
>
> 로더 분할의 단점을 알고 있지만 계속 진행하려는 경우  **_[Data Loader Splitting](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting/#data-loader-splitting)_** 섹션으로 이동하세요.

### [**Approaches to code splitting**](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting#approaches-to-code-splitting)

TanStack 라우터는 코드 분할에 대한 여러 접근 방식을 지원합니다. 코드 기반 라우팅을 사용하는 경우 [**Code-Based Splitting**](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting/#code-based-splitting) 섹션으로 건너뛰세요.

파일 기반 라우팅을 사용하는 경우 다음과 같은 코드 분할 방법을 사용할 수 있습니다:

- [`.lazy.tsx` 접미사 사용](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting/#using-the-lazytsx-suffix)
- [**Virtual Routes** 사용](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting/#using-virtual-routes)
- [자동 코드 분할 사용 ✨](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting/#using-automatic-code-splitting)

### [**Exceptions to the `.lazy.tsx` rule**](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting#exceptions-to-the-lazytsx-rule)

- `__root.tsx` 경로 파일은 현재 경로에 관계없이 항상 렌더링되므로 코드 분할을 지원하지 않습니다.

### [**Example code splitting with .lazy.tsx**](https://tanstack.com/router/latest/docs/framework/react/guide/code-splitting#example-code-splitting-with-lazytsx)

`.lazy.tsx`를 사용하는 경우 **경로를 두 개의 파일로 분할하여** 코드 분할을 활성화할 수 있습니다:

- **Before (Single File)**

  ```tsx
  // src/routes/posts.tsx
  import { createFileRoute } from "@tanstack/react-router";
  import { fetchPosts } from "./api";

  export const Route = createFileRoute("/posts")({
    loader: fetchPosts,
    component: Posts,
  });

  function Posts() {
    // ...
  }
  ```

- **After (Split into two files)**
  이 파일에는 중요한 경로 구성이 포함됩니다:

  ````tsx
  // src/routes/posts.tsx

      import { createFileRoute } from '@tanstack/react-router'
      import { fetchPosts } from './api'

      export const Route = createFileRoute('/posts')({
        loader: fetchPosts,
      })
      ```

      중요하지 않은 경로 구성은 .lazy.tsx 접미사가 붙은 파일로 이동합니다:

      ```tsx
      // src/routes/posts.lazy.tsx
      import { createLazyFileRoute } from '@tanstack/react-router'

      export const Route = createLazyFileRoute('/posts')({
        component: Posts,
      })

      function Posts() {
        // ...
      }
      ```
  ````

<aside>
<img src="notion://custom_emoji/c6b8be0c-eabe-40b8-8c40-28bad84ab668/12d9038c-6173-80d5-b1d0-007a80a2d047" alt="notion://custom_emoji/c6b8be0c-eabe-40b8-8c40-28bad84ab668/12d9038c-6173-80d5-b1d0-007a80a2d047" width="40px" />

주의!

> https://github.com/TanStack/router/issues/1209

`tanstack-router`의 `createLazyFileRoute` 는 code-split을 위한 경로 헬퍼입니다. `createLazyFileRoute`를 사용하면 코드 분할을 사용하여 런타임에 임포트되는 특정 경로의 `component`만 정의할 수 있습니다.

라우트 구성을 정의해야 하는 경우(예: `loader`, `beforeLoad`, `validateSearch` 등) 별도의 파일에서 수행합니다. 여기에서는 `createFileRoute` 헬퍼를 사용하여 Route 구성 자체를 정의합니다.

**TLDR;** 확장 가능한 경로 구성을 활용하면서 `about` 경로를 코드 분할하려면 `about.lazy.tsx`와 `about.tsx`가 모두 필요합니다.

**예시:**

```tsx
export const Route = createFileRoute("/")({
  validateSearch: (search) => {
    return { id: Number(search.id) || 0, page: Number(search.page) || 0 };
  },
});
```

```tsx
const { useSearch } = getRouteApi("/");

export const Route = createLazyFileRoute("/")({
  component: HomePage,
});

function HomePage() {
  const search = useSearch();

  return (
    <div>
      {search.id},{search.page}
    </div>
  );
}
```

</aside>
