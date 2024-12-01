> https://typicode.github.io/husky/

## husky란?

Husky는 Git hooks를 쉽게 관리하고 자동화할 수 있도록 도와주는 도구입니다. Git hooks는 특정 Git 이벤트가 발생할 때 자동으로 실행되는 스크립트로, 예를 들어 커밋이나 푸시 같은 이벤트가 발생했을 때 특정 작업을 수행하도록 설정할 수 있습니다. Husky를 사용하면 이러한 Git hooks를 코드베이스에서 손쉽게 관리할 수 있습니다.

### 기능

- **작고 가벼움**: 의존성 없이 단 2 kB (📦 gzipped)
- **매우 빠름**: 실행 속도 약 1ms
- **Git의 새로운 기능 지원**: `core.hooksPath` 활용

### 지원 플랫폼

- macOS, Linux, Windows
- Git GUI, Node 버전 관리자, 사용자 정의 훅 디렉터리, 중첩 프로젝트, 모노레포

### 지원 Git 훅

- 모든 13개의 클라이언트 측 Git 훅

### 추가 기능

- 브랜치별 훅 지원
- POSIX 셸 사용으로 고급 스크립트 작성 가능
- Git의 네이티브 훅 구성에 따름
- `prepare` 스크립트를 사용하여 npm 모범 사례에 맞춤
- 선택적 사용 및 비활성화 가능
- 사용자 친화적인 에러 메시지 제공

### 주요기능 예시

- **코드 스타일 검사 및 린트 실행**
  pre-commit hook을 활용하여 린트 도구를 실행하고, 코드 스타일을 검사할 수 있습니다. 이를 통해 린트 에러가 있는 코드가 커밋되는 것을 방지할 수 있으며, eslint, prettier 등의 도구와 함께 사용할 수 있습니다.

예를 들어, lint-staged와 결합하여 커밋 전 특정 파일만 검사하고 자동으로 포맷하는 설정을 추가할 수 있습니다.

- **테스트 실행**
  pre-push hook을 사용해 푸시 전에 테스트를 실행할 수 있습니다. 이를 통해 모든 테스트가 통과된 경우에만 코드를 원격 저장소로 푸시할 수 있어, 코드의 품질을 일정하게 유지할 수 있습니다.

## 프로젝트에서 사용하는 설정

### commit-msg

```bash
#!/bin/sh

# 브랜치 이름과 커밋 메시지 파일 가져오기
BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD)
COMMIT_FILE=$1

# 브랜치 이름에서 이슈 번호 추출
if [[ $BRANCH_NAME =~ feature-#([0-9]+)-.* ]]; then
  COMMIT_NUMBER=${BASH_REMATCH[1]}

  # 기존 커밋 메시지 불러오기
  MESSAGE=$(cat "$COMMIT_FILE")

  # 커밋 메시지에서 타입과 나머지 내용 추출 (예: Chore: 환경설정)
  if [[ $MESSAGE =~ ^([A-Za-z]+):\s*(.*)$ ]]; then
    COMMIT_TYPE=${BASH_REMATCH[1]}
    COMMIT_CONTENT=${BASH_REMATCH[2]}

    # 커밋 번호가 메시지에 없는 경우 추가
    if [[ ! $COMMIT_CONTENT =~ \(#$COMMIT_NUMBER\) ]]; then
      echo "$COMMIT_TYPE(#$COMMIT_NUMBER): $COMMIT_CONTENT" > "$COMMIT_FILE"
    fi
  fi
fi

# 커밋 메시지 유효성 검사
npx --no-install commitlint --edit "$1"
```

- 브랜치 이름과 커밋 메시지를 가져옵니다.
- 브랜치 이름에서 이슈번호가 있는 경우 이슈번호를 추출합니다.
  - 기존 커밋 메시지에 이슈번호가 없는 경우 브랜치 이슈번호를 추가합니다.
- 커밋 메시지 유효성을 검사합니다.
