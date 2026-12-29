# 🌐 학술 문헌 번역 가이드

<img src=https://i.postimg.cc/vZk80B2v/geralt-translate-110777-1920.jpg, width=600>

- 영문 논문을 읽을 때 매번 문장을 복사해서 웹 번역기에 붙여넣으면 독해 흐름이 끊기고 시간도 오래 걸립니다. 
- [Zotero](https://www.zotero.org/ "Zotero 공식 홈페이지")와 [DeepL](https://deepl.com "DeepL 번역기")을 활하면 **PDF 뷰어 안에서 드래그만으로 즉시 번역**하거나, **논문 PDF 전체를 레이아웃 그대로 한국어 파일로 변환**할 수 있습니다.

---

## 1️⃣ 방법 1. Zotero 플러그인으로 즉시 번역하기

**[Zotero PDF Translate](https://github.com/windingwind/zotero-pdf-translate/releases "Zotero PDF Translate 릴리즈")** 플러그인을 설치한 뒤, **API 키가 필요 없는 무료 기본 엔진**(Google, Bing 등)을 선택하면 설정 없이 바로 드래그 번역이 작동합니다.

### 👉 Step 1. 플러그인( `.xpi` ) 설치하기
1. [Zotero PDF Translate 릴리즈 페이지](https://github.com/windingwind/zotero-pdf-translate/releases "Zotero PDF Translate 릴리즈")에 접속해 최신 버전 아래의 **`zotero-pdf-translate.xpi`** 파일을 다운로드합니다.
   * *(※ 클릭 시 브라우저에서 열리거나 오류가 나면 링크를 **마우스 우클릭 → 다른 이름으로 링크 저장**으로 받으세요.)*
2. Zotero 프로그램을 열고 상단 메뉴 **`도구(Tools)`** → **`플러그인(Plugins)`**을 클릭합니다.
3. 우측 상단 톱니바퀴(⚙️) 아이콘 클릭 → **`Install Add-on From File...`** 선택 → 방금 받은 `.xpi` 파일을 열어 설치한 뒤 Zotero를 재시작합니다.

### 👉 Step 2. API 키 없는 무료 엔진 선택 및 사용
1. Zotero 상단 메뉴 **`편집(Edit)`** *(Mac은 `Zotero`)* → `설정(Settings)` → 좌측 **`번역(Translate)`** 탭으로 들어갑니다.
2. `번역 서비스(Service)`에서 API 키 입력칸이 없는 `Google` 또는 `Bing`을 선택하고, 대상 언어를 `한국어(Korean)`로 지정합니다.
3. 이제 Zotero에서 영문 논문 PDF를 열고 **모르는 문장을 마우스로 드래그**하면, 우측 사이드바와 팝업창에 한국어 번역이 즉시 나타납니다.

<img src=https://i.postimg.cc/jdmjsbGH/image.png, width=600>

---

## 2️⃣ 방법 2. Zotero 플러그인에 DeepL API 연결하기

보다 매끄러운 학술 문체 번역을 원한다면, 번역 전문 AI인 [DeepL](https://deepl.com "DeepL 번역기")의 무료 API를 Zotero 플러그인에 직접 연동할 수 있습니다.

### 👉 Step 1. DeepL API 무료 키(Secret Key) 발급받기
Zotero 플러그인에 DeepL을 연결하려면 일반 웹 로그인 비밀번호가 아니라 **개발자용 API 키**가 필요합니다. *(무료 플랜 기준 **매월 50만 자까지 무료** 제공)*

1. [DeepL API 회원가입 페이지](https://deepl.com "DeepL API 공식 페이지")에 접속해 `무료로 가입하기 (DeepL API Free)`를 진행합니다.
   * *(※ 해외 결제 카드 등록 절차가 나올 수 있으나, Free 플랜은 한도 내에서 요금이 청구되지 않습니다.)*
2. 로그인 후 우측 상단 계정 메뉴 → **`계정(Account)`** → **`API 키(API Keys)`** 탭으로 이동합니다.
3. 화면에 표시된 **`DeepL API용 인증 키`** 우측의 복사 버튼을 눌러 키를 복사해 둡니다. *(※ 타인에게 노출되지 않도록 주의하세요.)*

### 👉 Step 2. Zotero 설정에 DeepL 연결하기
1. Zotero 상단 메뉴 **`편집(Edit)`** *(Mac은 `Zotero`)* → `설정(Settings)`을 엽니다.
2. 좌측 메뉴에서 **`번역(Translate)`** 탭을 클릭합니다.
3. **`서비스(Services)`** 항목에서 아래와 같이 설정합니다.
   * **번역 서비스:** `DeepL` *(또는 `DeepL API Free`)* 선택
   * **Secret (API 키):** 2단계에서 복사한 인증 키 붙여넣기
   * **대상 언어(Target Language):** `한국어 (Korean)` 선택
4. 설정 창을 닫고 Zotero에서 영문 논문 PDF를 열어 문장을 드래그해 번역이 잘 뜨는지 확인합니다!


---

## 3️⃣ 방법 3. DeepL 웹사이트에서 논문 PDF 전체 한 번에 번역하기

문장별 번역이 아니라 **논문 PDF 파일 전체의 표·그림·단락 배치를 그대로 유지한 채 한국어 PDF 파일로 통째로 바꾸고 싶을 때** 사용하는 방법입니다.

### 👉 Step 1. DeepL 파일 번역 페이지에서 업로드
1. [DeepL 문서 번역 페이지](https://www.deepl.com/en/translator/files "DeepL PDF 문서 번역")에 접속해 **무료 계정**으로 로그인합니다.
2. **`파일 번역(Translate files)`** 탭을 선택하고, Zotero에 저장된 영문 논문 **`.pdf` 파일**을 마우스로 끌어다 놓습니다(`Drag & Drop`).
3. 도착 언어를 **`한국어`**로 선택한 뒤 **`한국어로 번역`** 버튼을 클릭합니다.

### 👉 Step 2. 번역된 한국어 PDF를 Zotero에 함께 보관하기
1. 잠시 후 레이아웃이 그대로 유지된 한국어 PDF 파일(`논문제목_ko.pdf`)이 자동으로 다운로드됩니다.
2. 다운로드된 파일을 Zotero의 원본 논문 항목 위로 **마우스로 드래그 앤 드롭**하여 첨부합니다.
3. 이제 Zotero 한 곳에서 **영어 원본 PDF와 한국어 번역본 PDF를 나란히 열어 비교**하며 읽을 수 있습니다.

---

## 💡 상황별 추천 번역 조합 요약

| 상황 | 추천 방법 | 특징 및 무료 한도 |
| :--- | :--- | :--- |
| **빠른 문장 스캔** | **Zotero 플러그인 (`Google` / `Bing`)** | API 키 불필요, Zotero 안에서 즉시 팝업 번역, **무제한 무료** |
| **핵심 단락 정밀 독해** | **Zotero + DeepL 앱 (`Ctrl + C` × 2)** | API 키 불필요, 자연스러운 학술 문체 번역, **무제한 무료** |
| **기준 논문 통째로 읽기** | **DeepL 웹 파일 번역 (`Translate files`)** | 표·그림·수식 레이아웃 유지, 무료 계정은 **월 1개 파일(5MB 이하)** 지원 |


