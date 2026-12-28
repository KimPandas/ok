# 🎓 논문 탐색 전용 AI 활용

키워드 검색만으로는 내가 모르는 핵심 선행 연구나 최신 후속 연구를 놓치기 쉽습니다. 이번 단계에서는 1단계에서 확보한 **기준 논문(Seed Paper) 1편**을 출발점으로 삼아, AI 기반 학술 탐색 도구를 이용해 **인용 네트워크**(선행·후속·유사 연구)를 따라가며 핵심 문헌 **2편을 추가로 확보**합니다.

---

## 🎯 도구별 역할 한눈에 보기

| 도구 | 핵심 기능 | 오늘 실습에서의 역할 |
| :--- | :--- | :--- |
| **[Semantic Scholar](https://semanticscholar.org "Semantic Scholar")** | AI 한 줄 요약(`TL;DR`), 인용 맥락 분류(방법론·배경·결과 인용), 유사 논문 추천 | 기준 논문의 **핵심 요지와 직계 후속·유사 연구**를 빠르게 스캔 |
| **[ResearchRabbit](https://researchrabbit.ai "ResearchRabbit")** | 인용 네트워크 시각화 그래프(Earlier / Later / Similar Work), Zotero 양방향 동기화 | 시간순(선행→후속) **연구 계보를 한눈에 보고 2편을 Zotero로 전송** |

---

## 🔍 단계별 실습 가이드

### 1단계. [Semantic Scholar](https://semanticscholar.org "Semantic Scholar")에서 유사·후속 논문 탐색
1. **[Semantic Scholar](https://semanticscholar.org "Semantic Scholar") 접속 및 기준 논문 검색**
   * 검색창에 1단계 메인 타겟 논문 제목 또는 DOI를 입력합니다.
     <img src=https://i.postimg.cc/5trNymC9/image.png, width=600>
     ```text
     Kuhn's paradigms and their early critics
     ```
     *(※ 보조 타겟으로 진행할 경우 `Attention Is All You Need` 입력)*
2. **AI 한 줄 요약(`TL;DR`) 확인**
   * 논문 상세 페이지 상단의 **`TL;DR`**(Too Long; Didn't Read) 박스를 통해 AI가 압축한 논문의 핵심 결론을 먼저 파악합니다.
3. **인용 및 유사 문헌 탭 탐색**
   * **`Citations` (이 논문을 인용한 후속 연구):** 기준 논문 이후에 발표된 최신 후속 연구 목록을 확인합니다. *('Highly Influential' 필터를 켜면 영향력 높은 후속 연구만 걸러볼 수 있습니다.)*
   * **`References` (이 논문이 인용한 선행 연구):** 논쟁의 뿌리가 되는 핵심 선행 문헌을 확인합니다.
   * **`Related Papers` (유사 논문):** 키워드가 완전히 일치하지 않아도 주제가 맞닿아 있는 추천 논문을 확인합니다.

---

### 2단계. [ResearchRabbit](https://researchrabbit.ai "ResearchRabbit")으로 인용 네트워크 확장 및 수집
1. **[ResearchRabbit](https://researchrabbit.ai "ResearchRabbit") 로그인 및 컬렉션 생성**
   * [ResearchRabbit](https://researchrabbit.ai "ResearchRabbit")에 접속(무료 회원가입/로그인)한 뒤 **`+ New Collection`**을 눌러 새 컬렉션(예: `포퍼_쿤_과학철학`)을 만듭니다.
2. **기준 논문(Seed Paper) 추가하기**
   * **`Add Papers`** 버튼을 클릭하고 기준 논문 제목(`Kuhn's paradigms and their early critics`) 또는 DOI(`10.1088/1742-6596/2877/1/012072`)를 검색해 컬렉션에 추가합니다.
   * *(Tip: 우측 상단 `Connect to Zotero`를 연동하면 Zotero 컬렉션을 그대로 불러올 수도 있습니다.)*
3. **인용 네트워크 그래프 탐색하기**
   * 추가된 기준 논문을 클릭하면 우측에 탐색 메뉴가 열립니다. 아래 3가지 버튼을 눌러 네트워크 그래프(초록색 노드)를 펼칩니다.
     * **`Similar Work`:** 주제가 가장 유사한 논문 군집 탐색
     * **`Earlier Work`:** 기준 논문 이전에 발표된 **선행 연구(뿌리 논문)** 탐색
     * **`Later Work`:** 기준 논문 이후에 발표된 **후속 연구(최신 동향)** 탐색
   * 그래프에서 **노드(원) 크기가 크거나 연결선이 많은 핵심 논문**을 클릭해 초록을 읽어봅니다.
4. **핵심 문헌 2편 추가 수집하기**
   * 연구 맥락을 이해하는 데 꼭 필요한 **선행 논문 1편 + 후속 논문 1편**(총 2편)을 선정합니다.
   * 논문 상세 창에서 `Add to Collection`을 누른 뒤, 브라우저 우측 상단의 **[Zotero Connector](https://zotero.org "Zotero Connector 다운로드")** 아이콘을 클릭해 내 Zotero 라이브러리로 저장합니다. *(또는 Zotero 연동 동기화 활용)*

---

## ✅ 실습 완료 체크
* [ ] [Semantic Scholar](https://semanticscholar.org "Semantic Scholar")에서 기준 논문의 `TL;DR` 요약과 인용 맥락을 확인했다.
* [ ] [ResearchRabbit](https://researchrabbit.ai "ResearchRabbit")의 `Earlier Work` / `Later Work` 그래프를 통해 선행·후속 논문 **2편**을 골라냈다.
* [ ] 기존 기준 논문 1편 + 추가 수집 2편을 합쳐 **Zotero 라이브러리에 총 3편의 문헌**이 모였다.

