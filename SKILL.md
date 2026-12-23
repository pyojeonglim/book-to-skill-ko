---
name: book-to-skill
description: "Converts books and documents into structured agent skills from local files (PDF, EPUB, DOCX, HTML, Markdown, TXT, RTF, MOBI/AZW) or remote MCP book search (`/book-to-skill search <query>`), extracting frameworks, mental models, principles, techniques, and anti-patterns. Use via GitHub Copilot CLI, Amp, Claude Code, Hermes Agent, OpenCode, or OpenClaw to study a document or apply an author's frameworks. | 한국어: 책과 문서(PDF·EPUB·DOCX·HTML·Markdown·TXT·RTF·MOBI/AZW) 또는 원격 MCP 도서 검색(`/book-to-skill search <query>`)으로 구조화된 에이전트 스킬을 만듭니다. 프레임워크·사고 모델·원칙·기법·안티패턴을 추출하며, GitHub Copilot CLI·Amp·Claude Code·Hermes Agent·OpenCode·OpenClaw에서 문서를 공부하거나 저자의 프레임워크를 적용할 때 사용합니다."
---

<!--
크로스 에이전트 메모 (참고용 — 호스트 에이전트는 무시합니다):
  - 호환 스킬 루트: GitHub Copilot CLI (~/.copilot/skills, ~/.agents/skills,
    .github/skills, .claude/skills, .agents/skills), Amp (.agents/skills,
    ~/.config/agents/skills, ~/.config/amp/skills), Claude Code (~/.claude/skills),
    Hermes Agent ($HERMES_HOME/skills, .hermes/skills, .agents/skills),
    OpenClaw (${OPENCLAW_STATE_DIR:-~/.openclaw}/skills, .agents/skills, skills/;
    ~/.agents/skills는 기본 상태일 때만).
    OpenCode (~/.config/opencode/skills, ~/.claude/skills, .opencode/skills,
    ~/.agents/skills, .agents/skills).
  - `allowed-tools`는 에이전트 중립을 위해 의도적으로 넣지 않았습니다: Copilot CLI는
    `shell`/MCP 서버 이름을, Claude는 `Bash`/`Read`/`Write`/`Glob`/`Grep`을, Amp는
    `shell_command`를 씁니다. 이 스킬은 셸(extract.py 실행)과 파일 읽기/쓰기가 필요하며,
    각 호스트가 처음 사용할 때 권한을 묻습니다.
  - 인자 힌트: <path-to-document-folder-or-glob>... [skill-name-slug] | search <query>
  - 이 파일은 한국어판입니다. 원문은 같은 폴더의 `SKILL.en.md`에 있습니다.
-->

# Book-to-Skill 변환기

쓴 지식을 구조로 추출해 실행 가능한 에이전트 스킬로 바꿉니다 — 요약문을 만드는 게 아니라.

## 철학

책에는 수년에 걸쳐 다듬어진 전문성이 결정체처럼 담겨 있습니다: 프레임워크, 원칙, 기법. 이 스킬은 그 지식을 GitHub Copilot CLI, Amp, Claude Code, Hermes Agent, OpenCode, OpenClaw 등 호환 에이전트가 반복해서 활용할 수 있는 형식으로 꺼냅니다.
**구조를 추출하고, 요약하지 않습니다.** 스킬은 독후감이 아닙니다. 도구 상자입니다:
- 이름 붙은 프레임워크 (적용 지점이 분명한 사고 모델)
- 실행 가능한 원칙 (결정을 이끄는 규칙)
- 기법 (단계별 방법)
- 안티패턴 (피할 것과 그 이유)
- 목소리 보정 (저자가 생각하고 말하는 방식)

**저자의 정밀함을 보존합니다.** 프레임워크에 특정 이름이 붙은 데에는 이유가 있습니다. "5 Whys"는 "왜를 여러 번 물어보기"와 맞바꿀 수 없습니다. 정확한 표현을 담습니다.

**깊이를 알맞게 씁니다.** 단순한 책 → 단순한 스킬. 프레임워크가 10개 넘는 복잡한 책 → 참조 파일과 필요할 때 불러오는 챕터가 있는 스킬.

---

## 동작 모드

로컬 경로(입력 모드 1, 기본 — MCP 불필요)와 원격 검색(입력 모드 2, MCP 보조)이 있습니다. 사용자 요청에 따라 라우팅합니다:

### 1. 전체 변환 (기본)
**트리거:** 사용자가 특별한 지시 없이 문서·디렉터리·글롭 경로를 하나 이상 준 경우
**동작:** 아래 모든 단계 실행 (0~9단계)
**결과:** SKILL.md, chapters/, glossary, patterns, cheatsheet를 갖춘 완성 스킬

### 2. 분석만
**트리거:** 사용자가 "분석해 줘", "추출만 해 줘", "생성 전에 검토하고 싶어"라고 한 경우
**동작:** 0~3단계를 실행한 뒤 구조화된 추출 보고서(찾은 프레임워크, 원칙, 기법)를 냅니다. 중단 — 스킬 파일을 생성하지 **마세요**.
**결과:** 사용자 검토용 분석 보고서

### 3. 이전 분석에서 생성
**트리거:** 분석 메모가 이미 있거나 앞서 분석만 실행한 경우
**동작:** 0~3단계를 건너뛰고 제공된 분석을 입력으로 4~9단계를 실행
**결과:** 제공된 분석으로 만든 스킬 파일

### 4. 업데이트 / 접어 넣기 (기존 스킬)
**트리거:** 사용자가 새 소스 경로를 주며 기존 스킬을 업데이트하겠다고 한 경우(기존 스킬 폴더를 가리키거나, `SKILLS_HOME`에 이미 있는 스킬 슬러그를 주거나, 명시적으로 업데이트를 요청).
**동작:** 0단계(범위 밖 검사), 1단계(입력 검증), 1.5단계(책 유형 식별), 2단계(새 파일 추출)를 실행합니다. 그다음 5단계(기존 스킬 경로 식별·감지)로 건너뛰어 **업데이트 / 접어 넣기 워크플로**로 새 내용을 기존 스킬 파일에 합칩니다.
**결과:** 새로 고친 챕터 요약과 병합된 인덱스·용어집이 들어간 업데이트된 스킬

### 5. 검색 & 읽기 (입력 모드 2 — MCP)
**트리거:** `/book-to-skill search <query>` (또는 MCP 제공자가 있을 때 원격에서 책을 찾아 달라고 한 경우)
**동작:** 0단계에서 MCP 사용 가능 여부를 확인한 뒤, 모드 2 Search & Read가 촉발됐을 때만 `references/search-and-read.md`를 읽고 점진적 MCP 워크플로(MCP 탐색, 확인, 챕터별 점진 합성, 8~11단계)를 따릅니다.
**결과:** 원본 책 파일 전체를 저장하지 않고 같은 스킬 레이아웃(`SKILL.md`, `chapters/`, `glossary.md`, `patterns.md`, `cheatsheet.md`)을 만듭니다.

---

## 스킬 위치

이 변환기는 여러 스킬 시스템에서 돌 수 있습니다. 이 변환기의 도우미 스크립트를 찾거나 생성된 책 스킬을 쓸 때는 아래 위치를 순서대로 선호합니다:

1. GitHub Copilot CLI 개인 스킬: `~/.copilot/skills/`
2. 크로스 에이전트 개인 스킬 (Copilot, Amp, Codex; 기본 상태의 OpenClaw): `~/.agents/skills/`
3. Claude Code 개인 스킬: `~/.claude/skills/`
4. 프로젝트 로컬 Copilot 스킬: `.github/skills/`
5. 프로젝트 로컬 Claude 스킬: `.claude/skills/`
6. 프로젝트 로컬 Amp / Copilot / OpenClaw 스킬: `.agents/skills/`
7. Amp 전역 스킬: `~/.config/agents/skills/`
8. Amp 레거시 전역 스킬: `~/.config/amp/skills/`
9. Hermes Agent 개인 스킬: `$HERMES_HOME/skills/` (기본값 `~/.hermes/skills/`)
10. Hermes Agent 프로젝트 스킬: `.hermes/skills/` 또는 `.agents/skills/`
11. OpenClaw 개인 스킬: `${OPENCLAW_STATE_DIR:-~/.openclaw}/skills/` (활성 상태; `~/.agents/skills/`는 기본 상태일 때만 공유)
12. OpenClaw 프로젝트 스킬: `.agents/skills/` 또는 `skills/`
11. OpenCode 개인 스킬: `~/.config/opencode/skills/` 또는 `~/.agents/skills/`
12. OpenCode 프로젝트 스킬: `.opencode/skills/` 또는 `.agents/skills/`

**생성된** 책 스킬은 사용자 레벨 크로스 에이전트 루트 `~/.agents/skills/`를 선호합니다 — 물리적 사본 하나로 크로스 에이전트 호스트들과 기본 상태의 OpenClaw가 함께 씁니다. Copilot CLI와 Amp는 기본으로 찾아 읽고, Claude Code는 `~/.claude/skills/<skill_name>`에서 심링크가 필요합니다(10단계에서 생성, 규칙은 5단계 참고). 호스트 전용 루트나 프로젝트 로컬 루트는 사용자가 명시적으로 요청할 때만 고르세요. `BOOK_TO_SKILL_SCOPE=project` 또는 `personal`로 자동화에서 명시할 수 있습니다. 두 스코프가 모두 가능하다는 이유만으로 스코프를 꼭 묻지는 마세요.

---

## 0단계 — 범위 밖 검사

인자가 없거나 `help`이면 두 경로를 깔끔하게 제시하고(사용자에게 보이는 답에서는 "모드 1/모드 2" 같은 내부 라벨을 피하세요) 무엇을 변환할지 묻습니다:
> "어떻게 시작할지 고르세요:
> 1. **로컬 책 또는 폴더** *(바로 가능 — PDF, EPUB, DOCX, TXT, MD, HTML, RTF, MOBI/AZW)*: `/book-to-skill ~/books/pro-git.pdf`
> 2. **MCP로 검색 & 읽기** *(상태: `<connected: provider | not configured — run search to set up or query>`)*: `/book-to-skill search "Pro Git"`
>
> 파일 경로, 검색어, 또는 Search & Read 설정을 위한 `install mcp` 중 하나로 답해 주세요."

워크플로 전체에서:
- **모드 2(Search & Read) 라우팅:** `search`(쿼리 유무 무관), `install mcp`, 또는 로컬 경로 없는 원격 도서 조회가 요청되면, 호스트 에이전트의 도구 목록에 MCP 도서 제공자(`libgen-mcp` 또는 도서 검색·읽기 도구를 노출하는 설정된 제공자)가 있는지 확인합니다:
  - **MCP를 쓸 수 없음(또는 `install mcp` 요청):** 빈 에러만 내고 멈추지 마세요. Search & Read에는 도서 MCP 서버(`libgen-mcp` 등)가 필요하다고 설명하고 두 가지 선택지를 제시합니다: *(1)* **지금 `libgen-mcp` 설정** — 명시적 확인을 구하고, 확인되면 `references/search-and-read.md`의 `## Setup` 절을 읽어 활성 호스트에 안전하게 설치·등록합니다(기존 MCP 서버를 덮어쓰거나 동의 없이 진행하지 않음). 또는 *(2)* **로컬 파일을 지금 변환** (모드 1: `/book-to-skill ~/books/pro-git.pdf`).
  - **MCP 사용 가능, 쿼리 없음:** `"어떤 책·저자·ISBN·DOI를 검색할까요? (예: Pro Git 또는 Think Python)"`라고 묻습니다 — 그냥 `/book-to-skill search`만 입력한 것을 오류로 처리하지 마세요.
  - **MCP 사용 가능, 쿼리 있음:** 모드 2 Search & Read가 촉발됐을 때만 `references/search-and-read.md`를 읽고 로컬 1~3단계 대신 그걸 따릅니다.
- **목적지 루트를 먼저 정합니다.** 기존 스킬을 찾기 전에 이번 실행이 어디에 쓸지 — 사용자 호스트의 개인 루트 또는 프로젝트 로컬 루트 — 5단계 표와 선택 규칙에 따라 정합니다. 프로젝트 로컬 요청은 프로젝트 로컬 루트를 쓰고 개인 루트는 절대 쓰지 않습니다. 아래에서 "확정된 루트"는 그 목적지를 뜻합니다.
- 입력 경로와 선택적 스킬 슬러그를 확인합니다.
- 마지막 인자가 존재하거나 파일과 일치하는 파일·폴더·글롭이 아니면서 스킬 슬러그처럼 보이면(예: 소문자 하이픈, 영숫자) `SKILL_NAME`으로 취급합니다.
- 나머지 인자는 모두 `INPUT_PATHS` 목록으로 취급합니다.
- 입력 경로가 기존 스킬 디렉터리(`SKILL.md`와 `chapters/` 하위 폴더가 있음)이거나 `SKILL_NAME`이 확정된 루트의 기존 스킬 슬러그와 같으면 이번 실행을 **업데이트/접어 넣기**(모드 4)로 표시합니다.
- **재실행 가드.** 전체 변환의 추출을 시작하기 전에 5단계 이름 규칙의 후보 슬러그 — 저자-개념 형식, 제목 형식, 주어진 `SKILL_NAME` — 를 만들어 확정된 루트에 이미 있는지 확인합니다. 있으면 멈추고 사용자에게 묻습니다: "`<skill-name>`이(가) 이미 있습니다. 선택하세요: (1) 업데이트/접어 넣기(모드 4), (2) 기존 스킬이 완전한지 확인하고 종료, (3) 전체 재생성 강제." 사용자가 고르기 전에는 다시 추출하지 않습니다. 중단된 실행(네트워크 끊김, 대화 재생·계속) 후 컨텍스트를 복구할 때는, 그 실행이 보고한 추출 작업 디렉터리(출력의 `Workdir ->` 또는 `BOOK_SKILL_WORKDIR`에 지정한 경로)를 **그것이 아직 온전하고 현재 입력·옵션과 여전히 일치할 때만** 재사용합니다 — 디렉터리가 있고, `metadata.json`을 읽을 수 있으며, 그 안의 `sources`가 지금 변환하는 파일과 파일명 **및 내용 지문**까지 일대일로 일치하고(추출기는 `metadata.json`에 소스별 `sha256`을 기록합니다. 지금 각 파일에서 지문을 다시 계산해 정확히 같은지 확인하세요 — `book_to_skill/utils.py`의 `reuse_is_safe()`가 이 검사의 실행 가능한 형태입니다), 기록된 `extraction_mode`가 이번 실행의 모드일 때만(2단계의 "추출이 요청한 문서가 맞는지 확인" 규칙). 디렉터리가 없거나(임시 정리), `metadata.json`이 사라졌거나, 소스가 더 이상 일치하지 않거나(다른 파일명, 바뀐 내용 지문), 기록된 메타데이터에 소스의 `sha256`이 없거나(지문 이전에 기록돼 신선도를 확인할 수 없음), 모드가 다르면 그렇게 말하고 이어서 하지 말고 새로 추출합니다. 망설여지면 버리거나 재개하기 전에 사용자에게 묻습니다.

---

## 1단계 — 입력 검증

`INPUT_PATHS` 가운데 지원되는 파일·디렉터리·글롭 패턴이 하나 이상 있는지 확인합니다.
디렉터리와 글롭은 펼쳐서 지원 파일(`.pdf`, `.epub`, `.docx`, `.txt`, `.md`, `.markdown`, `.rst`, `.adoc`, `.html`, `.htm`, `.rtf`, `.mobi`, `.azw`, `.azw3`)을 찾습니다.

지원 파일이 없으면 명확한 오류 메시지와 함께 멈춥니다.

---

## 1.5단계 — 콘텐츠 유형 식별

추출 전에 사용자에게 묻습니다:

> "이 소스에는 어떤 종류의 내용이 있나요? 알맞은 추출 방법을 고르는 데 도움이 됩니다.
>
> 1. **기술서(Technical)** — 코드 블록, 표, 수식, 다이어그램이 있음 (예: 프로그래밍 책, 학술 논문, 아키텍처 가이드)
> 2. **텍스트 위주(Text-heavy)** — 대부분 산문, 표/코드가 거의 없음 (예: 경영, 생산성, 내러티브 논픽션)
> 3. **잘 모르겠음** — 빠른 방법을 쓰고 품질이 제한적이면 알려 드림"

답을 `BOOK_TYPE`으로 저장합니다:
- 선택 1 → `BOOK_TYPE=technical`
- 선택 2 → `BOOK_TYPE=text`
- 선택 3 → `BOOK_TYPE=text`

**`BOOK_TYPE=technical`이면** 진행 전에 사용자에게 알립니다:
> "📐 기술서 모드를 선택했습니다 — PDF는 레이아웃을 고려하는 Docling 추출을 시도합니다. EPUB과 다른 형식은 기존 텍스트 추출기를 쓰므로 코드·표·수식의 구조가 사라질 수 있습니다. 실제 추출 경로는 metadata.json의 각 소스 `extraction_method`와 `fallback_reason`을 확인하세요."

**`BOOK_TYPE=text`이면** 알립니다:
> "📄 텍스트 모드를 선택했습니다 — 파일 형식마다 가장 빠른 알맞은 추출기를 씁니다. 평문/Markdown/HTML은 보통 몇 초면 되고, PDF는 쓸 수 있으면 pdftotext를 씁니다."

---

## 2단계 — 소스 문서에서 텍스트 추출

입력 경로를 넘겨 추출 스크립트를 실행합니다:

```bash
SCRIPT_PATH=""
HERMES_HOME_RESOLVED="${HERMES_HOME:-$HOME/.hermes}"
OPENCLAW_STATE_DIR_RESOLVED="${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || true)"
HERMES_PROJECT_TRUSTED=false
if [ -n "$PROJECT_ROOT" ] && [ "${HERMES_AGENT:-}" = true ] && \
  command -v hermes >/dev/null 2>&1 && \
  command -v python3 >/dev/null 2>&1 && \
  hermes config get skills.trusted_project_dirs --json 2>/dev/null | PROJECT_ROOT="$PROJECT_ROOT" python3 -c 'import json, os, pathlib, sys; root=pathlib.Path(os.environ["PROJECT_ROOT"]).resolve(); sys.exit(not any(pathlib.Path(p).expanduser().resolve() == root for p in json.load(sys.stdin)))' 2>/dev/null
then
  HERMES_PROJECT_TRUSTED=true
fi

CANDIDATES=(
  "$HOME/.copilot/skills/book-to-skill/scripts/extract.py"
  "$HOME/.agents/skills/book-to-skill/scripts/extract.py"
  "$HOME/.claude/skills/book-to-skill/scripts/extract.py"
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills/book-to-skill/scripts/extract.py"
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/book-to-skill/scripts/extract.py
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/*/book-to-skill/scripts/extract.py
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/*/*/book-to-skill/scripts/extract.py
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/*/*/*/book-to-skill/scripts/extract.py
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/*/*/*/*/book-to-skill/scripts/extract.py
  "${OPENCLAW_STATE_DIR_RESOLVED}/skills"/*/*/*/*/*/*/book-to-skill/scripts/extract.py
  "$HOME/.config/opencode/skills/book-to-skill/scripts/extract.py"
  "$HERMES_HOME_RESOLVED/skills/book-to-skill/scripts/extract.py"
  "$HERMES_HOME_RESOLVED"/skills/*/book-to-skill/scripts/extract.py
)
if [ "${HERMES_AGENT:-}" != true ]; then
  # Project-local roots are resolved against the git worktree, not the current
  # directory: an agent can be invoked from anywhere inside the project (e.g.
  # `src/nested`) and these roots still have to be found — that is how OpenCode
  # and the other hosts discover project skills. The CWD-relative forms are kept
  # so the probe also works outside a git repository.
  if [ -n "$PROJECT_ROOT" ]; then
    CANDIDATES+=(
      "$PROJECT_ROOT/.github/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.claude/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.agents/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/.opencode/skills/book-to-skill/scripts/extract.py"
    )
  fi
  CANDIDATES+=(
    ".github/skills/book-to-skill/scripts/extract.py"
    ".claude/skills/book-to-skill/scripts/extract.py"
    ".agents/skills/book-to-skill/scripts/extract.py"
    "skills/book-to-skill/scripts/extract.py"
    "skills"/*/book-to-skill/scripts/extract.py
    "skills"/*/*/book-to-skill/scripts/extract.py
    "skills"/*/*/*/book-to-skill/scripts/extract.py
    "skills"/*/*/*/*/book-to-skill/scripts/extract.py
    "skills"/*/*/*/*/*/book-to-skill/scripts/extract.py
    "skills"/*/*/*/*/*/*/book-to-skill/scripts/extract.py
    ".opencode/skills/book-to-skill/scripts/extract.py"
  )
  if [ -n "$PROJECT_ROOT" ]; then
    CANDIDATES+=(
      "$PROJECT_ROOT/skills/book-to-skill/scripts/extract.py"
      "$PROJECT_ROOT/skills"/*/book-to-skill/scripts/extract.py
      "$PROJECT_ROOT/skills"/*/*/book-to-skill/scripts/extract.py
      "$PROJECT_ROOT/skills"/*/*/*/book-to-skill/scripts/extract.py
      "$PROJECT_ROOT/skills"/*/*/*/*/book-to-skill/scripts/extract.py
      "$PROJECT_ROOT/skills"/*/*/*/*/*/book-to-skill/scripts/extract.py
      "$PROJECT_ROOT/skills"/*/*/*/*/*/*/book-to-skill/scripts/extract.py
    )
  fi
fi
CANDIDATES+=(
  "$HOME/.config/agents/skills/book-to-skill/scripts/extract.py"
  "$HOME/.config/amp/skills/book-to-skill/scripts/extract.py"
)
if [ "$HERMES_PROJECT_TRUSTED" = true ]; then
  CANDIDATES=(
    "$PROJECT_ROOT/.hermes/skills/book-to-skill/scripts/extract.py"
    "$PROJECT_ROOT/.hermes/skills"/*/book-to-skill/scripts/extract.py
    "$PROJECT_ROOT/.agents/skills/book-to-skill/scripts/extract.py"
    "$PROJECT_ROOT/.agents/skills"/*/book-to-skill/scripts/extract.py
    "${CANDIDATES[@]}"
  )
fi
for candidate in "${CANDIDATES[@]}"
do
  if [ -f "$candidate" ]; then
    SCRIPT_PATH="$candidate"
    break
  fi
done

if [ -z "$SCRIPT_PATH" ]; then
  echo "Could not find scripts/extract.py for book-to-skill" >&2
  exit 1
fi

PYTHON_BIN="${PYTHON_BIN:-python3}"
if ! command -v "$PYTHON_BIN" >/dev/null 2>&1; then
  PYTHON_BIN="python"
fi

"$PYTHON_BIN" "$SCRIPT_PATH" $INPUT_PATHS --mode <BOOK_TYPE> --install-missing ask
```

추출 전에 스크립트는 감지한 형식에 필요한 선택적 Python 패키지를 확인합니다. 더 나은 추출기가 없으면 쓸 수 있는 대체 수단을 보여 주며 사용자에게 묻습니다. 비대화형 세션은 설치 모드가 명시적으로 `yes`가 아니면 대체 수단을 기본으로 씁니다.

**팁 — 환경 사전 점검:** `"$PYTHON_BIN" "$SCRIPT_PATH" --check`를 실행하면 파일을 처리하지 않고도 형식별로 어떤 추출기가 설치됐는지, 빠진 것을 설치할 정확한 명령이 무엇인지 출력합니다. 사용자가 설정이나 품질 문제를 보고할 때 유용합니다.

이것은 **실행마다 새로 만드는** 작업 디렉터리 — 기본 `<tempdir>/book_skill_work-<pid>/`, 또는 `BOOK_SKILL_WORKDIR`에 지정한 바로 그 경로 — 를 만들고 다음을 담습니다:
- `full_text.txt` — 모든 소스에서 추출한 텍스트를 시각적으로 분명한 경계로 합친 것.
- `metadata.json` — 합친 크기, 단어 수, 쪽 수, 토큰 수, 버린 EPUB·PDF 이미지 수, 확정된 `workdir`, 처리한 개별 `sources`의 상세 목록.

실행이 끝나면 세 경로를 출력합니다(`Workdir ->`, `Text ->`, `Meta ->`). **고정 위치를 가정하지 말고 그 출력(또는 `metadata.json`의 `workdir` 필드)에서 경로를 가져오세요** — 디렉터리 이름이 실행마다 달라서 한 PC에서 동시에 추출해도 서로의 결과를 덮어쓰지 않습니다.

결과를 확인하려면 그 실행의 `metadata.json`을 읽습니다.

**무엇이든 생성하기 전에 추출이 요청한 문서가 맞는지 항상 확인합니다:** `metadata.json`의 `filename` / `source_file`, 또는 `full_text.txt` 첫 줄의 `SOURCE:` 헤더를 봅니다. 백그라운드 실행을 기다리는 중이라면 *그 실행의* 작업 디렉터리를 기다리세요 — 공유 경로를 폴링하면 다른 실행의 출력이 보일 수 있습니다.

---

## 2.5단계 — 사전 비용 추정

이번 실행의 `metadata.json`(추출 출력의 `Meta ->` 경로)을 읽고 **생성하기 전에** 사용자에게 추정치를 보여 줍니다:

```
📖 Sources detected: <total_sources> source(s)
<list each source filename and format from the sources metadata list>
<if images_dropped > 5: warn that N source images were not read>
📄 Combined Pages/Sections: ~<N> | Words: ~<N> | Total tokens: ~<N>K

💰 Estimated token cost (Full Conversion / Update):
   Input  (reading + prompts): ~<N>K tokens
   Output (skill files generated/updated):  ~<N>K tokens
   Total:                           ~<N>K tokens

   Cost: multiply the token counts above by your model's current
   input/output per-1M-token rates (prices and model names change often —
   do not hardcode them; quote today's rate and label it as an estimate).

   ⏱  Estimated time: ~<N> minutes

📁 Files to be generated/updated:
   SKILL.md + chapter files + glossary + patterns + cheatsheet

➡  Proceed with Full Conversion / Update? (or type "analyze only" to preview first)
```

**추정 방법:**
- 입력 토큰 ≈ metadata의 `estimated_tokens` × 1.3 (챕터마다 프롬프트 오버헤드)
- 출력 토큰 ≈ 챕터 수 × 챕터별 예산 + 4,000 (SKILL.md) + 4,500 (glossary + patterns + cheatsheet)
  - `BOOK_TYPE`별 챕터 예산 중간값 (DEPTH는 4단계에서 정해지며 더 올릴 수 있음): `text` ≈ 1,000, `technical` ≈ 1,800. 사용자가 참고용과 심화 학습 중 하나를 이미 밝혔으면 7단계 표의 해당 행을 쓰세요.
- 비용: 토큰 수를 보고하고 사용자가 쓰는 모델의 현재 100만 토큰당 입력/출력 요금을 곱합니다. 달러 숫자를 하드코딩하지 **마세요** — 모델 이름과 가격은 바뀝니다. 보여 주려면 추정치라고 표시하고 날짜를 붙이세요.

진행 전에 사용자 확인을 기다립니다. "분석만"이라고 하면 분석만 모드로 전환합니다.

---

## 2.6단계 — 큰 책(50k 토큰 초과)을 위한 REPL식 접근

Recursive Language Model(RLM) 패러다임에서 착안: `full_text.txt`를 한 번에 읽는 것이 아니라 질의 가능한 코퍼스로 다룹니다. 파일 전체를 컨텍스트에 넣으면 나중에 생성에 쓸 예산을 태웁니다.

약 50k 토큰이 넘는 책은 경계 없는 `Read(full_text.txt)`보다 프로그램식 탐침을 선호합니다:

```bash
# Size check before any Read
wc -w "$FULL_TEXT_PATH"

# Find chapter offsets without loading the whole file
grep -n -E "^\s*(Chapter|CHAPTER)\s+[0-9]+" "$FULL_TEXT_PATH" | head -40

# Pull only the chapter you need (lines start..end inclusive)
sed -n '<start>,<end>p' "$FULL_TEXT_PATH"

# Verify a framework is actually mentioned before claiming it in SKILL.md
grep -c -i "westrum\|dora" "$FULL_TEXT_PATH"

# Targeted Read with offset/limit avoids dumping the full file
# Read(file_path=full_text.txt, offset=<line>, limit=<lines>)
```

3단계(구조 분석), 7단계(챕터별 요약), 8단계(용어집/패턴 추출)에 이 접근을 씁니다. 50k 토큰 미만의 책은 한 번의 `Read`로 충분합니다.

왜 중요한가: 200쪽 책은 약 75k 토큰입니다. 챕터마다 한 번씩 다시 읽으면(28회) 입력 토큰이 약 2M 듭니다. grep + sed로 필요한 조각만 꺼내면 생성 비용이 원본이 아니라 출력에 비례하게 됩니다.

---

## 3단계 — 책 구조 분석

추출한 `full_text.txt`의 처음 8,000자를 읽어 다음을 파악합니다:
- 책 **제목**과 **저자**
- **챕터 구조** ("Chapter N", "PART I", 번호 붙은 제목, 목차 찾기)
- **핵심 주제**와 분야
- 대략적인 챕터 수

그다음 목차 절이 있으면 읽어 모든 챕터를 매핑합니다.

**모드가 "분석만"이면:** 지금 추출 보고서를 만들고 멈춥니다. 구조:
```
## Extraction Report — <Title>

### Author's Core Frameworks
- **<Framework Name>**: <what it is and when to apply>

### Key Principles
- <Principle>: <actionable rule>

### Techniques & Methods
- <Technique>: <step-by-step or how-to>

### Anti-patterns
- <What to avoid>: <why>

### Suggested Skill Name
`{author-lastname}-{core-concept}` — e.g. `cialdini-influence`

### Chapters Detected
| # | Title | Main Frameworks |
```

---

## 4단계 — 목적 묻기 (모드 4에서는 건너뜀)

생성 전에 사용자에게 묻습니다:

> "이 스킬이 무엇을 도와주면 좋겠나요? (하나 이상 선택)
> 1. 작업하면서 저자의 프레임워크 적용
> 2. 저자의 사고 모델로 생각하기
> 3. 특정 챕터와 개념 참고
> 4. 위 모두"

답을 바탕으로 SKILL.md Core 섹션에서 무엇을 강조할지 가중치를 둡니다.

**답에서 `DEPTH`를 정합니다 (추가 질문 없음):**
- 답이 **오직** 선택 3(참고) → `DEPTH=reference` — 가볍고 빠르게 찾아보는 챕터.
- 답에 선택 1, 2, 4가 포함 → `DEPTH=study` — 예시와 추론이 더 깊은 챕터.

`DEPTH`와 `BOOK_TYPE`이 함께 7단계의 챕터별 토큰 예산을 정합니다. "학습용 vs 참고용"을 따로 묻지 **마세요** — 여기서 추론합니다. (4단계를 건너뛰는 모드 4에서는 `DEPTH=study`가 기본입니다.)

---

## 5단계 — 스킬 이름 정하기

`SKILL_NAME`이 주어졌으면 그것을 스킬 슬러그로 씁니다.
아니면 두 가지를 제안해 사용자가 고르게 합니다:
- **저자-개념**: `{author-lastname}-{core-concept}` (예: `cialdini-influence`, `meadows-systems`)
- **제목**: 책 제목에서 만든 소문자 하이픈 (예: `designing-data-intensive-apps`)

책에 방법론적 정체성이 뚜렷하면 저자-개념 형식을 기본으로 합니다.

목적지 스킬 루트(`SKILLS_HOME`)를 고릅니다. 먼저 명시적 사용자 요청이나 `BOOK_TO_SKILL_SCOPE`에서 **스코프**를 정하고, 그다음 **호스트**를 확인합니다. 프로젝트 로컬/프로젝트 출력을 요청하면 프로젝트 로컬 행을, 개인/전역 출력을 요청하면 개인 행을 고릅니다. 둘 다 요청하지 않았으면 기존 개인 기본값(비-Hermes 호스트는 `~/.agents/skills`)을 유지합니다. 프로젝트 로컬 루트가 존재한다는 이유만으로 스코프를 꼭 묻지 마세요. 선택한 루트는 쓰기 전에 호스트 승인이 필요할 수 있습니다.

| 호스트 에이전트 | 개인 스킬 루트 | 프로젝트 로컬 루트 |
|---|---|---|
| **GitHub Copilot CLI** | `~/.agents/skills` (기본으로 찾음) | `.github/skills` → `.claude/skills` → `.agents/skills` |
| **Amp** | `~/.agents/skills` (기본으로 찾음) | `.agents/skills` |
| **OpenAI Codex** | `~/.agents/skills` (기본으로 찾음; 심링크를 따라감) | `.agents/skills` |
| **Hermes Agent** | `$HERMES_HOME/skills/<category>` (기본 `~/.hermes/skills/<category>`) | `.hermes/skills/<category>` → `.agents/skills` |
| **Claude Code** | `~/.agents/skills` + `~/.claude/skills/<skill_name>`에서 심링크 | `.claude/skills` |
| **OpenClaw** | `${OPENCLAW_STATE_DIR:-~/.openclaw}/skills` (활성 상태; `~/.agents/skills`는 기본 상태일 때만) | `.agents/skills` → `skills/` |

Hermes Agent는 자기 개인 루트를 따로 두는 유일한 호스트입니다. 개인 스킬을 카테고리별로 나누고 크로스 에이전트 루트를 스캔하지 않습니다. 활성 프로필의 `HERMES_HOME`을 쓰고 생성된 스킬 주제에 맞는 카테고리를 고르세요. 프로필 경로를 손으로 만들지 마세요. 사용자가 프로젝트 로컬 Hermes 루트를 고르면 생성 후 `hermes skills trust <project-root>`를 실행하고 `hermes skills list`로 찾아지는지 확인하세요. 프로젝트를 신뢰하기 전에는 프로젝트 스킬을 쓸 수 없습니다.

OpenClaw는 활성 상태 디렉터리의 `skills/` 루트(`${OPENCLAW_STATE_DIR:-~/.openclaw}/skills/`)를 씁니다. 공유 `~/.agents/skills` 호환 루트는 `OPENCLAW_STATE_DIR`가 없거나 기본 `~/.openclaw`일 때만 찾아집니다. 비기본 상태에서는 OpenClaw가 공유 루트 설치를 본다고 말하지 마세요. 생성 후 `openclaw skills list`로 확인하세요.
| **OpenCode** | `~/.agents/skills` (기본으로 찾음; `~/.config/opencode/skills`와 `~/.claude/skills`도 읽음) | `.opencode/skills` → `.agents/skills` → `.claude/skills` |

Hermes Agent는 자기 개인 루트를 따로 두는 유일한 호스트입니다. 개인 스킬을 카테고리별로 나누고 크로스 에이전트 루트를 스캔하지 않습니다. 활성 프로필의 `HERMES_HOME`을 쓰고 생성된 스킬 주제에 맞는 카테고리를 고르세요. 프로필 경로를 손으로 만들지 마세요. 사용자가 프로젝트 로컬 Hermes 루트를 고르면 생성 후 `hermes skills trust <project-root>`를 실행하고 `hermes skills list`로 찾아지는지 확인하세요. 프로젝트를 신뢰하기 전에는 프로젝트 스킬을 쓸 수 없습니다.

OpenCode는 크로스 에이전트 `~/.agents/skills` 루트를 기본으로 스캔하므로 위의 생성 스킬 기본값이 이미 OpenCode를 위한 것입니다 — 심링크도 신뢰 단계도 필요 없습니다. 자체 관리 루트 `~/.config/opencode/skills`와 Claude 호환 루트 `~/.claude/skills`도 읽습니다. OpenCode 관리 루트는 사용자가 요청할 때만 쓰세요. 프로젝트 스킬은 작업 디렉터리에서 git 워크트리까지 거슬러 올라가며 찾으므로, 생성 후 스킬이 안 보이면 새 세션을 시작하세요. (`~/.cache/opencode/skills`는 `skills.urls`에서 내려받은 원격 스킬 캐시이지 작성용 루트가 아닙니다 — 생성한 스킬을 거기에 쓰지 마세요.)

선택 규칙:
1. 개인 설치: `SKILLS_HOME`을 `~/.agents/skills`로 정합니다(디렉터리가 없으면 만듦). 단, 남의 집 규칙을 지어내지 않기 위한 예외 하나: `~/.agents/skills`가 없고 **그리고** 호스트의 전용 루트에 이미 스킬이 있으면 전용 루트를 쓰고 보고서에 그 이유를 적습니다.
2. **Claude Code는 `~/.agents/skills`를 스캔하지 않습니다** — 생성이 끝나면 10단계에서 `ln -sfn "$HOME/.agents/skills/<skill_name>" "$HOME/.claude/skills/<skill_name>"`로 스킬을 연결합니다.
3. **Hermes Agent 개인 설치는 위 Hermes 행을 쓰고** 크로스 에이전트 루트를 쓰지 않으며 심링크도 없습니다.
4. 사용자가 호스트 전용 루트(`~/.copilot/skills`, `~/.claude/skills`, `~/.config/agents/skills`, `~/.config/amp/skills`)를 명시적으로 요청하면 그대로 따르고 심링크를 건너뜁니다.
5. 사용자가 프로젝트 로컬 출력을 명시적으로 요청했으면 호스트의 프로젝트 로컬 행을 씁니다.
6. 선택에 호스트를 알아야 하는데(프로젝트 로컬 출력, Hermes 개인 루트, OpenClaw 상태 루트, Claude Code 심링크) 호스트를 알 수 없으면 묻습니다: "어떤 에이전트에서 실행 중인가요 — OpenCode, OpenClaw, Hermes Agent, GitHub Copilot CLI, Amp, Codex, Claude Code?"
7. OpenClaw 개인 출력은 `${OPENCLAW_STATE_DIR:-$HOME/.openclaw}/skills`를 씁니다. 공유 `~/.agents/skills` 루트는 `OPENCLAW_STATE_DIR`가 없거나 기본 `$HOME/.openclaw`일 때만 유효한 OpenClaw 목적지입니다. 아니면 활성 상태 루트 또는 프로젝트/추가 디렉터리를 쓰세요.
8. 사용자가 OpenClaw 관리 개인 루트를 명시적으로 요청하면 활성 상태 루트를 쓰고 `openclaw skills list`로 확인하세요.

`SKILLS_HOME`을 선택한 루트로 정하고 `$SKILLS_HOME/<skill_name>/`이 이미 있는지 확인합니다. Claude Code에서는 `~/.claude/skills/<skill_name>`이 **심링크가 아닌 실제 디렉터리**로 있는지도 확인하세요 — 이전 설치가 거기 있을 수 있습니다. 있으면 계속하기 전에 이전을 제안합니다(디렉터리를 `~/.agents/skills/`로 옮기고 원래 경로를 심링크로 교체).
스킬이 이미 있으면 사용자에게 선택을 묻습니다:
1. **업데이트 / 접어 넣기** (모드 4) — 새 파일·내용을 기존 스킬 구성 요소에 합칩니다.
2. **덮어쓰기** — 스킬을 지우고 처음부터 다시 생성합니다.
3. **이름 바꾸기** — `-2`를 붙이거나 다른 슬러그를 씁니다.

사용자가 **업데이트 / 접어 넣기**를 고르면 곧바로 [GENERATION.md](GENERATION.md)의 **업데이트 / 접어 넣기 워크플로** 절로 갑니다(3, 4, 6, 7, 8, 9단계를 건너뜀). 모드 4는 2.5단계를 거치지 않으므로 그 파일을 지금 불러오세요.

---

## 6단계 — 스킬 디렉터리 구조 만들기

```bash
mkdir -p "$SKILLS_HOME/<skill_name>/chapters"
```

---

## 7단계 이후 — 생성, 게시, 업데이트/접어 넣기

챕터 생성, 보조 파일, SKILL.md 마스터 템플릿, 보안 스캔, 정리/보고, 선택적 GitHub 게시, 업데이트/접어 넣기 워크플로, 품질 규칙은 모두 **[GENERATION.md](GENERATION.md)** 에 있습니다 — 실제로 생성하기 직전까지만 필요합니다.

다음 중 먼저 일어나는 시점에 `GENERATION.md`을 불러옵니다:
- 2.5단계의 비용 추정이 확인("진행")됐을 때, 또는
- 모드 4(업데이트/접어 넣기)가 활성이고 5단계의 "곧바로 업데이트/접어 넣기 워크플로로" 분기에 도달했을 때 — 모드 4는 2.5단계를 건너뛰므로 이 경우 그 관문을 기다리지 마세요(위 5단계 참고).
- 모드 3(이전 분석에서 생성)이 활성이고 6단계에 도달했을 때 — 모드 3은 0~3단계와 2.5단계를 건너뛰므로 7단계 전에 불러옵니다.

그 전에 실행이 중단되면(잘못된 입력, 사용자 거절, 분석만 모드) `GENERATION.md`은 불러오지 않습니다.
