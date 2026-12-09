# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

처음 저장소를 받은 경우 아래 순서대로 따라 하면 개발 서버까지 띄울 수 있습니다.

### 1. 필요한 도구 설치

| 도구 | 버전 | 확인 명령 |
| --- | --- | --- |
| [Git](https://git-scm.com/downloads) | 아무 최신 버전 | `git --version` |
| [Bun](https://bun.sh) | 1.3.6 이상 | `bun --version` |

Bun이 없다면 운영체제에 맞는 명령으로 설치합니다. 설치 후에는 **터미널을 새로 열어야** `bun` 명령을 찾을 수 있습니다.

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash
```

```powershell
# Windows (PowerShell)
powershell -c "irm bun.sh/install.ps1 | iex"
```

> Node.js를 따로 설치하지 않아도 됩니다. 아래 명령은 모두 `bun`으로 실행합니다.

### 2. 저장소 받기

```bash
git clone https://github.com/senayoon213/todo-tutorial.git
cd todo-tutorial
```

### 3. 의존성 설치

```bash
bun install
```

`bun.lock`에 고정된 버전 그대로 `node_modules`에 설치됩니다. 환경 변수(`.env`) 설정은 필요 없습니다.

### 4. 개발 서버 실행

```bash
bun dev
```

터미널에 `Ready`가 보이면 브라우저에서 [http://localhost:3000](http://localhost:3000) 을 엽니다. "오늘의 할 일" 화면이 보이면 준비가 끝난 것입니다. 서버는 터미널에서 `Ctrl + C`로 끕니다.

> 3000번 포트를 이미 다른 프로그램이 쓰고 있으면 Next.js가 3001 같은 다른 포트로 띄웁니다. 터미널에 찍힌 `Local:` 주소를 확인하세요.

### 5. 잘 설치됐는지 확인 (선택)

```bash
bun run test       # 테스트 (Vitest)
bun run lint       # ESLint
bun run typecheck  # 타입 검사 (tsc --noEmit)
```

세 명령 모두 오류 없이 끝나면 정상입니다.

### 자주 쓰는 스크립트

```bash
bun dev             # 개발 서버 (http://localhost:3000)
bun run build       # 프로덕션 빌드
bun run start       # 빌드 결과 실행 (먼저 build 필요)
bun run test        # 테스트 한 번 실행
bun run test:watch  # 파일이 바뀔 때마다 테스트 다시 실행
bun run lint        # ESLint
bun run typecheck   # tsc --noEmit
bun run format      # Prettier 포맷팅
```

> `bun test`(run 없이)는 Bun 내장 테스트 러너가 실행되어 이 프로젝트의 Vitest 설정을 쓰지 않습니다. 반드시 `bun run test`로 실행하세요.

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git checkout lesson/claude-md
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
