# 🤖 클로드 코드(Claude Code) 기본 가이드

**[Claude Code](https://claude.com "Claude Code 공식 문서")**는 Anthropic이 개발한 **에이전트형 AI 작업 도구**입니다. 웹 브라우저 채팅창과 달리 내 컴퓨터의 **특정 폴더 안으로 직접 들어와 논문 PDF, 데이터 파일, 코드를 읽고 수정하며 새 파일을 자동 생성**할 수 있습니다.

> ⚠️ **사전 안내:** Claude Code는 일반 무료(Free) 계정에서는 사용할 수 없습니다. 실행 전 **[Claude Pro](https://claude.ai "Claude 공식 홈페이지") 이상의 유료 구독 플랜** 또는 **[Claude Console](https://claude.com "Claude Console")의 API 크레딧**이 등록된 계정을 준비해 주세요.

---

## 1️⃣ Claude Code 설치하기 (운영체제별 1줄 설치)

복잡한 사전 프로그램(Node.js 등)을 따로 깔지 않아도 **터미널에 명령어 한 줄만 복사·붙여넣기** 하면 자동으로 설치됩니다.

### 🪟 Windows 사용자
1. 시작 메뉴에서 **`PowerShell`**을 검색해 실행합니다.
2. 아래 명령어를 복사해 붙여넣고 `Enter`를 누릅니다.
   ```powershell
   irm https://claude.ai | iex
   ```
3. 설치가 완료되면 **반드시 PowerShell 창을 닫았다가 새로 열어주세요.**

### 🍎 macOS / Linux 사용자
1. Spotlight(`Cmd + Space`)에서 **`터미널(Terminal)`**을 검색해 실행합니다.
2. 아래 명령어를 복사해 붙여넣고 `Enter`를 누릅니다.
   ```bash
   curl -fsSL https://claude.ai | bash
   ```
3. 설치가 완료되면 **반드시 터미널 창을 닫았다가 새로 열어주세요.**

### ✅ 설치 확인하기
새로 연 터미널 창에 아래 명령어를 입력했을 때 버전 번호가 출력되면 성공입니다.
```bash
claude --version
```

> 💡 **터미널 화면이 낯설다면?**
> * [Claude 데스크톱 앱](https://claude.ai "Claude 다운로드") 상단의 **`Code` 탭**이나, **VS Code** 확장 프로그램 마켓에서 **`Claude Code`**를 설치하면 클릭 위주의 화면(GUI)으로도 동일하게 사용할 수 있습니다.

---

## 2️⃣ 작업 폴더 이동 및 첫 실행 (로그인)

Claude Code는 **항상 내가 작업할 프로젝트 폴더 안으로 이동한 뒤 실행**하는 것이 기본입니다.

1. **작업 폴더로 이동하기**
   ```bash
   cd 바탕화면/my_workspace
   ```
   *(Tip: 탐색기에서 폴더를 마우스로 끌어다 터미널 창에 놓으면 경로가 자동으로 입력됩니다.)*

2. **Claude Code 시작하기**
   ```bash
   claude
   ```

3. **계정 인증 및 폴더 신뢰 승인**
   * 로그인 방식 선택 화면이 나오면 본인이 준비한 유료 방식(**`Claude account with subscription`** 또는 **`Claude Console`**)을 화살표 키로 고르고 `Enter`를 누릅니다.
   * 웹 브라우저가 자동으로 열리면 **`Authorize(승인)`** 버튼을 클릭합니다.
   * 터미널로 돌아와 폴더 접근 권한을 묻는 문구(*"Do you trust the files in this folder?"*)가 나오면 **`Yes, proceed`**를 선택합니다.

---

## 3️⃣ 핵심 활용법: `CLAUDE.md`와 필수 명령어

### 프로젝트 지침서 `CLAUDE.md`
* 작업 폴더 최상단에 **`CLAUDE.md`** 파일을 만들어 두면, Claude Code가 실행될 때 해당 파일의 규칙(역할, 폴더 구조, 출력 양식 등)을 **자동으로 읽고 따릅니다.**
* 폴더마다 각기 다른 `CLAUDE.md`를 넣어두면 프로젝트별로 독립된 규칙을 적용할 수 있습니다.

### 알아두면 편리한 슬래시(`/`) 명령어

| 명령어 | 기능 설명 |
| :--- | :--- |
| **`/memory`** | 현재 폴더의 `CLAUDE.md` 지침서가 제대로 불러와졌는지 확인 |
| **`/status`** | 현재 로그인된 계정 정보 및 사용량 상태 확인 |
| **`/login`** | 로그인 계정 변경 (Pro 구독 ↔ Console API 전환) |
| **`/clear`** | 이전 대화 맥락을 비우고 새로운 작업 시작 (토큰 절약) |
| **`/help`** | 전체 단축키 및 명령어 도움말 확인 |
| **`/exit`** | Claude Code 종료하기 *(또는 `Ctrl + C` 두 번 입력)* |

---

## ✅ 기본 가이드 실습 체크리스트
* [ ] 유료 계정(Claude Pro 구독 또는 Console 크레딧)이 준비되었다.
* [ ] 터미널에서 `claude --version` 입력 시 정상적으로 버전이 표시된다.
* [ ] 작업 폴더 안에서 `claude`를 실행해 브라우저 인증과 폴더 신뢰 승인을 완료했다.
