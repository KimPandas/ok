# ⚙️ Git(깃) 설치 및 초기 설정 가이드

**[Git](https://git-scm.com "Git 공식 홈페이지")**은 내 컴퓨터(로컬)에서 코드와 분석 문서의 **수정 이력(버전)을 기록·관리하고, [GitHub](https://github.com "GitHub 공식 홈페이지")와 연결해 주는 필수 도구**입니다. 
[Claude Code](https://claude.com "Claude Code 공식 문서")에게 Git 버전 관리와 업로드를 지시하려면 내 PC에 Git이 먼저 설치되어 있어야 합니다.

---

## 1️⃣ 내 PC에 Git이 이미 설치되어 있는지 확인하기

터미널(Windows는 `PowerShell` 또는 `명령 프롬프트`, macOS는 `터미널`)을 열고 아래 명령어를 입력해 보세요.

```bash
git --version
```

* **`git version 2.xx.x` 형태로 버전 번호가 출력된다면:** 이미 설치되어 있으므로 **2단계를 건너뛰고 바로 [3단계(초기 설정)](#3️⃣-설치-후-최초-1회-필수-초기-설정-이름이메일-등록)**으로 이동하세요!
* **오류 메시지(`인식할 수 없습니다` 또는 `command not found`)가 뜬다면:** 아래 운영체제별 안내에 따라 설치를 진행합니다.

---

## 2️⃣ 운영체제별 Git 설치하기

### 🪟 Windows 사용자
1. **[Git for Windows 공식 다운로드 페이지](https://git-scm.com "Git for Windows 다운로드")**에 접속합니다.
2. 화면 상단의 **`Click here to download`**(또는 `64-bit Git for Windows Setup`)를 클릭해 설치 파일을 내려받습니다.
3. 다운로드한 `.exe` 파일을 실행합니다.
4. 설치 과정 중 수많은 옵션 창이 나타나지만, **별도로 건드리지 않고 모두 `Next` → `Install` → `Finish`**를 눌러 기본값 그대로 설치를 마칩니다.
   * *(※ 설치 완료 후 기존에 열려 있던 PowerShell/터미널 창은 반드시 닫았다가 새로 열어주세요.)*

### 🍎 macOS 사용자
1. Spotlight(`Cmd + Space`)에서 **`터미널(Terminal)`**을 검색해 실행합니다.
2. 터미널 창에 아래 명령어를 입력하고 `Enter`를 누릅니다.
   ```bash
   git --version
   ```
3. Git이 설치되어 있지 않다면 자동으로 **"명령어 라인 개발자 도구(Command Line Developer Tools)를 설치하겠습니까?"**라는 팝업창이 뜹니다.
4. **`설치(Install)`** 버튼을 누르고 약관에 동의하면 별도 다운로드 없이 자동으로 Git 설치가 완료됩니다.
   * *(※ Homebrew가 설치되어 있다면 `brew install git` 명령어로도 설치할 수 있습니다.)*

---

## 3️⃣ 설치 후 최초 1회 필수 초기 설정 (이름·이메일 등록)

Git을 설치한 직후에는 **"누가 이 버전을 기록했는지"** 남기기 위해 본인의 이름과 이메일을 컴퓨터에 한 번 등록해 주어야 합니다. 이 설정이 빠지면 `commit`(버전 기록) 단계에서 오류가 발생합니다.

1. 터미널(PowerShell 또는 Terminal)을 열고 아래 두 줄의 명령어를 차례대로 입력합니다.
   * *(※ 이메일은 반드시 **GitHub 가입 시 사용한 이메일**과 동일하게 입력하세요! 그래야 GitHub 잔디(기여 기록)가 정상적으로 연동됩니다.)*

```bash
git config --global user.name "본인 영문 이름 또는 GitHub 아이디"
git config --global user.email "GitHub가입이메일@example.com"
```

**입력 예시:**
```bash
git config --global user.name "KimPanda"
git config --global user.email "kimpanda@cau.ac.kr"
```

2. **(권장) 기본 브랜치 이름을 `main`으로 통일하기**
   GitHub의 기본 브랜치 이름(`main`)과 맞추기 위해 아래 명령어도 함께 실행해 둡니다.
   ```bash
   git config --global init.defaultBranch main
   ```

3. **설정이 잘 되었는지 확인하기**
   ```bash
   git config --list
   ```
   출력된 목록 맨 아래에 방금 입력한 `user.name`과 `user.email`이 보이면 모든 준비가 끝났습니다!

---

## 💡 (선택) GitHub CLI(`gh`) 함께 설치하기

Claude Code가 터미널에서 **GitHub 원격 저장소 생성부터 업로드(Push)까지 한 번에 자동화**하게 하려면 [GitHub CLI](https://github.com "GitHub CLI 공식 홈페이지")를 추가로 설치해 두면 매우 편리합니다.

* **Windows (PowerShell):** `winget install --id GitHub.cli`
* **macOS (Terminal):** `brew install gh`
* **설치 후 로그인 인증:** 터미널에 `gh auth login` 입력 → `GitHub.com` → `HTTPS` → `Login with a web browser` 선택 후 브라우저에서 코드 인증

---

## ✅ Git 설치 완료 체크리스트
* [ ] 새 터미널 창에서 `git --version` 입력 시 버전 번호가 정상 출력된다.
* [ ] `git config --global user.name`과 `user.email`에 내 정보와 GitHub 이메일을 등록했다.
* [ ] `git config --list` 명령어로 설정값이 올바르게 저장된 것을 확인했다.
