# 🎓 학술 DB 문헌 검색

<img src=https://i.postimg.cc/qR3GNjzh/lil-foot-open-book-1428428-1920.jpg, width=600>

학술 DB는 논문·학위논문·연구보고서의 서지 정보(제목, 저자, 연도, 학술지, 초록, DOI)와 원문을 모아 조건별로 찾게 해 주는 검색 시스템입니다. 오늘 실습에서는 과학철학 대표 논쟁(칼 포퍼·토머스 쿤)을 검색해 기준 논문 1편을 찾고, 브라우저의 [Zotero Connector](https://zotero.org "Zotero Connector 다운로드")로 서지 정보를 저장합니다.

---

## 🌐 주요 학술 문헌 검색 사이트 안내

연구 분야와 목적(전 세계 통합 검색, 이공계 전문 DB, 오픈액세스, 국내 논문 등)에 따라 적절한 학술 DB를 선택해 활용합니다.

### 1. 해외 통합 및 인용 색인 DB
* **[Google Scholar](https://scholar.google.com/ "Google Scholar"):** 전 세계 학술 논문, 학위논문, 단행본, 학술회의 발표자료를 폭넓게 검색할 수 있는 가장 대중적인 학술 검색 엔진입니다.
* **[Semantic Scholar](https://semanticscholar.org "Semantic Scholar"):** AI 기반으로 논문의 핵심 요약(TL;DR)과 인용 맥락, 유사 논문을 직관적으로 탐색할 수 있는 무료 학술 검색 플랫폼입니다.
* **[SciSpace](https://scispace.com/):** AI 기반 문헌 고찰(Literature Review) 표 자동 생성과 AI 코파일럿(Chat with PDF) 기능을 통해 여러 논문을 한눈에 비교하고 한국어로 질의응답하며 읽을 수 있는 학술 탐색 도구입니다.
* **[Scopus](https://scopus.com "Scopus") / [Web of Science](https://webofscience.com "Web of Science"):** 동료 심사(Peer-review)를 거친 우수 국제 학술지(SCI급 등)의 서지 정보와 인용 지수를 제공하는 대표적인 인용 색인 DB입니다. *(※ 대학 도서관 구독 인증 필요)*

### 2. 이공계 분야별 전문 DB 및 프리프린트(Preprint)
* **[PubMed](https://nih.gov "PubMed"):** 미국 국립의학도서관(NLM)에서 운영하는 생명과학·의학·바이오 분야의 표준 무료 학술 DB입니다.
* **[IEEE Xplore](https://ieee.org "IEEE Xplore"):** 전기·전자공학, 컴퓨터공학, 로봇공학, 통신 분야의 세계 최대 학술지 및 학술대회 논문 DB입니다.
* **[arXiv](https://arxiv.org "arXiv"):** 물리학, 수학, 컴퓨터과학(AI), 통계학 등의 최신 연구 논문을 출판 전(Preprint) 단계에서 누구나 무료로 열람할 수 있는 오픈액세스 저장소입니다.

### 3. 국내 학술 문헌 DB
* **[RISS (학술연구정보서비스)](https://riss.kr "RISS"):** 한국교육학술정보원(KERIS)에서 운영하며, 전국 대학 도서관이 소장한 국내·외 학술논문과 석·박사 학위논문을 통합 검색할 수 있습니다.
* **[DBpia](https://dbpia.co.kr "DBpia") / [KISS (한국학술정보)](https://kstudy.com "KISS"):** 국내 주요 학회지 및 전문 간행물의 원문 PDF를 제공하는 대표 국내 학술 DB입니다.
* **[ScienceON](https://kisti.re.kr "ScienceON"):** 한국과학기술정보연구원(KISTI)에서 운영하는 과학기술 분야 특화 플랫폼으로, 논문·특허·연구보고서를 한곳에서 탐색할 수 있습니다.

---

## 🎯 타겟 문헌 안내

<img src=https://i.postimg.cc/kgJR0fCG/gwahagcheolhag.png, width=600>

### 메인 타겟: 과학철학 (쿤의 패러다임과 포퍼의 초기 비판)
  - **논문 제목:** *Kuhn's paradigms and their early critics*
  - **번역:** 쿤의 패러다임과 초기 비판자들
  - **저자 / 연도:** John Preston (2024)
  - **학술지:** *Journal of Physics: Conference Series*, 2877(1), 012072
  - **DOI:** `10.1088/1742-6596/2877/1/012072`
  - **선정 이유:** 쿤의 《과학혁명의 구조》에 대한 칼 포퍼, 라카토슈, 파이어아벤트의 초기 비판을 명료하게 정리한 오픈 액세스(CC BY 4.0) 논문입니다. 기관 구독 없이도 누구나 전문 PDF를 무료로 내려받아 실습을 이어갈 수 있습니다.


### 보조 타겟 (오픈액세스 원문 바로 열기): AI 대표 논문
* **논문 제목:** *Attention Is All You Need*
* **번역:** 필요한 건 어텐션뿐
* **저자 / 연도:** Ashish Vaswani 외 7명 (2017, NeurIPS 2017 / [arXiv](https://arxiv.org "arXiv Attention Is All You Need"))
* **식별자 / DOI:** `arXiv:1706.03762` / `10.48550/arXiv.1706.03762`
* **선정 이유:** 기관 구독 없이 초록과 PDF 전문을 즉시 열 수 있어, 실습이 막힘없이 이어집니다.

---
## 🔍 단계별 검색 실습

- [Google Scholar](https://scholar.google.com/ "Google Scholar") 기준으로 실습이 진행됩니다.

### 1단계. 검색식 입력하기 
주제를 핵심 개념으로 쪼개고, 함께 들어가야 할 개념은 `AND`, 같은 뜻의 표현은 `OR`, 고정 구문은 큰따옴표(`" "`)로 묶습니다.

```text
("Thomas Kuhn" OR Kuhn) AND ("Karl Popper" OR Popper) AND paradigms AND "early critics"
```

- **연도 필터 확인:** 최근 발표된 현대적 리뷰 논문을 찾으려면 왼쪽 필터에서 발행 연도 범위(예: `2020년 이후`)를 좁혀 봅니다.
- **유형 및 무료 원문 구분:** 검색 결과에 `[도서]`로 표시되는 단행본 대신 학술지 이름과 권·호·DOI가 있는 학술지 논문을 고르고, 오른쪽에 **`[PDF]`** 링크가 떠 있는지 확인합니다.

기본 불리언 연산자(`AND`, `OR`) 외에 아래 서식을 조합하면 방대한 논문 속에서 원하는 자료만 골라낼 수 있습니다.

| 검색 연산자 | 역할 및 설명 | 실전 검색식 예시 |
|---|---|---|
| `" "` (큰따옴표) | 단어 순서까지 정확히 일치하는 고정 구문 검색 | `"normal science" "early critics"` |
| `-` (마이너스) | 특정 단어가 포함된 문헌 제외 (노이즈 제거) | `"Thomas Kuhn" paradigm -education` *(교육학 분야 제외)* |
| `intitle:` | 논문 제목에 핵심 키워드가 반드시 들어간 문헌만 검색 | `intitle:"Kuhn's paradigms"` |
| `author:` | 특정 **연구자(저자)**가 쓴 논문만 모아 보기 | `author:"John Preston" Kuhn` |
| `source:` | 특정 **학술지(저널)**에 실린 논문만 한정 검색 | `source:"Journal of Physics" Kuhn` |
| `filetype:pdf` | 웹상에 무료 PDF 원문이 직접 공개된 파일만 찾기 | `"Kuhn's paradigms and their early critics" filetype:pdf` |
| `site:` | 특정 기관·저장소 도메인 내부에서만 검색 | `site:arxiv.org "transformer"` |
| `~` (물결표) | 해당 단어와 유사어·동의어까지 넓혀서 검색 | `~criticism "scientific method"` |

### 2단계. 정확히 1편 집어내기 (DOI·제목 검색)
후보가 너무 많을 때는 제목 구문이나 DOI를 그대로 붙여 넣어 원하는 기록을 한 번에 확인합니다.

```text
"Kuhn's paradigms and their early critics"
```

또는

```text
10.1088/1742-6596/2877/1/012072
```



### 3단계. [Zotero Connector](https://zotero.org "Zotero Connector 다운로드")로 저장하기
1. 검색 결과에서 논문 상세 페이지를 엽니다(유료 장벽으로 PDF가 잠겨 있어도 서지 정보와 초록 페이지는 열립니다).
2. 브라우저 우측 상단의 **Zotero Connector** 아이콘 모양이 문서(학술지 논문) 아이콘으로 바뀌었는지 확인합니다.
3. 아이콘을 한 번 클릭해 기준 논문 1편을 내 [Zotero](https://zotero.org "Zotero 공식 홈페이지") 라이브러리에 저장합니다.

---

## ✅ 실습 완료 체크
* [ ] 단행본(`[도서]`)이 아닌 학술지 논문 또는 프리프린트 상세 페이지를 열었다.
* [ ] Zotero에 제목, 저자, 연도, DOI가 포함된 기준 논문 1편이 저장되었다.
