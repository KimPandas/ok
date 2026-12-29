# 🚀 클로드 코드(Claude Code)와 Git · GitHub 버전 관리 및 배포 가이드

[Google Colab](https://google.com "Google Colab")에서 데이터 분석과 시각화를 마쳤더라도, 파일이 드라이브에만 머물러 있으면 **수정 이력(버전)을 추적하기 어렵고 타인이 내 연구 결과를 재현하기도 힘듭니다.**

이번 과정에서는 Colab의 분석 결과물(코드·그래프·요약 데이터)을 내 PC 폴더로 내려받은 뒤, **Claude Code를 파트너로 활용해 [Git](https://git-scm.com "Git 공식 홈페이지") 버전 관리, [GitHub](https://github.com/ "GitHub 공식 홈페이지") 원격 저장소 업로드, 그리고 웹페이지(GitHub Pages) 배포**까지 전 과정을 실습합니다.

---

## 🎯 학습 목표
* Colab 노트북(`.ipynb`)과 시각화 산출물(`.png`, `.csv`)을 로컬 작업 폴더에 체계적으로 정리합니다.
* **`CLAUDE.md`**에 Git 규칙(`.gitignore` 및 커밋 메시지 기준)을 정의해 대용량 데이터 유출이나 불필요한 파일 업로드를 방지합니다.
* 터미널에서 **Claude Code**에 지시하여 `git init` → `commit` → `push` → **GitHub Pages 배포**까지 막힘없이 수행합니다.

---

## 🛠️ 사전 준비물
* [Git](https://git-scm.com "Git 공식 홈페이지") 설치 완료 👉 [방법 안내](https://github.com/KimPandas/ok/blob/main/md/git.md)
* [GitHub](https://github.com/ "GitHub 공식 홈페이지") 계정 및 로그인 완료 👉 [방법 안내](https://github.com/KimPandas/ok/blob/main/md/fork.md#1%EF%B8%8F%E2%83%A3-step-1-github-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-%EB%B0%8F-%EB%A1%9C%EA%B7%B8%EC%9D%B8%ED%95%98%EA%B8%B0)
* [Claude Code](https://claude.com "Claude Code 공식 문서") 설치 및 로그인 완료 👉 [방법 안내](https://github.com/KimPandas/ok/blob/main/md/claude2.md)


---

## 1️⃣ Step 1. Google Colab 결과물 다운로드 및 폴더 구성

### 1. Colab에서 분석 파일 내려받기
- Google Colab 상단 메뉴 → **파일(File) → 다운로드(Download) → `.ipynb` 다운로드** 클릭
- 코드 실행으로 생성된 주요 시각화 그래프(`.png`)나 정제된 요약 데이터(`.csv`)가 있다면 좌측 파일(폴더 아이콘) 탭에서 우클릭 → **다운로드**로 함께 저장합니다.

### 2. 로컬 프로젝트 폴더 구조 잡기
`C:` 드라이브 바로 아래에 **`data_project`** 폴더(`C:/data_project/`)를 만들고, 내려받은 파일을 아래와 같이 하위 폴더별로 배치합니다.

```text
C:/data_project/
├── CLAUDE.md                 # Claude Code 전용 Git·배포 지침서 (2단계에서 생성)
├── notebook/                 # Colab에서 다운로드한 주피터 노트북 폴더
│   └── analysis.ipynb
├── images/                   # 시각화 결과 이미지 (.png)
│   └── result_plot.png
└── data/                     # 원본 또는 정제 데이터 (.csv) - ※ GitHub 수동 업로드 전용
    └── sample_data.csv
```

---

## 2️⃣ Step 2. Git · GitHub 전용 `CLAUDE.md` 세팅하기

데이터 분석 프로젝트에서는 원본 데이터나 개인정보가 포함된 파일이 실수로 GitHub에 자동 업로드되는 사고가 자주 발생합니다. 프로젝트 최상단에 `CLAUDE.md`를 만들어 Claude Code가 안전한 규칙을 따르도록 설정합니다.

`C:/data_project/` 최상단에 **`CLAUDE.md`** 파일을 생성하고 아래 내용을 붙여넣습니다.

```markdown
# Project Instructions: 데이터 분석 Git 버전 관리 및 배포 규칙

## 1. Git 보안 및 파일 제외(.gitignore) 원칙
- **`data/` 폴더 보호 (수동 업로드 원칙):** `data/` 폴더 내 모든 데이터 파일은 Git 자동 추적 및 `git push` 대상에서 반드시 제외(`data/`를 `.gitignore`에 등록)하세요. 데이터 파일은 사용자가 필요한 경우에만 GitHub 웹 인터페이스에서 **수동 업로드**합니다.
- **기타 민감·임시 파일 제외:** 임시 체크포인트(`.ipynb_checkpoints/`), 환경변수(`.env`), OS 시스템 파일(`.DS_Store`, `Thumbs.db`)도 `.gitignore`에 추가하여 Git 추적에서 제외하세요.
- GitHub에 올리기 전 `git status`를 먼저 확인하고, `data/` 폴더나 제외해야 할 파일이 포함되어 있다면 사용자에게 즉시 경고하세요.

## 2. 커밋 메시지(Commit Message) 규칙
- 모든 커밋 메시지는 한국어로 명확하게 작성하며, 아래 말머리를 붙입니다.
  - `feat:` 새로운 분석 코드, 시각화 그래프, 웹페이지 추가
  - `docs:` README.md 및 분석 결과 해석 문서 수정
  - `fix:` 코드 오류 수정 및 데이터 전처리 로직 개선
  - `chore:` .gitignore 및 환경 설정 변경

## 3. 문서화 및 배포 기준
- `README.md`를 작성할 때는 **[분석 목적 / 데이터 설명 / 주요 시각화 결과 / 분석의 장점 / 실행 및 재현 방법]**이 포함되도록 구조화하세요.
  - **분석의 장점 강조:** 분석 방법론이나 결과물이 가진 강점과 의의(**분석의 장점**)는 반드시 포함하여 작성하세요. 반면, 한계점이나 아쉬운 점은 꼭 필요한 경우에만 선택적으로 기재하고, 억지로 분량을 채우지 마세요.
  - **자연스러운 인간 연구자 톤 유지 (AI 흔적 배제):** `README.md` 및 배포용 웹페이지(`index.html`) 본문에는 Git 커밋 이력, 파일 제외(`.gitignore`) 과정, 혹은 AI가 문서를 생성·분석했다는 메타 발언("AI가 분석한 결과...", "Git 추적에서 제외됨" 등)을 일절 포함하지 마세요. 연구자 본인이 직접 정리한 순수 분석 보고서처럼 자연스럽게 작성하세요.
- **재현 가능성(Reproducibility) 제공:** 실행 및 재현 방법 섹션에서는 별도의 장황한 환경 설정 설명 대신, 저장소에 함께 업로드된 `notebook/` 폴더 내 주피터 노트북 파일(`notebook/analysis.ipynb`)을 재현 가능 코드로 소개하고 마크다운 상대 경로 링크(`[분석 노트북 열기](./notebook/analysis.ipynb)`)로 바로 연결해 주세요.
- `images/` 폴더 내 그래프 이미지는 `README.md` 본문에 마크다운 이미지 문법(`![설명](./images/파일명.png)`)으로 삽입하여 GitHub 화면에서 바로 보이게 만드세요.
```

---

## 3️⃣ Step 3. Claude Code로 Git 버전 관리 실습

이제 직접 Git 명령어를 외워서 치는 대신, Claude Code에게 의도를 설명하고 실행을 위임합니다.

### 1. 작업 폴더에서 Claude Code 실행
```bash
cd C:/data_project
claude
```

### 2. 첫 번째 버전(v1) 초기화 및 커밋하기
아래 프롬프트를 입력해 Git 저장소 초기화, `.gitignore` 생성(`data/` 제외 포함), `README.md` 초안 작성 및 첫 커밋을 한 번에 진행합니다.

```text
현재 폴더를 Git 저장소로 초기화해 줘.
1) CLAUDE.md 규칙에 맞춰 data/ 폴더와 임시 파일이 제외되도록 .gitignore 파일을 먼저 만들어 줘.
2) notebook/analysis.ipynb와 images/ 폴더의 결과물을 분석해서 프로젝트 소개와 주요 그래프가 포함된 README.md를 작성해 줘.
3) git status로 data/ 폴더가 제외되었는지 확인한 뒤, 스테이징하고 첫 번째 커밋(v1)을 진행해 줘.
```
*(※ Claude Code가 명령어 실행 승인을 요청하면 내용을 확인한 뒤 `Yes`를 눌러 진행합니다.)*

### 3. 수정 이력(v2) 만들어 버전 비교 체험하기
버전 관리의 핵심은 수정 전과 후의 차이를 기록하는 것입니다.

```text
README.md의 '주요 시각화 결과' 섹션 아래에 데이터 분석의 한계점과 향후 개선 방향 2가지를 추가해 줘. 수정이 끝나면 변경된 부분(git diff)을 나에게 보여주고, 두 번째 커밋(v2)으로 기록해 줘.
```

---

## 4️⃣ Step 4. GitHub 업로드(Push) 및 웹페이지 배포

로컬 PC에 기록된 버전 이력을 GitHub 원격 저장소에 올리고, 누구나 링크로 접속해 볼 수 있는 **분석 결과 웹페이지(GitHub Pages)**로 배포합니다.

### 방법 A. GitHub CLI(`gh`)가 로그인된 경우 (원클릭 자동화)
```text
내 GitHub 계정에 'data_project'라는 이름의 공개(Public) 원격 저장소를 새로 만들고, 지금까지 작업한 로컬 Git 커밋 내역을 모두 Push해 줘.
```

### 방법 B. GitHub 웹사이트에서 직접 저장소를 만든 경우
1. [GitHub](https://github.com)에 로그인해 우측 상단 **`+` → New repository**를 클릭하고 저장소(예: `data_project`)를 생성합니다.
2. 생성된 저장소의 HTTPS 주소(`https://github.com`)를 복사한 뒤 Claude Code에 입력합니다.
```text
원격 저장소 주소는 https://github.com/KimPandas/data_project 이야. 이 주소로 remote를 연결하고 main 브랜치로 Push해 줘.
```

### 📁 (선택) `data/` 폴더 데이터 수동 업로드 방법
`CLAUDE.md` 규칙에 따라 `data/` 폴더는 자동 Push에서 제외되었습니다. 공개해도 안전한 샘플 데이터(`sample_data.csv`)를 저장소에 함께 올리고 싶다면 아래처럼 수동으로 업로드합니다.
1. 내 GitHub 저장소 페이지 상단에서 **`Add file` → `Upload files`**를 클릭합니다.
2. 로컬의 `C:/data_project/data/` 폴더(또는 내부 `.csv` 파일)를 브라우저 화면에 드래그 앤 드롭한 뒤 **`Commit changes`**를 눌러 저장합니다.

---

## 🌐 분석 결과 포트폴리오 웹페이지 배포 (GitHub Pages)

단순 코드 저장소를 넘어, 비전공자나 교수님도 웹 브라우저에서 바로 볼 수 있는 리포트 페이지로 배포합니다.

### 1. Claude Code로 배포용 `index.html` 생성 및 업로드
```text
README.md와 images/ 폴더의 그래프를 바탕으로 깔끔한 단일 웹페이지(index.html)를 만들어 줘. 완성되면 Git으로 커밋하고 GitHub에 Push해 줘.
```

### 2. GitHub Pages 활성화하기
1. 내 GitHub 저장소 상단 **`Settings`** 탭 → 좌측 메뉴 **`Pages`** 클릭
2. **Branch** 항목에서 `main` 브랜치(`/root`) 선택 후 **`Save`** 클릭

### 3. 완성된 웹페이지 주소 확인 및 접속 방법
`Save`를 누른 직후에는 GitHub 서버가 웹페이지를 생성(Build)하는 중이므로 **약 1~2분 정도 대기**해야 합니다.

- **방법 ① 설정 화면에서 바로 접속하기 (추천)**
  1. 1~2분 뒤 현재 페이지(`Settings → Pages`)에서 **새로고침(`F5`)**을 누릅니다.
  2. 상단에 **`Your site is live at ...`** 문구와 함께 나타나는 **`Visit site`** 버튼을 클릭합니다.
  3. 생성된 [배포 주소](https://github.com/KimPandas/data_project)를 클릭해 내 데이터 분석 리포트가 웹에 배포된 것을 확인합니다.

- **방법 ② URL 규칙으로 직접 주소 만들기**
  GitHub Pages는 아래 공식 규칙에 따라 고유 웹 주소가 자동으로 부여됩니다.
  - **공식 주소 형식:** `https://<사용자명>.github.io/<저장소명>/`
  - **작성 예시:** 사용자명이 `panda-kim`이고 저장소 이름이 `data_project`인 경우
    👉 `https://KimPandas.github.io/data_project/`


---

## ✅ 실습 완료 체크리스트
- [ ] Colab에서 내려받은 `.ipynb`는 `notebook/`에, 그래프(`.png`)는 `images/`에, 데이터(`.csv`)는 `data/`에 정리했다.
- [ ] `CLAUDE.md` 규칙에 따라 `data/` 폴더가 제외된 `.gitignore`와 `README.md`가 생성되고, 최소 2회 이상 커밋(v1, v2)을 기록했다.
- [ ] GitHub 원격 저장소에 코드와 그래프가 정상적으로 업로드(Push)되었고, 필요한 데이터는 웹에서 수동 업로드했다.
- [ ] GitHub Pages를 통해 내 분석 결과물이 외부에서 접속 가능한 웹페이지로 배포되었다.


