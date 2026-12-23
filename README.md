# 📚 책·기술 문서를 AI 에이전트가 꺼내 쓰는 스킬로 — PDF·EPUB·DOCX를 챕터별 스킬로 변환 (Book-to-Skill 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) (License: MIT, Copyright (c) 2025 virgiliojr94) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

<p align="center">
  <img src="docs/assets/banner.webp" alt="책을 펼쳐 든 Booklin — 페이지가 흩어져 반짝이다 정돈된 격자로 자리 잡는 모습" width="100%">
</p>

<p align="center"><strong>책을 넘어, 사람의 지식을 측정 가능한 에이전트 스킬로.</strong></p>

<p align="center">
<strong>기술서 한 권, 문서 폴더, 여러 출처 모음을 하나의 에이전트 스킬로 바꿉니다 — GitHub Copilot CLI, Amp, Claude Code, Codex, Hermes Agent, OpenCode, OpenClaw에서 공부하고, 찾아보고, 작업하면서 바로 씁니다.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent_Skills-Open_Standard-blueviolet?style=for-the-badge" alt="Agent Skills 표준">
  <img src="https://img.shields.io/badge/PDF%20%E2%80%A2%20EPUB%20%E2%80%A2%20DOCX%20%E2%80%A2%20MD%20%E2%80%A2%20HTML%20%E2%80%A2%20RTF%20%E2%80%A2%20MOBI%20%E2%80%A2%20MCP-supported-green?style=for-the-badge" alt="지원 형식과 MCP">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">
  <a href="https://github.com/sponsors/virgiliojr94"><img src="https://img.shields.io/github/sponsors/virgiliojr94?style=for-the-badge&color=ea4aaa&logo=githubsponsors&logoColor=white" alt="후원"></a>
</p>

## 3초 훅 (빠른 요약)

- **무엇인가요?** 기술서·사내 문서·논문 묶음을 **챕터별 파일로 나뉜 에이전트 스킬**로 바꿔 주는 스킬입니다. 요약문이 아니라 구조를 뽑습니다: 핵심 프레임워크, 결정 규칙, 기법, 안티패턴, 용어집, 치트시트. 평문 PDF가 아니라면 PDF·EPUB·DOCX·HTML·Markdown·TXT·RTF·MOBI/AZW를 지원하고, MCP 도서 검색으로 원격에서 찾아 읽을 수도 있습니다.
- **3초 사용법:** 스킬을 설치한 뒤 에이전트에게 책 파일을 주며 `/book-to-skill ./내책.pdf`라고 하면, 추출기가 문서를 정리하고 에이전트가 `~/.agents/skills/<슬러그>/`에 스킬을 만듭니다. 이후에는 `/my-book replication`처럼 주제를 물어보면 필요한 챕터만 불러와 답합니다.
- **3초 설치 (이 한국어판 저장소)**

  ```bash
  # 크로스 에이전트 스킬 CLI로 한 줄 설치
  npx skills add pyojeonglim/book-to-skill-ko

  # 또는 직접 클론 (Claude Code 기준, /book-to-skill 등록)
  git clone https://github.com/pyojeonglim/book-to-skill-ko.git ~/.claude/skills/book-to-skill
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 문서 `SKILL.md`, `GENERATION.md`(7단계 이후 생성 워크플로)를 한국어로 번역했습니다. 원문은 `README.en.md`, `SKILL.en.md`, `GENERATION.en.md`에 그대로 보존했습니다. `SKILL.md`의 frontmatter `description`은 원문을 유지하고 한국어 설명을 덧붙였으며, 명령어·파일 경로·환경 변수·절차 번호는 원본 그대로 둡니다. `references/`, `docs/`, `book_to_skill/`(Python 코드), `ui/`, `tests/`, `tools/`는 원본 그대로(영문)입니다. 번역으로 인한 CI 실패 메일과 봇 PR을 막기 위해 `.github/workflows/`와 `.github/dependabot.yml`은 제외했습니다. 원본은 `virgiliojr94/book-to-skill`입니다.

---

**3단계로 동작합니다:**

1. **가리키거나 검색** — 디스크의 파일·폴더를 주거나(MCP 없이 파일 모드, `/book-to-skill ./my-book.pdf`), MCP로 원격 검색합니다(`/book-to-skill search "Pro Git"`).
2. **책을 스킬로 증류** — 프레임워크, 결정 규칙, 안티패턴, 챕터별 파일로 만듭니다. 요약이 아니라 구조입니다.
3. **에이전트가 필요할 때 로드** — `/my-book replication`처럼 물으면 해당 챕터를 읽어 그 본문으로 답합니다. 답변 정확도는 아직 측정하지 않습니다.

---

## 🤔 왜 필요한가

<img align="right" width="200" src="docs/assets/booklin.png" alt="book-to-skill 마스코트 Booklin — 책을 든 보라색 마법사">

좋은 기술서를 샀습니다. 한 번 읽었습니다. 세 달 뒤에는 7장이 있었다는 것조차 기억나지 않습니다.

흔한 우회법은 도움이 되지 않습니다:
- 📄 "PDF에서 검색하지 뭐" → 답이 아니라 페이지 목록을 받습니다
- 🧠 "에이전트한테 이 책에 대해 물어봐야지" → 환각을 내거나 내용이 없다고 말합니다
- 📝 "읽으면서 메모해야지" → 다시는 열지 않을 200줄짜리 문서가 남습니다

**book-to-skill은 책을 에이전트가 필요할 때 로드하는 구조화된 스킬로 바꿔 이 문제를 풉니다.**

설치한 뒤에는 `/your-book-slug replication`라고만 입력하면 에이전트가 알맞은 챕터를 읽어 그 내용으로 답합니다. PDF를 뒤질 필요가 없습니다. 책이 내 워크플로의 일부가 됩니다.

열린 [Agent Skills](https://github.com/agentskills/agentskills) 표준을 지원하는 호스트라면 어디서든 동작합니다 — GitHub Copilot CLI, Amp, Claude Code, Codex, Hermes Agent, OpenCode, OpenClaw 모두 같은 `SKILL.md` 형식을 읽습니다.

---

## 📦 무엇을 만들어 주나

`/book-to-skill your-book.pdf`(또는 폴더, 글롭, 파일 목록)를 실행하면 사용자 레벨 크로스 에이전트 스킬 디렉터리 `~/.agents/skills/<slug>/`에 스킬 전체를 만듭니다. Copilot CLI, Amp, Codex, OpenCode, OpenClaw가 기본으로 찾아 읽는 한 벌입니다(OpenCode는 자체 관리 루트 `~/.config/opencode/skills/<slug>/`도 읽고, OpenClaw는 기본 상태 디렉터리를 쓸 때 함께 찾으며, 비기본 `OPENCLAW_STATE_DIR`를 쓰면 활성 상태의 `skills/` 루트를 씁니다). Claude Code에서 실행하면 `~/.claude/skills/<slug>/`에 확인된 심링크도 만듭니다 — 링크를 다시 읽어 확인되면 Claude Code가 스킬을 보고, 아니면 실행 보고서에 그렇게 적습니다. Hermes Agent는 개인 스킬을 카테고리별로 나누고 크로스 에이전트 루트를 스캔하지 않으므로 `/skills/<category>/<slug>/`에 설치됩니다. OpenClaw 관리, OpenCode 관리, 프로젝트 로컬 목적지는 명시적으로 요청하면 쓸 수 있습니다.

| 파일 | 용도 |
|------|------|
| `SKILL.md` | 핵심 사고 모델 + 챕터 인덱스 |
| `chapters/ch01-*.md` … | 챕터마다 한 파일, 필요할 때 로드 |
| `glossary.md` | 핵심 용어와 챕터 참조, 알파벳순 |
| `patterns.md` | 기법·알고리즘·디자인 패턴 모음 |
| `cheatsheet.md` | 결정 표와 빠른 참조 규칙 |

**챕터 파일은 필요할 때 로드합니다** — 그 주제를 물어보기 전까지는 스킬 예산에 잡히지 않습니다.

---

## 🏢 책 말고도

이름은 "book"이지만 입력은 구조화된 글이면 무엇이든 됩니다. 소유하고 자주 다시 읽는 지식에 같은 추출을 씁니다:

- **사내 문서** — 아키텍처 의사결정 기록(ADR), 런북, 온보딩 가이드. `docs/` 폴더 전체를 하나의 스킬로 접어 두고 코딩하면서 물어보세요.
- **브랜드·디자인 시스템** — 보이스 가이드라인, 톤앤매너 문서, 컴포넌트 원칙. 브랜드북을 60쪽 PDF를 훑는 대신 팀이 질문하는 스킬로 만듭니다.
- **연구 묶음** — 논문 더미와 내 메모를 하나의 스킬로 합치고, 새 자료가 들어올 때마다 업데이트합니다([업데이트 / 접어 넣기](#-사용법) 참고).
- **스펙·표준** — RFC, API 계약, 준수 문서처럼 자주 참조하지만 외우지는 않는 것.

자주 다시 여는 문서라면, 외웠으면 좋겠다는 생각이 드는 문서라면 후보입니다.

---

## 🧾 탐색 루프 비용 (The Discovery Loop Tax)

PDF를 읽는 에이전트는 읽기만 하지 않고 *돌아다닙니다*: 매 턴마다 목차를 다시 가져오고, 되돌아가고, 전체를 다시 처리합니다. book-to-skill은 그 구조화 비용을 변환할 때 **한 번만** 치러서, 질의 비용이 답에 비례하도록 합니다 — 책을 통째로 컨텍스트에 넣는 것보다 질의당 토큰이 적습니다. 덤프 쪽은 실제 책 두 권을 tiktoken으로 셌고, book-to-skill 쪽은 약 5,000토큰으로 가정한 값(측정 아님)이라 비율은 추정치입니다(`docs/performance.md` 참고).

📊 **전체 방법론·수치·책별 표 → [docs/performance.md](docs/performance.md#the-discovery-loop-tax)** (영문)

---

## ⚙️ 동작 방식

두 부분으로 나뉩니다. 결정론적 Python **추출기**(문서 → 깨끗한 텍스트 + 메타데이터)와, 명세를 따르는 **생성기**(에이전트가 `SKILL.md`를 따라 구조화된 스킬로 변환)입니다. 챕터 파일을 필요할 때 불러와 스킬 크기를 작게 유지합니다.

🔧 **전체 흐름(0~10단계, 추출 모드, 토큰 예산) → [docs/how-it-works.md](docs/how-it-works.md)** (영문)

---

## 🚀 사용법

진입점은 두 가지입니다 — 지금 손에 있는 것에 맞게 고르세요:

```text
/book-to-skill <path|folder|glob> [skill-name]   # 로컬 파일 변환 (PDF, EPUB, DOCX, MD…)
/book-to-skill search "<title, author, ISBN, or DOI>"  # MCP로 찾아 점진적으로 읽기
```

분석만 하기, 이전 분석에서 생성하기, 업데이트/접어 넣기 워크플로도 있습니다. 변환이 끝나면 생성된 스킬을 GitHub에 게시할 수 있습니다(`--private`가 기본). 게시하면 어떤 호스트든 `npx skills add`로 설치합니다.

▶️ **모든 모드와 예시 → [docs/usage.md](docs/usage.md)** (영문)

💬 **실제 사례 → [use cases](https://github.com/virgiliojr94/book-to-skill-use-cases)** (영문) — DevEx 책이 300명 이상 엔지니어 설문으로 바뀌었고, 막혔던 스캔 PDF는 [#130](https://github.com/virgiliojr94/book-to-skill/pull/130)이 됐습니다. 예시를 더하려면: 계정 정보는 본인 Gist에 두고, 목록에는 한 줄 PR만 올리면 됩니다.

---

## 🔍 검색 & 읽기 (MCP)

책 파일이 손에 없나요? 호스트 에이전트에 MCP 도서 제공자(예: `libgen-mcp`)가 설정돼 있으면 **Search & Read**로 제목·저자·ISBN·DOI로 검색해 정확한 판을 고르고, 챕터별로 같은 구조의 스킬로 변환합니다 — **디스크에 영구 사본을 내려받지 않고서요**:

```text
/book-to-skill search "Pro Git"
```

- **필요하면 안내해 주는 설정:** 실제 MCP 제공자가 없는 상태에서 `/book-to-skill` 또는 `/book-to-skill search`를 실행하면, 스킬이 호스트에 맞게 `libgen-mcp` 설치·설정을 안내합니다(또는 바로 로컬 파일 변환으로).
- **네트워크 없는 코어 & 임시 합성:** 호스트 에이전트가 MCP `search`, `get_details`, `read`를 호출하고, 챕터를 합성한 뒤 원문 조각은 버립니다. `book_to_skill/`은 외부 네트워크 요청을 하지 않고 `full_text.txt`도 쓰지 않습니다([docs/architecture.md](docs/architecture.md), [references/search-and-read.md](references/search-and-read.md)).
- **설정 가능한 정책(`BOOK_TO_SKILL_REMOTE_POLICY`):** 제공자 제한·허용(`enabled_providers`, `blocked_providers`), 읽기 전 명시적 확인 요구, 기본 비공개 게시.
- **접근·임시 캐시 안내:** 읽기 전에 확인하는 것은 **저작권자 허가와 같지 않습니다**. MCP `read`는 MCP 서버에 원본을 임시 캐시하고 읽은 텍스트를 모델로 보낼 수 있습니다. [저작권 & 공정 이용](#️-저작권--공정-이용)과 [SECURITY.md](SECURITY.md)를 보세요.

---

## 📥 설치

```bash
# 어느 호스트든 한 줄 — 크로스 에이전트 스킬 CLI:
npx skills add pyojeonglim/book-to-skill-ko

# 또는 직접 클론 — 스킬 폴더에 넣으면 /book-to-skill 등록:
git clone https://github.com/pyojeonglim/book-to-skill-ko.git ~/.claude/skills/book-to-skill
# (Copilot CLI: ~/.copilot/skills/ · Amp/크로스 에이전트: ~/.agents/skills/)
# (Hermes Agent: ${HERMES_HOME:-$HOME/.hermes}/skills/<category>/)
# (OpenClaw: ${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/skills/; ~/.agents/skills/는 기본 상태일 때만)
# (OpenCode: ~/.agents/skills/ — ~/.config/opencode/skills/도 읽음)
```

> 원본 저장소를 쓰려면 `npx skills add virgiliojr94/book-to-skill`를 쓰면 됩니다.

📥 **모든 호스트, 선택 추출기, 독립 CLI → [docs/install.md](docs/install.md)** (영문)

---

## 🖥️ 비주얼 인터페이스 (Book-to-Skill Studio)

터미널보다 브라우저가 편하신가요? **Book-to-Skill Studio**는 [`ui/`](ui/README.md)에 있는 선택형 로컬 웹 인터페이스입니다. 책을 올리고, 추출기가 찾은 챕터를 확인하고, 에이전트(Claude Code, Codex, Gemini CLI)와 모델을 고르고, 변환을 실시간으로 지켜봅니다. CLI와 같은 공식 흐름을 실행하고, 형식·보안·충실도 검사를 통과한 스킬만 라이브러리에 들어갑니다.

```bash
cd ui
docker compose up --build -d
docker compose logs book-to-skill-ui | grep token   # 출력된 http://127.0.0.1:8090/#token=... 주소를 엽니다
```

내 PC(127.0.0.1)에서 내 에이전트 로그인으로 돕니다. 웹 앱 채팅에서 대신 실행해 줄 수는 없으니 터미널에서 실행하세요. 자세한 내용과 Docker 없이 쓰는 방법: [ui/README.md](ui/README.md) (영문)

---

## ❓ FAQ

흔한 질문 — "PDF를 그냥 덤프하면 안 되나?", 비용, 프라이버시, 책 아닌 입력, 여러 파일로 된 책.

❓ **답변 → [docs/faq.md](docs/faq.md)** (영문)

---

<details>
<summary>🔧 <strong>요구 사항</strong></summary>


추출기는 형식별로 도구를 순서대로 시도하고 처음 쓸 수 있는 것을 씁니다. 아무것도 설치돼 있지 않으면 실행할 명령을 알려 줍니다. 평문, Markdown, reStructuredText, AsciiDoc은 추가 의존성이 없습니다.

> **한 방에 설정 점검:** `python3 scripts/extract.py --check`는 모든 형식에 대해 설치된 추출기와 빠진 것을 설치할 정확한 명령을 출력합니다 — 파일이 필요 없습니다.

**PDF — 책 종류에 따라 고르기:**

| 책 종류 | 도구 | 설치 | 속도 |
|-----------|------|---------|-------|
| 텍스트 위주(산문, 표 적음) | `pdftotext` (poppler) | `sudo apt install poppler-utils` | ⚡ 즉시 |
| 텍스트 위주 대체 | `pypdf` | `pip3 install pypdf` | ⚡ 즉시 |
| 텍스트 위주 대체 | `pdfminer.six` | `pip3 install pdfminer.six` | ⚡ 즉시 |
| **기술서(코드, 표, 수식)** | **`docling`** | `pip3 install docling` | ~1.5초/쪽 |

> 추출을 시작하기 전에 책이 **기술서**인지 **텍스트 위주**인지 물어보고 알맞은 도구를 자동으로 고릅니다. Docling은 Markdown 표와 코드 블록을 보존하고, pdftotext는 산문만 있는 책에서 더 빠릅니다.

> **스캔 PDF는 먼저 OCR이 필요합니다.** 텍스트 레이어가 없이 페이지 이미지만 있는 PDF(사진 촬영·스캔한 책)는 이 도구들이 꺼낼 것이 없습니다. 추출기는 첫 몇 쪽을 확인하고 바로 설명과 함께 멈춥니다 — 책 전체를 처리해 빈 스킬을 만들지 않습니다. 직접 OCR한 뒤 그 결과를 변환하세요:
>
> ```bash
> ocrmypdf input.pdf output.pdf
> ```

**EPUB:**

| 도구 | 설치 | 품질 |
|------|---------|---------|
| `ebooklib` + `beautifulsoup4` | `pip3 install ebooklib beautifulsoup4` | ⭐⭐⭐ 최상 |
| 표준 라이브러리 `zipfile` | 내장 — 설치 불필요 | ⭐⭐ 항상 사용 가능 |

**다른 형식:**

| 형식 | 도구 | 설치 |
|--------|------|---------|
| DOCX | `python-docx` (대체: 표준 ZIP/XML) | `pip3 install python-docx` |
| HTML | `beautifulsoup4` (대체: 표준 `html.parser`) | `pip3 install beautifulsoup4` |
| RTF | `striprtf` (대체: 정규식) | `pip3 install striprtf` |
| MOBI / AZW / AZW3 | Calibre `ebook-convert` (외부 앱, pip 아님) | https://calibre-ebook.com/download |
| TXT / Markdown / reStructuredText / AsciiDoc | 내장 | — |

---


</details>

<details>
<summary>📁 <strong>저장소 구조</strong></summary>


```
book-to-skill/
├── SKILL.md                  # 스킬 정의 + 0~6단계 (입력, 추출, 비용 추정, 목적지)
├── GENERATION.md             # 7~11단계 + 업데이트/접어 넣기 워크플로 + 품질 규칙 — 필요할 때 로드
├── references/
│   └── search-and-read.md    # 늦게 로드하는 모드 2 MCP Search & Read 프로토콜 + 설정
├── scripts/
│   └── extract.py            # 얇은 CLI 진입점 셸
├── book_to_skill/            # 네트워크 없는 Python 패키지
│   ├── config.py             # 확장자, 경로, 의존성 상수
│   ├── dependencies.py       # 선택 의존성 점검 + --check
│   ├── sanitize.py           # 제로폭/양방향 문자 프롬프트 인젝션 정화 + 강희 라디칼 변환
│   ├── utils.py              # CLI 파싱, 다중 소스 해석, 챕터/목차 감지
│   ├── parsers/              # 형식별 파서 (pdf, epub, docx, html, rtf, calibre, text)
│   └── remote/               # 오프라인 MCP 탐색, 정책, 리더 상태, 체크포인트, 커버리지
├── tools/
│   ├── discovery_tax.py      # 토큰 비용 vs 컨텍스트 덤프 / 탐색 루프 측정
│   ├── scan_generated_skill.py # 생성된 스킬용 프롬프트 인젝션·안전 스캐너
│   ├── validate_skill.py     # 6개 호스트 관점에서 생성 SKILL.md 검증
│   └── ground_check.py       # 충실도 게이트: 주장이 해당 챕터에 있는지 + 개수가 목록과 맞는지 (9.5b단계)
├── tests/                    # pytest 테스트 1,247개 (f5b0c05에서 통과; 파서, 보안, 오프라인 목 MCP E2E)
├── docs/
│   ├── performance.md        # 토큰 수(측정) vs 추정, 탐색 비용, 비용 계산
│   └── architecture.md       # 파이프라인 + 컴포넌트 지도
├── CHANGELOG.md              # 릴리스 이력 (semver)
├── CONTRIBUTING.md           # 개발 설정, PR 규칙, 릴리스 절차
├── SECURITY.md               # 보안 경계 & 취약점 신고
└── README.md                 # 이 파일
```

---


</details>

---

## ⚖️ 저작권 & 공정 이용

book-to-skill은 **책 내용을 담고 있지 않습니다** — 한 쪽도 없습니다. 이미 소유한 파일에 가리키거나(또는 직접 설정한 MCP 제공자를 통해 조회하는) 변환기일 뿐입니다.

- **처리는 로컬(파일)이고 임시적(Search & Read)입니다.** 로컬 추출·분석은 내 PC에서 돌고 파일을 업로드하지 않습니다. Search & Read에서도 `book_to_skill/`은 네트워크를 전혀 호출하지 않고 영구 `full_text.txt`를 쓰지 않습니다. 호스트 에이전트가 설정한 MCP 서버를 호출(`read`)하면, 그 제공자의 데이터 약관에 따라 서버에 파일 전체가 임시 캐시되고 읽은 조각이 내 모델로 전달될 수 있습니다.
- **내가 산 사본을 쓰고 접근 권한에 대한 책임은 나에게 있습니다.** 구매한 책, 회사가 소유한 문서, 읽을 권리가 있는 논문을 가져오세요. Search & Read에서 읽기 전에 확인하는 것은 진행 동의를 기록하는 것이지 **저작권자 허가와 같지 않습니다**.
- **결과물은 내 노트입니다.** 생성된 스킬은 구조화·합성된 파생물 — 프레임워크 이름, 정의, 핵심 요점 — 이지 원문의 복제가 아닙니다. 스킬은 원문 구절을 절대 복사하지 않습니다(품질 규칙 #7 참고). 손으로 쓴 공부 노트처럼 생각하세요: 내 것이고, 개인용입니다.
- **재배포하지 마세요.** 저작권이 있는 책으로 만든 스킬을 게시·공유하면 권리자의 권리를 침해할 수 있습니다. 제3자 책의 스킬은 비공개로 두세요(Search & Read는 기본 `--private`). 사내 문서, 내가 쓴 글, 공개 라이선스 자료는 그 라이선스 범위 안에서 공유해도 됩니다.

애매하면 원본 문서의 라이선스나 약관을 따르세요. 이 프로젝트는 도구이고, 어떻게 쓰는지는 사용자의 몫입니다.

---

## 💖 스폰서

<img align="right" width="150" src="docs/assets/booklin-celebrating.png" alt="축하하는 Booklin">

`book-to-skill`은 무료이고 MIT 라이선스이며, 개인 시간에 독립적으로 유지보수됩니다. 7개 에이전트 호스트에서 꾸준히 동작하게 하려면 꾸준한 엔지니어링이 듭니다:

- 커뮤니티 PR을 실제 회귀 사례에 대고 하나씩 검토·검증
- Python 3.9~3.13, Linux/Windows, 파서 대체 경로 전반에서 **자동 테스트 1,247개 유지**(`f5b0c05` 기준 통과, 26개 건너뜀)
- 보안 강화 & 새 기능(프롬프트 인젝션 정화, DOCX/EPUB 가드, v2.0 MCP Search & Read)
- 다국어 챕터 지원 & 문서화

`book-to-skill`이 엔지니어링 시간, 공부 시간, 모델 토큰을 아껴 준다면 — 또는 팀에서 사내로 쓴다면 — 유지보수와 다음 릴리스를 후원해 주세요:

> **💖 [GitHub에서 후원 → github.com/sponsors/virgiliojr94](https://github.com/sponsors/virgiliojr94)**

- **등급:** Gold($100+/월) · Silver($50–99/월) · Bronze($15–49/월) · Backers($5–14/월 또는 1회)
- **표시:** 후원자는 [BACKERS.md](BACKERS.md)에 소개됩니다(Gold/Silver/Bronze 링크·로고, 요청 시 익명).

현재 후원자들([Gui Santos](https://github.com/guiofsaints)와 서포터들)에게 감사드립니다. 열린, 프라이버시 우선 도구가 계속 살아 있게 도와주고 있습니다. ✨

## 라이선스

MIT — 이 저장소의 변환기(코드 + 스킬 정의)에 적용되며, 함께 처리하는 책이나 문서에는 **적용되지 않습니다**.
