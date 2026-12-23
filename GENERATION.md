<!--
이 파일은 7단계 이후를 담습니다: 챕터 생성, 보조 파일, SKILL.md 마스터 템플릿,
보안 스캔, 정리/보고, 선택적 게시, 업데이트/접어 넣기 워크플로, 품질 규칙.
한국어판입니다 — 원문은 같은 폴더의 `GENERATION.en.md`에 있습니다.
출력 템플릿의 섹션 제목(## Core Idea 등)은 생성 스킬 검증 도구와 호환되도록
영문 그대로 둡니다.

다음 중 먼저 일어나는 시점에 이 파일을 불러옵니다:
  - 2.5단계의 비용 추정이 확인됐을 때 ("진행" — 전체 변환, 또는 모드 3의
    제공된 분석 경로로 4단계에 도달), 또는
  - 모드 4(업데이트/접어 넣기)가 활성이고 5단계의
    "곧바로 업데이트/접어 넣기 워크플로로" 분기에 도달했을 때 — 모드 4는
    2.5단계를 통째로 건너뛰므로 이 경우 그 관문을 기다리지 마세요.

그 전에는 이 파일의 어떤 내용도 필요하지 않습니다 — SKILL.md의 0~6단계가
입력 검증, 콘텐츠 유형 감지, 추출, 비용 추정, 목적지 설정을 이 파일 없이 다룹니다.
-->

## 7단계 — 챕터 요약 생성

**토큰 예산 규칙 — 중요 (적응형):**

챕터별 예산은 `BOOK_TYPE`과 `DEPTH`에 따라 달라집니다. 기술서 챕터는 코드와 표를 담을 공간이 필요하고, 학습 깊이는 예시와 추론을 담을 공간이 필요합니다. 이 표에서 예산을 고르세요:

| | `DEPTH=reference` | `DEPTH=study` |
|---|---|---|
| `BOOK_TYPE=text` | 800–1,200 토큰 | 1,000–1,800 토큰 |
| `BOOK_TYPE=technical` | 1,200–1,800 토큰 | 2,000–3,000 토큰 |

- 파일별 목표치이지 상한이 아닙니다 — 밀도 높은 챕터는 넘을 수 있고 얇은 챕터는 못 미칠 수 있습니다. 밀도가 길이보다 중요합니다(품질 규칙 #3): 숫자를 채우려고 늘리지 마세요.
- 파일은 필요할 때 로드하므로 큰 챕터는 실제로 그 챕터를 읽을 때만 토큰을 씁니다.
- 두 칸 사이에서 망설여지면(예: 내용이 섞인 책) 낮은 예산을 쓰고, 깊이는 분량이 아니라 정밀함에서 나오게 하세요.

**`DEPTH=study`는 더 큰 숫자가 아니라 내용으로 얻습니다.** 표준 섹션 템플릿(Core Idea → Connects To)을 채우면 빽빽한 산문 챕터가 자연스럽게 700–900토큰 정도 됩니다. 학습 깊이 예산에 *정직하게* — 늘려서가 아니라 — 도달하려면 학습 깊이 챕터는 구체적 재료를 더해야 합니다:
- **작업 예시 하나 또는 산출물 하나를 재현**하세요(예: 예시 보도자료, 대화 사례, 채워 넣은 템플릿, 저자가 직접 풀어 보이는 결정). `## Worked Example` 섹션 아래에 둡니다. 이것이 가장 큰 지렛대이고 학습자가 다시 찾아오는 주된 이유입니다.
- **각 프레임워크의 "어떻게"를 펼쳐** 한 줄이 아니라 명시적 단계나 기준으로 씁니다.
- **상위 1~2개 프레임워크에 짧은 "왜 통하는가 / 실패 양상" 메모를 추가**합니다.

**근거 규칙(강제).** 작업 예시와 프레임워크 이름은 읽은 챕터 본문에서 가져오며, 기억이나 `full_text.txt`의 그 범위 밖에서 가져오지 않습니다. 책이 말하지 않은 유명 사례는 외부 반입입니다. 개수는 책의 표현과 당신이 나열한 목록 양쪽 모두와 맞아야 합니다.

챕터 본문에 작업 예시가 없으면 Core Idea에 그렇다고 적고, `## Worked Example` 섹션을 빼고, 늘리는 대신 학습 하한 아래로 머뭅니다. 반대로 `reference` 깊이의 챕터는 작업 예시를 의도적으로 빼고 결정에 바로 쓸 핵심만 남깁니다.

3단계에서 찾은 각 챕터/주요 섹션마다:

가능하면 `metadata.json`의 최상위 `chapter_ranges`(`start_line`/`end_line`은 `sed`/`Read`용 1 기반 양끝 포함)를 써서 추출한 `full_text.txt`의 해당 부분을 읽습니다. 없으면 챕터 제목을 grep합니다. (`sources[].chapter_ranges`도 같은 필드를 쓰지만 줄 번호는 합친 `full_text.txt`가 아니라 그 소스 텍스트 기준입니다.)

아래 구조로 `$SKILLS_HOME/<skill_name>/chapters/ch<NN>-<slug>.md`를 만듭니다.

**`BOOK_TYPE`에 따라 강조점을 조정합니다:**
- `technical` → "Code Examples", "Reference Tables", "Commands & APIs" 섹션 우선; 정확한 문법 보존
- `text` → "Frameworks Introduced", "Mental Models", "Key Takeaways" 우선; 비어 있는 기술 섹션은 생략

```markdown
# Chapter N: <Full Title>

## Core Idea
<1–2 sentences: the single most important thing this chapter teaches>

## Frameworks Introduced
- **<Framework Name>**: <exact formulation — preserve the author's naming>
  - When to use: <specific situation>
  - How: <steps or criteria>

## Key Concepts
- **<Term>**: <precise definition in 1 sentence>
(5–10 most important terms from this chapter)

## Mental Models
<2–4 frameworks or thinking tools. Write as "Use X when Y" or "Think of X as Y">

## Anti-patterns
- **<What to avoid>**: <why it fails>

## Code Examples *(technical books only — omit if BOOK_TYPE=text)*
<!-- Copy the most instructive snippet from the chapter. Preserve indentation exactly. -->
```<language>
<key code example from this chapter>
```
- **What it demonstrates**: <one line>

## Reference Tables *(technical books only — omit if BOOK_TYPE=text)*
<!-- Reproduce any comparison matrix, parameter table, or decision table from the chapter in markdown. -->

## Worked Example *(DEPTH=study only — omit for DEPTH=reference)*
<!-- Reproduce or reconstruct one concrete example the author works through: a
     sample document, a dialogue, a filled-in template, a before/after, or a
     decision walked end-to-end. This is what makes a study chapter worth its
     budget. Keep it faithful to the source; never copy long raw passages —
     reconstruct the example compactly. -->

## Key Takeaways
1. <Actionable insight>
2. <Actionable insight>
3. <Actionable insight>
(3–7 takeaways a practitioner must remember)

## Connects To
- **Ch N**: <why this chapter relates>
- **<Concept>**: <external concept or standard it connects with>
```

마지막 챕터 파일 뒤에 `full_text.txt` 옆에 `grounding.json`을 씁니다: `chapters`는 두 자리 챕터 번호마다 1 기반 양끝 포함 `start`/`end` 줄 범위와 `title`을 매핑하고, `claims`는 구체적 주장을 하는 챕터마다 최소 한 항목을 가지며, `terms`에는 그 챕터가 주장하는 모든 고유 명사, 프레임워크 이름, 개수를 담은 표현을 나열합니다.

---

## 8단계 — 보조 파일 생성

### glossary.md
`$SKILLS_HOME/<skill_name>/glossary.md`를 만듭니다:
- 책의 모든 주요 용어, 알파벳순 정렬
- 형식: `**Term** — definition (Ch N)`
- 최대 1,500토큰

### patterns.md
`$SKILLS_HOME/<skill_name>/patterns.md`를 만듭니다:
- 책의 모든 구체적 기법, 디자인 패턴, 알고리즘
- 형식: `## Pattern Name\n**When to use**: ...\n**How**: ...\n**Trade-offs**: ...`
- 최대 2,000토큰

### cheatsheet.md
`$SKILLS_HOME/<skill_name>/cheatsheet.md`를 만듭니다:

**이것이 스킬에서 가장 차별화되는 층입니다 — 키워드 목록이 아니라 추론 보조 도구로 다루세요.** 용어는 누구나 용어집에서 grep할 수 있습니다. 치트시트는 저자의 *판단* — 저자가 내릴 결정과 그 이유 — 를 담습니다. "단어는 아는데"를 "저자라면 이렇게 행동했을 것이다"로 바꿔 주는 파일입니다.

순서대로 우선합니다:
1. **결정 규칙** — "X이면 Y를 해라, 왜냐하면 Z." 저자가 적용하는 if/then 논리를, 읽는 사람이 책을 다시 보지 않고도 적용할 수 있게 적습니다.
2. **결정 트리 / 흐름도** (중첩 불릿 또는 작은 표) — 갈래가 둘보다 많은 선택지용.
3. **트레이드오프 매트릭스** — 경쟁 선택지를 저자가 신경 쓰는 축에서 평가해, 읽는 사람이 자기 제약 아래에서 고를 수 있게.
4. **임계값 & 기본값** — 저자가 못 박은 구체적 숫자, 비율, 경험칙 (예: "함수는 ~20줄 아래로 유지", "에러 예산 < 10%일 때 경보").
5. **징후 & 냄새** — 상황을 빨리 알아보는 휴리스틱 ("X가 보이면 아마 Y 문제일 것").

피할 것: 용어→정의만 있는 줄(그건 용어집), 산문 문단(그건 챕터). 모든 줄이 읽는 사람의 *결정*에 도움이 돼야 합니다.

- 주로 간결한 표와 결정 규칙으로; 일하면서 옆에 두고 싶은 한 장짜리 인쇄물 내용.
- 최대 1,200토큰.

---

## 9단계 — 마스터 SKILL.md 생성

**중요 토큰 예산: SKILL.md 본문을 4,000토큰 아래로 유지.** 컴팩션이 끝에서부터 잘라내므로 가장 중요한 내용을 앞에 둡니다.

`$SKILLS_HOME/<skill_name>/SKILL.md`를 만듭니다:

```markdown
---
name: <skill_name>
description: "Knowledge base from \"<Full Title>\" by <Author(s)>. Use when applying <author>'s frameworks for <key topics, 3–6 terms>, studying the book, or referencing its concepts."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# <Full Title>
**Author**: <Author(s)> | **Pages**: ~<N> | **Chapters**: <N> | **Generated**: <YYYY-MM-DD>

## How to Use This Skill

- **Without arguments** — load core frameworks for reference
- **With a topic** — ask about `replication`, `pricing`, or another indexed topic; I find and read the relevant chapter
- **With chapter** — ask for `ch05`; I load that specific chapter
- **Browse** — ask "what chapters do you have?" to see the full index

When you ask about a topic not covered in Core Frameworks below, I will read
the relevant chapter file before answering.

---

## Core Frameworks & Mental Models
<!-- ~2,000 tokens: the author's most important named frameworks and principles.
     Preserve exact names. Write as "Use X when Y", "Prefer X over Y because Z".
     This is a toolkit, not a summary. -->

<generate 2,000 tokens of the most critical frameworks and insights here>

---

## Chapter Index

| # | Title | Key Frameworks |
|---|-------|----------------|
| [ch01](chapters/ch01-<slug>.md) | <Title> | <framework1>, <framework2> |
| [ch02](chapters/ch02-<slug>.md) | <Title> | <framework1>, <framework2> |
...

## Topic Index

<!-- Alphabetical. Major terms/frameworks → chapter(s) that cover them. -->
- **<Term>** → ch<N>[, ch<N>]
- **<Term>** → ch<N>

## Supporting Files

- [glossary.md](glossary.md) — all key terms with definitions
- [patterns.md](patterns.md) — all techniques and design patterns
- [cheatsheet.md](cheatsheet.md) — quick reference tables and decision guides

---

## Scope & Limits

This skill covers the book content only. For hands-on implementation in your codebase,
combine with project-specific tools. For topics beyond this book, check related skills
or ask the agent directly.
<if images_dropped > 5: state that N source images were not read>
```

*(모드 2 Search & Read에서는 `references/search-and-read.md`의 출처·커버리지 요약을 `Scope & Limits` 아래에 덧붙입니다.)*

---

## 9.5단계 — 생성된 스킬 스캔

성공을 보고하거나, 다른 세션에서 스킬을 불러오거나, 게시하기 전에 권고용 보안 스캔을 실행합니다:

```bash
SKILL_CONVERTER_ROOT="$(cd "$(dirname "$SCRIPT_PATH")/.." && pwd)"
"$PYTHON_BIN" "$SKILL_CONVERTER_ROOT/tools/scan_generated_skill.py" "$SKILLS_HOME/<skill_name>"
```

스캐너가 0이 아닌 코드로 끝나면 멈추고 사람에게 파일/줄 발견 사항을 검토해 달라고 요청합니다. 생성된 파일을 몰래 고쳐 쓰지 말고, 발견 사항이 해결되거나 명시적으로 수용되기 전에는 스킬을 불러오거나 게시하지 마세요.

---

## 9.5b단계 — 스킬을 원문 텍스트에 근거짓기

```bash
SKILL_CONVERTER_ROOT="$(cd "$(dirname "$SCRIPT_PATH")/.." && pwd)"
"$PYTHON_BIN" "$SKILL_CONVERTER_ROOT/tools/ground_check.py" "$SKILLS_HOME/<skill_name>" --source "$WORKDIR/full_text.txt" --grounding "$WORKDIR/grounding.json"
```

성공을 보고하기 전에 실행합니다: 각 주장은 `full_text.txt`에서 해당 챕터 범위 안에 있어야 하고, 각 Worked Example에는 기록된 용어가 있어야 합니다. 종료 코드 2는 잘못된 입력(경로나 범위 수정), 1은 근거 없음 — 챕터를 **원문 텍스트에 대고** 고친 뒤 다시 실행합니다. 발견 사항을 숨기려고 `grounding.json`을 고치지 마세요. 통과하기 전에는 게시하지 않습니다.

---

## 10단계 — 정리 및 보고

**먼저 선택적 출처 매니페스트를 씁니다** (모드 1 전용; `metadata.json`이 없으면 건너뜀, 예: 모드 2). 추출 `metadata.json`의 각 소스 `sha256`을 기록해 스킬을 나중에 원본 바이트와 생성기 버전까지 추적할 수 있게 합니다. 아래에서 작업 디렉터리를 지우기 **전에** 실행해야 합니다. 메타데이터일 뿐이라 없어도 스킬은 유효합니다.

```bash
SKILL_CONVERTER_ROOT="$(cd "$(dirname "$SCRIPT_PATH")/.." && pwd)"
"$PYTHON_BIN" "$SKILL_CONVERTER_ROOT/tools/write_skill_provenance.py" "$WORKDIR_METADATA_JSON" "$SKILLS_HOME/<skill_name>"
```

호스트가 Claude Code이고 `SKILLS_HOME`이 `~/.agents/skills`(기본 개인 설치)이면, 심링크로 Claude Code에 스킬을 노출합니다 — Claude Code는 `~/.claude/skills`만 스캔합니다:

```bash
mkdir -p "$HOME/.claude/skills"
LINK="$HOME/.claude/skills/<skill_name>"
TARGET="$HOME/.agents/skills/<skill_name>"
if [ -d "$LINK" ] && [ ! -L "$LINK" ]; then
  CLAUDE_STATUS="skipped-realdir"                 # Step 5 migration declined; leave the old dir
else
  ln -sfn "$TARGET" "$LINK" 2>/dev/null || true
  # Read the link back — do NOT trust that `ln` did what was asked. On Windows/MSYS
  # `ln -s` may COPY instead of link (or need Developer Mode / an elevated shell), and
  # PowerShell/cmd have no `ln` at all. The report must reflect what is on disk, not the
  # fact that the command ran.
  if [ -L "$LINK" ] && [ "$(readlink "$LINK")" = "$TARGET" ]; then
    CLAUDE_STATUS="linked"
  elif [ -e "$LINK" ]; then
    CLAUDE_STATUS="copy"                           # a real file/dir landed instead of a link
  else
    CLAUDE_STATUS="absent"                         # ln unavailable or refused
  fi
fi
```

실제 디렉터리 가드가 필요합니다: 기존 실제 디렉터리에 `ln -sfn`을 하면 링크가 그 *안에* 중첩되어(`~/.claude/skills/<skill_name>/<skill_name>`) Claude Code가 낡은 사본을 불러오게 됩니다. 사용자가 5단계 이전을 거절했으면 심링크를 건너뛰고 보고서에 그렇게 적으세요 — Claude Code는 이전될 때까지 옛 디렉터리를 계속 씁니다.

**링크에 대해 보고하기 전에 링크를 다시 읽으세요.** 심링크는 사실이 아니라 주장입니다: "Discoverable by" 줄은 "명령을 실행했다"가 아니라 `CLAUDE_STATUS`(실제 디스크 상태)에서 채웁니다. **링크가 없거나 사본이어도 하드 실패하지 마세요** — 스킬은 허브에 있고 다른 모든 호스트는 여전히 찾습니다. 정직한 보고는 "`~/.agents/skills/<skill_name>`에 썼고, Claude Code는 링크가 만들어질 때까지 보지 못합니다"이지 중단이 아닙니다. (Windows 참고, 미검증: 디렉터리 정션 — 관리자 `cmd`의 `mklink /J`, 또는 PowerShell의 `New-Item -ItemType Junction` — 은 개발자 모드나 심링크 권한이 필요 없습니다. 시도해도 다시 읽고 보고하는 규칙은 변하지 않습니다.)

사용자가 호스트 전용 또는 프로젝트 로컬 루트를 골랐으면(5단계 규칙 3~4) 건너뜁니다.

그다음 추출 작업 디렉터리를 정리합니다:

```bash
PYTHON_BIN="${PYTHON_BIN:-python3}"
if ! command -v "$PYTHON_BIN" >/dev/null 2>&1; then
  PYTHON_BIN="python"
fi

Remove **the work directory this run actually used** — the `Workdir ->` path from the
extraction output, which is also stored as `workdir` in `metadata.json`. Never delete a
directory you did not create: another extraction may be running beside yours.

```bash
# WORKDIR is the path this run reported; quote it in case of spaces.
rm -rf "$WORKDIR"
```

Equivalently, if you still have the metadata file:

```bash
"$PYTHON_BIN" - "$WORKDIR_METADATA_JSON" <<'PY'
import json
import shutil
import sys
from pathlib import Path

meta_path = Path(sys.argv[1])
workdir = json.loads(meta_path.read_text(encoding="utf-8")).get("workdir")
if workdir:
    shutil.rmtree(workdir, ignore_errors=True)
PY
```

예전 사본은 고정 `book_skill_work` 디렉터리 하나를 지웠습니다. 그 경로는 더 이상 쓰지 않으므로 이런 정리는 지금은 동시 실행의 출력을 지울 수 있는 대신 무해한 no-op입니다.

그다음 사용자에게 보고합니다:

```
✅ Skill created: $SKILLS_HOME/<skill_name>/

📚 Book: <Full Title> — <Author>
📄 Pages: ~<N> | Chapters: <N>

Files generated:
  SKILL.md         — core frameworks + index   (~X tokens)
  chapters/        — <N> chapter summaries     (~X tokens each, ~X total)
  glossary.md      — key terms                 (~X tokens)
  patterns.md      — techniques & patterns     (~X tokens)
  cheatsheet.md    — quick reference           (~X tokens)
  ─────────────────────────────────────────────────────
  Total skill size: ~X tokens (loaded on-demand, not all at once)

💡 Tip: check your agent's session cost/usage command to see actual token usage.

Usage:
  Ask for <skill_name>                  → load core frameworks
  Ask <skill_name> about <topic>        → find and explain a topic
  Ask <skill_name> for ch<N>            → dive into a specific chapter

Discoverable by: <only what is true for the chosen destination — see below>

Somewhere else?  mv ~/.agents/skills/<skill_name> <dest_root>/<skill_name> \
                   && ln -sfn <dest_root>/<skill_name> ~/.claude/skills/<skill_name>

Prompted for permission on every file? That is your host gating writes outside the
working directory. Say "save it in this project" and re-run to write inside it.

Reload (if your agent doesn't auto-detect new skills):
  GitHub Copilot CLI:  /skills reload
  Claude Code:         restart the session
  Amp:                 restart the session
  Hermes Agent:         start a new session
  OpenClaw:             openclaw skills list (new session if watcher disabled)
  OpenCode:             start a new session

Share this skill (optional):
  GitHub repo, installable on any host (Step 11):  say "publish"
  Copilot ecosystem:  gh skill publish $SKILLS_HOME/<skill_name>
```

"Discoverable by" 줄은 `ln`이 실행된 사실이 아니라 `CLAUDE_STATUS`(다시 읽은 결과)에서 채웁니다 — `~/.agents/skills` 설치의 경우:
- `linked` → "Copilot CLI, Amp, Codex (기본); Claude Code는 ~/.claude/skills/<skill_name> 심링크로"
- `skipped-realdir` → "Copilot CLI, Amp, Codex (기본); Claude Code는 **아님** — ~/.claude/skills/<skill_name>의 실제 디렉터리를 먼저 이전하세요"
- `copy` 또는 `absent` → "Copilot CLI, Amp, Codex (기본); Claude Code는 **아님** — 호스트가 심링크를 만들지 못함(일반 사본은 다음 업데이트/접어 넣기 때 어긋남). 개발자 모드를 켜거나 링크를 직접 만들거나 ~/.agents/skills에서 스킬을 실행하세요"
- Hermes Agent 개인 루트 → "Hermes Agent (`$HERMES_HOME/skills/<category>`에서)"; 심링크 주장 없음, 다른 호스트는 Hermes 루트를 스캔하지 않으므로 크로스 에이전트 주장도 없음
- 다른 호스트 전용 또는 프로젝트 로컬 루트 → 그 루트를 스캔하는 호스트만 이름을 댐; 심링크 주장 없음

"Somewhere else?" 이전 줄은 실제로 택한 경로에 맞아야, 방금 만든 심링크를 깨지 않습니다. **`mv` 대상은 항상 최종 스킬 디렉터리 `<dest_root>/<skill_name>`이고, `<dest_root>` 자체가 아닙니다.** `mv ~/.agents/skills/mybook ~/.copilot/skills && ln -sfn ~/.copilot/skills ~/.claude/skills/mybook`은 맞아 보이지만 틀립니다: 스킬은 `~/.copilot/skills/mybook`에 가는데 링크는 한 단계 위 루트를 가리켜 Claude Code가 `SKILL.md` 없는 디렉터리를 보게 됩니다 — 이 줄이 막으려는 바로 그 고장입니다. 사용자가 실제로 말한 목적지를 넣어, 출력 명령이 실제 경로를 담고 해석할 것이 없게 하세요:
- `~/.agents/skills` + 심링크 → `mv ~/.agents/skills/<skill_name> <dest_root>/<skill_name> && ln -sfn <dest_root>/<skill_name> ~/.claude/skills/<skill_name>`
- 호스트 전용 루트(Hermes Agent 포함) → `mv <src_root>/<skill_name> <dest_root>/<skill_name>`
- 프로젝트 로컬 루트 → `mv <project_root>/<skill_name> <dest_root>/<skill_name>`

"Prompted for permission on every file?" 줄은 작업 디렉터리 밖 쓰기를 막는 호스트에 대한 답입니다(개인 스코프 루트는 모두 cwd 밖): 목적지는 위에서 알렸고, 한 줄 해결책 — 프로젝트 로컬 루트를 요청하며 다시 실행 — 이 옆에 있습니다. 개인 스코프 설치에만 남기고, 사용자가 이미 프로젝트 로컬을 골랐으면 빼세요.

---

## 11단계 — 생성된 스킬을 GitHub에 게시 (선택)

10단계 보고 뒤에 한 번 제안합니다 — 그리고 9.5 스캔을 통과했을 때만:

> "이 스킬을 GitHub에 게시해서 어떤 Agent Skills 호스트든 `npx skills add`로 설치할 수 있게 할까요? (yes / skip)"

사용자가 거절하면 여기서 멈춥니다. 요구 사항: `gh` CLI, 인증됨(`gh auth status` 확인). `gh`가 없거나 인증되지 않았으면 설정을 제안하세요(`brew install gh` 또는 https://cli.github.com, 그다음 `gh auth login`) — 또는 `gh` 없는 경로: 사용자가 GitHub 웹 UI에서 고른 공개 범위로 빈 저장소를 만들고, 당신이 아래 `git init`/`add`/`commit` 명령을 실행한 뒤 `git remote add origin <repo-url> && git push -u origin main`을 실행합니다. 아래 공개 범위 규칙은 웹에서 만든 저장소에도 똑같이 적용됩니다.

**공개 범위는 별도의 닫힌 질문입니다 — 절대 추론하거나 앞선 답에서 읽어 내지 마세요.** 사용자가 수락하면 따로 묻고 한 단어 답을 요구합니다:

> "비공개(private) 저장소인가요, 공개(public) 저장소인가요? 한 단어로 답해 주세요: `private` 또는 `public`."

**답은 `public`을 *포함*하는 것이 아니라 `public` 그 자체여야 합니다 — 제안이 아니라 강제 규칙입니다.** 한 가지 경우를 빼고 항상 `--private`로 `gh repo create`를 실행합니다: 공개 범위 질문의 답이 맨 단어 `public`일 때. 부분 문자열 일치는 금지입니다. **원본의 라이선스에 관한 문장은 공개 범위 답이 아니기 때문입니다** — "public domain이에요", "그 책은 public domain이에요", "publicly available해요"는 모두 자료를 설명할 뿐 저장소를 말하지 않으므로 모두 `--private`으로 귀결됩니다. 바꿔 말한 것, 문장, 모호한 답, 침묵, 당신의 추론은 동의가 아닙니다: 한 번 다시 묻고, 그래도 맨 단어가 아니면 `--private`을 쓰고 보고서에 그렇게 적습니다. 비공개 저장소는 나중에 공개로 바꿀 수 있지만, 책에서 나온 내용을 공개로 푸시한 것은 되돌릴 수 없습니다.

**저작권 게이트 — 저장소를 만들기 전에 항상 적용:** 챕터 파일은 원문이 아니라 합성된 요약이지만 원본 자료에서 파생된 것입니다. README의 저작권 & 공정 이용 정책에 따라 **제3자 저작권 책에서 만든 스킬은 비공개로 남아야 합니다**. 공개를 제안할 수 있는 것은 원본이 사용자 자신의 글, 공개 라이선스 자료, 또는 사용자가 공개 재배포 권한이 있다고 명시적으로 확인한 자료일 때뿐이며, 어느 경우인지 밝힙니다. 사내 자료에 접근할 수 있다는 것이 공개할 권한은 아닙니다: 사내 문서에서 만든 스킬은 사용자가 게시 권리를 가졌다고 말하지 않는 한 **비공개**로 남습니다.

수락하면:

1. `$SKILLS_HOME/<skill_name>/` 안에 저장소용 `README.md`를 추가합니다(기존 파일은 절대 덮어쓰지 않음) — 스킬 제목, 한 문단 설명("*<Title>* by <Author>에서 [book-to-skill](https://github.com/virgiliojr94/book-to-skill)로 생성한 에이전트 스킬"), 아래 3번의 설치 명령, 파일 목록, 내용은 책 원문이 아니라 합성된 요약이라는 안내.
2. 스킬 폴더를 git 저장소로 초기화하고 원격을 만듭니다(기본 저장소 이름 `<skill_name>`; 사용자가 바꿀 수 있게 — `<skill_name>-skill` 접미사를 선호하는 사람도 있음). **중첩 저장소 가드:** 먼저 스킬 폴더가 이미 git 저장소 안에 있는지 확인합니다(`git -C "$SKILLS_HOME/<skill_name>" rev-parse --show-toplevel` — `.claude/skills/` 같은 프로젝트 로컬 루트는 항상 해당). 그렇다면 그 자리에서 `git init`을 하지 **마세요**: 바깥 저장소가 `.gitmodules` 없이 폴더를 임베디드 저장소(gitlink, mode 160000)로 기록해, 바깥 프로젝트를 새로 클론하면 스킬이 조용히 빠집니다. 대신 스킬 폴더를 임시 디렉터리로 복사하고, 복사본에서 아래 명령을 실행하며, 게시된 저장소 — 프로젝트 로컬 폴더가 아니라 — 가 원격의 작업 사본이라고 알려 줍니다.

```bash
cd "$SKILLS_HOME/<skill_name>"
git init -b main
git add -A
git commit -m "Add <skill_name> skill"
gh repo create <repo_name> --private --source . --push
# --private is the default; substitute --public ONLY under the visibility rule above
# (the visibility answer WAS the bare word "public" AND the copyright gate allows it)
```

3. 저장소 URL과 크로스 호스트 설치 명령을 보고합니다:

```
✅ Published: https://github.com/<owner>/<repo_name> (<private|public>)

Install on any Agent Skills host:
  npx skills add https://github.com/<owner>/<repo_name> --skill <skill_name>
```

   중첩 저장소 가드가 작동해 임시 복사본에서 게시했으면 한 줄을 덧붙입니다 — 그 로컬 폴더는 원격을 얻지 못하므로 업데이트/접어 넣기 푸시 제안이 절대 나타나지 않습니다:

```
⚠️  Published from a copy: <skill folder> sits inside another git repository, so it has
    no remote of its own. To publish a later update, re-run Step 11, or clone
    https://github.com/<owner>/<repo_name> and fold new material into the clone.
```

루트의 `SKILL.md` 레이아웃이 `skills` CLI가 감지하는 그대로라 저장소는 그대로 설치할 수 있습니다 — 재구성 필요 없음. 중첩 저장소 경우가 아니면 로컬 폴더가 이 PC의 살아 있는 설치이자 원격의 작업 사본으로 남으므로, 이후 업데이트/접어 넣기 실행이 변경을 같은 원격에 커밋·푸시할 수 있습니다.

---

## 업데이트 / 접어 넣기 워크플로

`$SKILLS_HOME/<skill_name>/`에 있는 기존 스킬을 업데이트/접어 넣기로 다룰 때:

### 1. 기존 스킬 구조 읽기
기존 스킬 파일을 읽고 파싱합니다:
- `$SKILLS_HOME/<skill_name>/SKILL.md`를 읽어 기존 **Chapter Index**, **Topic Index**, 메타데이터(저자, 총 챕터 수), **Core Frameworks**를 파싱합니다.
- `$SKILLS_HOME/<skill_name>/chapters/`의 모든 파일을 나열해 가장 큰 챕터 번호(예: `ch12`)를 찾습니다.
- `$SKILLS_HOME/<skill_name>/glossary.md`, `$SKILLS_HOME/<skill_name>/patterns.md`, `$SKILLS_HOME/<skill_name>/cheatsheet.md`를 읽어 이미 색인된 용어와 프레임워크를 봅니다.

### 2. 내용 맞추기 & 수정 vs 추가 구분
이번 실행의 `full_text.txt`(추출 출력의 `Text ->` 경로)에서 새로 추출한 텍스트를 분석해 새 내용이 무엇인지 알아냅니다:
- **기존 챕터의 업데이트/수정**: 새 내용의 한 부분이 기존 챕터 주제를 직접 고치거나 확장하면, 기존 챕터 파일을 읽어 새 세부를 합치고 다시 씁니다.
- **새 추가**: 새 챕터, 논문, 별도 섹션을 도입하면 `chapters/` 아래 **새 챕터 요약 파일**을 만듭니다. 번호는 기존 최대 챕터 다음부터 매깁니다(예: 기존이 `ch12`에서 끝나면 `ch13-*.md`, `ch14-*.md` …).

### 3. 챕터 요약 파일 생성 또는 업데이트
새로 만들거나 고치는 챕터마다:
- 추출한 새 텍스트의 해당 부분을 읽습니다.
- **7단계**의 서식 지침을 따라 요약을 만듭니다.
- `$SKILLS_HOME/<skill_name>/chapters/`에 파일을 쓰거나 고칩니다.

### 4. 보조 파일 병합
- **glossary.md 병합**:
  - 기존 `$SKILLS_HOME/<skill_name>/glossary.md`를 읽습니다.
  - 새 내용에서 새 용어와 정의를 모두 꺼냅니다(8단계 glossary 지침).
  - 기존과 새 용어를 합쳐 알파벳순으로 정렬합니다.
  - 이미 있는 용어면 새 챕터/소스 참조를 덧붙입니다(예: `**Term** — definition (Ch 4, Ch 13)`).
  - 합치고 정렬한 목록으로 `$SKILLS_HOME/<skill_name>/glossary.md`를 다시 씁니다.
- **patterns.md 병합**:
  - 기존 `$SKILLS_HOME/<skill_name>/patterns.md`를 읽습니다.
  - 새 내용에서 새 기법·알고리즘·패턴을 꺼냅니다.
  - 서식을 맞춰 새 패턴을 덧붙이고 전체 길이는 간결하게(2,500토큰 아래) 유지합니다.
- **cheatsheet.md 병합**:
  - 기존 `$SKILLS_HOME/<skill_name>/cheatsheet.md`를 읽습니다.
  - 새 비교 규칙, 결정 표, 매개변수 안내를 꺼냅니다.
  - 치트시트 구조에 깔끔하게 합칩니다.

### 5. 마스터 SKILL.md 다시 생성
마스터 스킬 파일 `$SKILLS_HOME/<skill_name>/SKILL.md`를 고칩니다:
- **메타데이터**: 챕터 수를 늘리고, 예상 쪽 수를 고치고, 알맞으면 새 소스 이름을 추가합니다. `Generated` 날짜를 오늘 날짜로 바꿉니다.
- **Core Frameworks**: 새 내용에서 가장 영향력 큰 사고 모델·원칙을 접어 넣습니다(전체 파일이 4,000토큰 아래로 유지되게).
- **Chapter Index**: 색인 표에 새 챕터를 덧붙이고 새로 만든 파일에 링크합니다.
- **Topic Index**: 새 주제를 알파벳순으로 합칩니다. 기존 주제가 새 챕터에도 있으면 그 줄에 새 챕터 링크를 덧붙입니다(예: `- **Topic** → ch05, ch13`).

### 6. 스캔, 정리, 보고
파일을 성공적으로 쓰고 합쳤으면 **9.5단계**를 실행하고, 이어서 **10단계**로 가서 정리를 하고, 새로 추가한 챕터, 병합한 용어, 고친 색인을 요약하는 업데이트 보고서를 출력합니다. 스킬 폴더가 원격이 있는 git 저장소(**11단계**로 게시됨)면 업데이트를 커밋하고 푸시할지 제안합니다.

---

## 품질 규칙

1. **요약이 아니라 구조를 추출한다** — 이름 붙은 프레임워크, 정확한 표현, 안티패턴을 담는다. 챕터 요약문이 아니다
2. **저자의 정밀함을 보존한다** — "The 5 Whys" ≠ "왜를 여러 번 물어보기"; 정확한 이름을 유지한다
3. **완전함보다 밀도** — 1,000토큰 요약이 10,000토큰 발췌보다 낫다
4. **실무자의 목소리** — "책에서는 X를 설명한다"가 아니라 "Y일 때 X를 써라"로 쓴다
5. **SKILL.md 앞머리에 싣는다** — 컴팩션은 앞 5,000토큰을 남긴다; 가장 중요한 내용을 먼저
6. **챕터 파일은 필요할 때** — 불러오기 전까지는 스킬 예산에 잡히지 않는다
7. **책 원문을 절대 복사하지 않는다** — 항상 합성하고, 요약하고, 신호를 뽑는다
8. **주제 색인이 핵심** — 에이전트가 알맞은 챕터 파일로 가는 길이다
