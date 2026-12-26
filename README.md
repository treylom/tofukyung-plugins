# tofukyung-plugins

![tofukyung-plugins hero](assets/hero.png)

**AI를 업무에 녹이고 싶은 사람들을 위한 Claude Code · Codex 플러그인 모음입니다.**

혼자 더 빠르게 배우고, 자료를 정리하고, 프롬프트를 다듬고, 글과 작업 절차를 실제 결과물로 바꾸는 흐름을 하나의 저장소에 담았습니다.
각 플러그인은 단독으로도 쓸 수 있습니다. 함께 쓰면 조사부터 실행, 기록까지 이어집니다.
기업용 도구 묶음이 아니라 개인 개발자가 실전에서 다듬어 온 작업 습관과 자동화를 바로 가져다 쓰는 데 초점을 맞췄습니다.

플러그인은 모두 16개입니다(Claude Code에 15개, Codex에 14개). 이 저장소는 설치 목록(마켓플레이스)만 관리합니다. 각 플러그인의 내용과 버전은 각 저장소에 있습니다.

## Quick Start

### Claude Code

아래 명령은 Claude Code 창 안에 입력합니다.

1. 마켓플레이스를 추가합니다.

```bash
/plugin marketplace add treylom/tofukyung-plugins
```

2. 원하는 플러그인을 설치합니다. `이름@tofukyung-plugins` 형식으로 적습니다.

```bash
/plugin install km@tofukyung-plugins
```

3. 설치한 뒤 `/reload-plugins` 를 입력하거나 Claude Code를 다시 시작합니다.

4. 자동 업데이트를 켜 두시길 권합니다. 방법은 바로 아래에 있습니다.

Claude Code 밖의 터미널에서 설치하려면 `claude plugin marketplace add treylom/tofukyung-plugins` 와 `claude plugin install km@tofukyung-plugins` 를 입력합니다.

> **⭐ GitHub 별 한 번 묻기**: km(Knowledge Manager)와 prompt-engineering-skills는 설정이나 첫 사용이 끝나면 «유용하셨다면 GitHub 별을 눌러 주시겠어요?»라고 예/아니오로 한 번만 여쭙니다. **«예»**를 고르셨을 때만 질문에 밝힌 플러그인·마켓플레이스 저장소에 여러분의 GitHub CLI(`gh`) 로그인으로 별을 누릅니다. «아니오»를 고르거나 답하지 않았을 때, `gh`가 설치되어 있지 않거나 로그인되지 않았을 때는 아무것도 누르지 않습니다. 한 번 답하시면 다시 묻지 않으며(응답 기록 위치: `~/.local/state/tofukyung-star/`), 별도 토큰을 받거나 저장하지 않습니다.

### ChatGPT (Codex CLI)

같은 저장소가 Codex 플러그인 마켓플레이스도 겸합니다.

```bash
codex plugin marketplace add treylom/tofukyung-plugins
codex plugin add km@tofukyung-plugins
```

설치 후 Codex를 다시 시작합니다.

Codex에서 다른 점은 다음과 같습니다.

- `lesson` 은 Codex에서 `lesson-skill` 이라는 이름으로 설치합니다.
- `skills-2.0-upgrade` 는 Codex에서 `skills-2-0-upgrade` 라는 이름으로 설치합니다. 플러그인 이름에 점을 쓸 수 없기 때문입니다.
- `tofable-kit` 은 Codex에서 `tofu-harness` 라는 이름으로 설치합니다. 스킬만 설치됩니다.
- `cc-codex-lessons` 는 Codex에 설치하면 도움말만 들어오고 본 강의 스킬은 설치되지 않습니다. Codex에서는 [저장소](https://github.com/treylom/lesson-cc-codex)를 내려받아 그 폴더에서 시작하세요.
- `qwen3-tts-claude-skill` 은 Claude Code용 명령이라 Codex 목록에 없습니다.
- `kakao-wiki` 도 Codex 목록에 없습니다. 시험해 보니 설치는 되지만 스킬이 정상 등록되지 않았습니다.

### ChatGPT Work

ChatGPT Work에서는 이 저장소를 **통째로 등록**할 수 있습니다. 2026-07에 실제 기기에서 확인했고, 그 뒤로는 다시 확인하지 않았습니다.
등록 화면의 출처에 `https://github.com/treylom/tofukyung-plugins`를 넣고, **Git ref에 `master`를 직접 입력**하세요. 입력 칸 기본값이 `main`이라 그대로 두면 등록에 실패합니다.
같은 플러그인을 이 저장소와 개별 저장소 양쪽에서 설치하면 스킬 목록에 같은 이름이 두 개 보입니다. 한쪽에서만 설치하세요.

## 자동 업데이트를 켜 두시길 권합니다

Claude Code는 외부 마켓플레이스의 자동 업데이트를 처음에 꺼 둡니다. 켜 두지 않으면 직접 업데이트하기 전까지 새 버전과 수정 내용이 반영되지 않습니다.

### 켜는 방법

Claude Code 창에서 다음 순서로 고릅니다.

`/plugin` → Marketplaces → tofukyung-plugins → Turn on auto-update

설정 파일로도 켤 수 있습니다. `~/.claude/settings.json` 의 형식은 아래와 같습니다. 이미 마켓플레이스를 추가했다면 기존 `tofukyung-plugins` 항목에 `"autoUpdate": true` 만 더합니다. 이 형식은 공식 문서를 따른 것이며, 설정 파일만으로 켜지는지는 직접 시험하지 않았습니다.

```json
{
  "extraKnownMarketplaces": {
    "tofukyung-plugins": {
      "source": { "source": "github", "repo": "treylom/tofukyung-plugins" },
      "autoUpdate": true
    }
  }
}
```

### 켜기 전에 알아 두실 점

- **이 마켓플레이스에서 설치한 모든 플러그인에 적용됩니다.** 플러그인 하나만 골라 켤 수는 없습니다.
- 자동 실행 장치(훅)나 외부 도구 연결(MCP 서버)을 켜는 플러그인(km, ouroboros, thiscode, searchflow)도 함께 바뀝니다. 새 버전이 올라오면 여러분 컴퓨터에서 실행되는 코드가 바뀝니다.
- 공식 문서에 따르면, 대화창에서 첫 메시지를 보낸 뒤 10분 안에 새 버전을 확인합니다. 받은 버전은 `/reload-plugins` 를 입력하거나 다시 시작하면 반영됩니다.
- `DISABLE_AUTOUPDATER=1` 처럼 업데이트를 끄는 환경 변수가 있으면 플러그인 자동 업데이트도 꺼집니다. 이때는 «Turn on auto-update» 메뉴도 보이지 않습니다. 플러그인만 켜 두려면 `FORCE_AUTOUPDATE_PLUGINS=1` 을 함께 설정합니다.
- 자동 업데이트가 새 버전을 가져오는 과정은 저희가 직접 시험하지 못했습니다. 위 설명은 Claude Code 공식 문서를 따른 것입니다.

### 지금 바로 모두 업데이트하기

Claude Code 창에서 다음 순서로 고릅니다. 이 마켓플레이스에서 설치한 플러그인이 함께 최신 버전으로 업데이트됩니다.

`/plugin` → Marketplaces → tofukyung-plugins → Update marketplace

터미널에서는 플러그인마다 한 번씩 실행합니다.

```bash
claude plugin marketplace update tofukyung-plugins
claude plugin update km@tofukyung-plugins
```

첫 줄은 목록만 새로 받습니다. 설치한 플러그인은 둘째 줄이 업데이트합니다.

### Codex

Codex는 시작할 때 Git 마켓플레이스를 새로 받도록 만들어져 있습니다. Codex 소스 코드를 보고 적은 내용이며 직접 시험하지는 않았습니다. 바로 받으려면 다음을 실행합니다.

```bash
codex plugin marketplace upgrade tofukyung-plugins
```

## 예전 저장소별 마켓플레이스에서 옮기기

플러그인 저장소를 마켓플레이스로 따로 등록해 설치하셨다면, 이 마켓플레이스로 옮기시길 권합니다.
**같은 플러그인을 두 곳에서 중복 설치하지 마세요.** 특히 km이 중복 설치되면 한쪽의 자동 실행(훅)이 동작하지 않습니다.

예전 것을 바로 지우지 말고, **먼저 끄고 새로 설치해 본 다음에** 지우세요. 아래는 km의 예입니다. Claude Code 밖의 터미널에 한 줄씩 입력합니다.

1. 지금 설치된 이름과 범위를 확인합니다. `Scope` 에 나온 값(`user`, `project`, `local`)을 기억해 두세요.

```bash
claude plugin list
```

2. 예전 것을 끄고, 이 마켓플레이스에서 새로 설치합니다.

```bash
claude plugin disable km@knowledge-manager
claude plugin marketplace add treylom/tofukyung-plugins
claude plugin install km@tofukyung-plugins
```

`Scope` 가 `project` 나 `local` 이었다면 그 프로젝트 폴더에서 입력하고, 끄는 줄과 설치하는 줄 끝에 `--scope project` 처럼 같은 범위를 붙입니다. 붙이지 않으면 새 것이 `user` 범위에 설치됩니다.

3. `claude plugin list` 를 다시 입력해 예전 것은 `disabled`, 새 것은 `enabled` 인지 봅니다. Claude Code를 다시 시작해 평소처럼 써 봅니다.

4. 잘 되면 예전 것을 지웁니다. 범위가 `user` 가 아니었다면 여기에도 `--scope` 를 붙입니다.

```bash
claude plugin uninstall km@knowledge-manager --keep-data
```

**문제가 있으면 되돌리세요.** 4번을 하기 전이라면 `claude plugin disable km@tofukyung-plugins` 와 `claude plugin enable km@knowledge-manager` 두 줄로 예전 상태가 됩니다.

**데이터는 이렇게 됩니다.** Claude Code는 플러그인이 저장한 데이터를 설치 이름마다 다른 폴더(`~/.claude/plugins/data/` 아래)에 둡니다. `--keep-data` 는 예전 폴더를 지우지 않고 남길 뿐, 새 이름의 폴더로 옮겨 주지는 않습니다. 2026-12-27에 이 목록에 있는 플러그인 16개의 코드를 찾아보니 이 폴더에 데이터를 저장하는 것은 없었습니다. km의 설정(`km-config.json`)과 노트는 여러분의 폴더에 있어서 그대로 쓰입니다.

예전 버전이 남긴 파일이 있는지 보려면 4번을 하기 전에 아래처럼 확인하세요. 폴더 이름은 설치 이름의 `@` 를 `-` 로 바꾼 것입니다.

```bash
ls -A ~/.claude/plugins/data/km-knowledge-manager
```

폴더가 없거나 비어 있으면 옮길 것이 없습니다. 파일이 있으면 지우기 전에 그 폴더를 다른 곳에 복사해 두고, 필요한 파일을 새 폴더(`~/.claude/plugins/data/km-tofukyung-plugins`)에 복사한 뒤 새 플러그인이 읽는지 확인하세요. 4번을 하기 전이라면 예전 폴더가 그대로 있으니, 되돌릴 때는 예전 플러그인만 다시 켜면 됩니다.

끄기, 새로 설치하기, 되돌리기는 `user` 범위에서 직접 해 보고 확인했습니다. `project`·`local` 범위와 지우는 단계는 공식 문서를 따른 것이며 직접 확인하지 못했습니다.
새 플러그인이 잘 동작하는 것을 확인하기 전에는 예전 마켓플레이스를 삭제하지 마세요. 마켓플레이스를 삭제하면 거기서 설치한 플러그인과 데이터가 함께 지워질 수 있습니다.

| 예전 설치 이름 | 새 설치 이름 |
|---|---|
| `km@knowledge-manager` | `km@tofukyung-plugins` |
| `prompt-engineering-skills@prompt-engineering-skills` | `prompt-engineering-skills@tofukyung-plugins` |
| `tofu-harness@tofu-harness` | `tofable-kit@tofukyung-plugins` |
| `thiscode@thiscode-marketplace` | `thiscode@tofukyung-plugins` |
| `tofu-at@tofu-at` | `tofu-at@tofukyung-plugins` |
| `clone-n-write@clone-n-write` | `clone-n-write@tofukyung-plugins` |
| `lesson@lesson-skill` | `lesson@tofukyung-plugins` |
| `cc-codex-lessons@lesson-cc-codex-marketplace` | `cc-codex-lessons@tofukyung-plugins` |
| `skills-2.0-upgrade@skills-2.0-upgrade` | `skills-2.0-upgrade@tofukyung-plugins` |
| `tofu-hostinger@tofu-hostinger` | `tofu-hostinger@tofukyung-plugins` |
| `ouroboros@ouroboros-tofu` | `ouroboros@tofukyung-plugins` |

`thiscodex` 는 Codex용이라 위 표에 없습니다. Claude Code에 설치해 두셨다면 [아래 thiscodex 설명](#thiscodex)처럼 지우기만 하세요. Codex에서는 `codex plugin remove thiscodex@thiscodex` 뒤에 `codex plugin add thiscodex@tofukyung-plugins` 로 옮깁니다.

## Plugins

각 항목의 제목이 설치할 때 쓰는 이름입니다.

### 프롬프트 · 리서치

#### [prompt-engineering-skills](https://github.com/treylom/prompt-engineering-skills)
아이디어를 바로 실행할 수 있는 프롬프트와 GPTs/Gems 초안으로 바꿔 주는 도구입니다.
모델별(Claude·GPT·Gemini·이미지·영상) 최적화 템플릿과 자동 개선 루프를 담았습니다.

#### [ouroboros](https://github.com/treylom/ouroboros/tree/km-main)
요청을 인터뷰로 다듬고 실행·평가까지 이어 주는 도구입니다. 최신 SearchFlow(근거를 모아 인용이 달린 보고서를 만드는 조사 기능)가 들어 있습니다.

- [Q00/ouroboros](https://github.com/Q00/ouroboros)(MIT)를 treylom이 가져와 수정한 버전(포크, `km-main`)입니다. 원본을 만든 사람은 Q00입니다.
- **외부 도구 연결(MCP 서버) 2개와 자동 실행(훅)을 켭니다.** 실행에는 `uv`(`uvx`)와 Node.js가 필요합니다. 처음 켤 때 코드를 내려받습니다.
- 익명 사용 통계를 보냅니다. `DO_NOT_TRACK=1` 로 끌 수 있습니다. 자세한 내용은 저장소의 `TELEMETRY.md` 에 있습니다.
- **원본 ouroboros와 함께 설치하지 마세요.** 이름이 같습니다. `searchflow` 플러그인과도 함께 설치하지 마세요. 같은 조사 기능이 중복으로 설치됩니다. Codex에서는 MCP 서버 이름이 겹쳐 하나만 남습니다.

#### [searchflow](https://github.com/treylom/searchflow) — 보관용 구버전
예전의 단독 SearchFlow입니다(옛 이름 deep-research). 더 이상 업데이트하지 않으므로 새로 설치한다면 `ouroboros` 를 쓰세요.

### 지식 정리 · 기록

#### [km](https://github.com/treylom/knowledge-manager)
Knowledge Manager. 웹·PDF·소셜 자료를 모아 Obsidian과 Notion 흐름에 맞게 정리하고, Obsidian 저장소(볼트)를 검색해 주는 도구입니다.
자동 실행(훅) 1개를 켭니다.

#### [tofugraph](https://github.com/treylom/tofugraph)
Obsidian 지식 그래프에 관계 기반 검색(GraphRAG)을 추가해 관리하는 도구입니다.
검색까지 쓰려면 `sentence-transformers` 를 따로 설치해야 합니다. 저장소 안내를 먼저 보세요.

#### [kakao-wiki](https://github.com/treylom/kakao-wiki)
카카오톡 대화방 내용을 모아 Obsidian 노트로 정리하고, 원하면 요약을 보내는 스킬입니다. Python 3.9 이상이 필요합니다.

- macOS는 카카오톡의 대화 내보내기를 자동으로 실행합니다. Windows·WSL은 직접 내보낸 파일을 넣는 방식입니다. Windows 자동 내보내기는 실험 단계입니다.
- 수집 결과를 저장할 폴더(`--out`)와 로그인 정보 파일은 플러그인 폴더 밖에 두세요. 업데이트하면 플러그인 폴더가 새 것으로 바뀝니다.
- 버전 번호를 따로 두지 않습니다. 저장소에 커밋이 올라올 때마다 새 버전으로 봅니다.
- 이미 저장소를 직접 내려받아 스킬 폴더에 넣어 쓰고 계셨다면 충돌을 막기 위해 둘 중 하나만 남기세요.
- Claude Code에서 설치되고 스킬이 정상 등록되는 것까지 확인했습니다. 이 방식으로 대화방을 실제로 수집해 보지는 않았습니다.

### 글쓰기 · 콘텐츠

#### [clone-n-write](https://github.com/treylom/clone-n-write)
실제 저자의 글쓰기 과정과 문체를 분석해 따라 쓰고, 결과를 자동 검사로 검증해 "나다운 글"을 쓰게 해 주는 도구입니다.
감으로 다듬는 대신 기존 글의 문체 통계와 수치 채점으로 일관성을 지킵니다.

> **writing-assistant를 쓰고 계셨다면**: clone-n-write가 후속작입니다. 기존 설치는 계속 동작하며, 새로 설치한다면 clone-n-write를 권합니다.

#### [qwen3-tts-claude-skill](https://github.com/treylom/qwen3-tts-claude-skill)
Qwen3-TTS 설치와 음성 합성 화면(WebUI) 실행을 돕는 명령입니다.
Claude Code에서 `/qwen3-tts-claude-skill:qwen3-tts install` 처럼 실행합니다. Codex에서는 쓸 수 없습니다. 설치 스크립트는 Linux·WSL 기준으로 작성돼 있습니다.

### 학습

#### [lesson](https://github.com/treylom/lesson-skill)
Claude Code를 1:1 맞춤형 수업처럼 익히도록 도와주는 도구입니다.
Codex에서는 `lesson-skill` 입니다.

#### [cc-codex-lessons](https://github.com/treylom/lesson-cc-codex)
Claude Code + Codex 실습을 1:1로 진행하는 대화형 실습 스킬입니다.
비개발자 실무자 눈높이로 한 단계씩 진행합니다.
Codex에서는 플러그인 대신 저장소를 받아 씁니다.

### 스킬 제작 · 작업 흐름

#### [skills-2.0-upgrade](https://github.com/treylom/skills-2.0-upgrade)
Claude Code 스킬의 품질을 진단하고 Skills 2.0 구조로 업그레이드해 주는 도구입니다.
Codex에서는 `skills-2-0-upgrade` 입니다.

#### [tofable-kit](https://github.com/treylom/tofu-harness)
저장소와 플러그인 이름은 `tofu-harness` 입니다(옛 이름 tofable). Claude Code의 설치 이름만 `tofable-kit` 이고, Codex에서는 `tofu-harness` 입니다.
에이전트 작업 규칙과 검증 장치를 갖추고 점검해 주는 도구입니다.
설치 뒤 명령은 `/tofu-harness:tofable` 처럼 `tofu-harness:` 로 시작합니다. `/prompt` 가 있으면 함께 쓰고, 없으면 기본 프롬프팅으로 동작합니다.

### 에이전트 팀 · 작업 환경

아래 도구 묶음은 작업 환경 설정을 함께 바꿉니다.

#### [tofu-at](https://github.com/treylom/tofu-at)
복잡한 작업을 에이전트 팀으로 나누고 실행 흐름을 잡아 주는 도구입니다.

#### [thiscode](https://github.com/treylom/ThisCode)
Claude Code 작업 환경(Discord·Slack 봇, 다중 터미널 tmux, 자동 실행 훅, 운영 규칙)을 한 번에 설정해 주는 도구 묶음입니다.
설치하면 훅이 함께 들어옵니다. 훅은 Discord 봇 세션(`DISCORD_STATE_DIR` 이 있는 세션)에서만 동작하고, 그 밖의 세션에서는 아무 일도 하지 않습니다.

#### [thiscodex](https://github.com/treylom/ThisCodex)
Codex CLI 에이전트를 Claude Code 봇처럼 운영하게 해 주는 도구 묶음입니다. 페르소나·Obsidian 볼트 규칙·다중 에이전트 협업 규칙을 담았습니다.
thiscode와 함께 쓰면 Claude·Codex 혼성 팀을 만들 수 있습니다.

- **Codex CLI용이라 Claude Code 목록에서는 뺐습니다.** 자동 실행(훅)이 Codex 전용 경로 변수를 쓰기 때문에, Claude Code에서는 세션을 열거나 메시지를 보낼 때 오류가 납니다(2.1.346에서 확인).
- 전에 Claude Code에 설치하셨다면 `claude plugin uninstall thiscodex@tofukyung-plugins --keep-data` 로 지우세요.
- Codex에 설치하면 스킬이 정상 등록됩니다. 플러그인 설치만으로 훅과 봇이 동작하는지는 확인하지 않았습니다. 봇 설정은 저장소 안내를 따르세요.

#### [tofu-hostinger](https://github.com/treylom/tofu-hostinger)
Hostinger VPS에 Claude Code 봇을 올리는 과정을 한 단계씩 안내해 주는 도구입니다.
자동 설치가 아닙니다. 사람이 명령을 실행하면 결과를 읽고 다음 단계를 알려 줍니다.

## 다른 방법으로 설치하는 것

아래는 이 마켓플레이스에 없습니다. 저장소의 안내를 따라 설치합니다. 여기서 켠 자동 업데이트는 적용되지 않습니다.

- [mod-for-slack](https://github.com/treylom/mod-for-slack) — Slack에서 Claude Code 봇과 함께 일하는 도구. 저장소를 내려받아 설치 스크립트를 실행합니다.

## 시너지 가이드

### 1. 프롬프트 → 지식 → 글쓰기
새 주제를 빠르게 콘텐츠로 만들고 싶을 때 맞는 조합입니다.
[prompt-engineering-skills](https://github.com/treylom/prompt-engineering-skills)로 조사 프롬프트와 질문 구조를 먼저 설계하고, [km](https://github.com/treylom/knowledge-manager)으로 필요한 자료를 모아 정리한 뒤, [clone-n-write](https://github.com/treylom/clone-n-write)로 초안을 내 문체에 맞게 완성합니다.

### 2. 학습 → 스킬 제작 → 팀 운영
Claude Code를 배우는 단계에서 실제 운영 단계까지 올라가고 싶을 때 맞는 조합입니다.
[lesson](https://github.com/treylom/lesson-skill)으로 사용 감각을 익히고, [skills-2.0-upgrade](https://github.com/treylom/skills-2.0-upgrade)로 내가 만든 스킬을 점검한 다음, [tofu-at](https://github.com/treylom/tofu-at)으로 여러 에이전트를 묶어 운영합니다.

### 3. 글 → 음성 → 보관
텍스트를 음성 파일과 자료 보관까지 연결하고 싶을 때 맞는 조합입니다.
[clone-n-write](https://github.com/treylom/clone-n-write)로 글의 메시지와 문체를 먼저 다듬고, [qwen3-tts-claude-skill](https://github.com/treylom/qwen3-tts-claude-skill)로 음성 버전을 만든 뒤, [km](https://github.com/treylom/knowledge-manager)으로 원고와 참고 자료를 함께 정리합니다.

### 4. 조사 → 지식 정리
깊이 있는 조사 결과를 체계적으로 남기고 싶을 때 맞는 조합입니다.
[ouroboros](https://github.com/treylom/ouroboros/tree/km-main)의 SearchFlow로 근거가 달린 보고서를 만들고, [km](https://github.com/treylom/knowledge-manager)으로 출처 자료와 분석을 Obsidian에 정리한 뒤, [clone-n-write](https://github.com/treylom/clone-n-write)로 독자에게 맞는 글로 바꿉니다.

### 5. 작업 환경 → 에이전트 팀
여러 에이전트가 함께 일하는 환경을 만들고 싶을 때 맞는 조합입니다.
[thiscode](https://github.com/treylom/ThisCode)로 Claude Code 운영 환경을 설정하고, [thiscodex](https://github.com/treylom/ThisCodex)로 Codex 에이전트를 같은 규칙 아래 합류시킨 뒤, [tofu-at](https://github.com/treylom/tofu-at)으로 작업을 나눠 실행합니다.

## Requirements

- Claude Code, ChatGPT (Codex CLI), ChatGPT Work에서 이 저장소를 마켓플레이스로 등록해 설치할 수 있습니다.
- Windows 환경에서는 WSL2 사용을 권장합니다.

## Contributing

새 플러그인을 추가하거나 기존 설명을 다듬고 싶다면 PR로 제안해 주세요.
저장소 구조와 메타데이터 형식은 [`docs/plugin-standard.md`](docs/plugin-standard.md)를 기준으로 맞추면 됩니다.

## License

MIT
