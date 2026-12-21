# awwsome/skills

에이전트용 개인 스킬을 모은 저장소입니다.

| 스킬 | 하는 일 | 켜는 말 |
|---|---|---|
| `adhd-mode` | 사용자가 앞선 대화를 거의 기억하지 못한다고 보고, 의견이나 결정을 묻는 질문을 맥락 없이 읽어도 고를 수 있는 "결정 카드"(추천 선택지 포함)로 씁니다. 진행 보고는 짧게 씁니다. | "adhd 모드", `/adhd` |
| `oc` | 세션을 오케스트레이터로 돌립니다. 모든 작업을 자식 에이전트에 맡기고 본인은 사용자 응대를 위해 비워 둡니다. 자식은 필요하면 손자 에이전트를 만듭니다. | `oc` 한 단어, "오케스트레이터 모드", `/oc`, 브랜치 모드는 `oc 브랜치 <이름>` |
| `liftoff` | 자리를 뜰 때 부릅니다. 하던 일을 짧은 인수인계 메모로 서버에 남기고 메신저(디스코드 등)에 "메모 여기 있어요" 한 줄을 보낸 뒤, 돌아올 때까지 맡긴 작업의 끝남·실패·질문을 메신저로 받게 "자리 비움"을 켭니다. | `/liftoff`, "자리 비울게" |
| `land` | 자리에 돌아와 부릅니다. 떠난 뒤 바뀐 것(T3 스레드, 메신저 대화, 메모)만 한 화면으로 리캡하고, 메신저에서 받은 답을 해당 작업 스레드에 넘기고, 메신저 알림을 끕니다. | `/land`, "자리 왔어" |

`oc`를 켜면 `adhd-mode`도 같이 켜집니다("adhd 없이"라고 하면 빼고 켭니다). `oc`가 자식의 질문을 모아 물을 때 `adhd-mode`의 결정 카드 형식을 씁니다. "adhd 꺼"로 adhd만 꺼도 `oc`는 남습니다.

`oc`에는 모드가 둘 있습니다. **일반 모드**(`oc`)는 대화하는 스레드를 main 기준에 두고, 파일을 고치는 자식은 필요하면 각자 워크트리를 만들어 일한 뒤 차례로 합칩니다. **브랜치 모드**(`oc 브랜치 <이름>`)는 정한 브랜치 하나 안에서만 일합니다. 모든 자식이 그 브랜치 체크아웃 하나를 같이 쓰고 파일을 나눠 맡습니다. 이름 없이 `oc 브랜치`라고 하면 무슨 일인지 묻고 브랜치 이름을 지어 원격 기본 브랜치 최신판에서 만듭니다. 프로젝트 지침이 브랜치나 워크트리를 막으면 그 규칙이 우선합니다.

`oc`가 켜져 있는 동안 모든 답 맨 위에 "우주 관제실" 상태 줄이 붙습니다. 🛰️는 오케스트레이터 모드이고, 뒤에 지금 상태가 붙습니다.

```
🛰️ ORCH ｜ 📡 2/4 · 🔀 1
```

| 이모지 | 뜻 | 이모지 | 뜻 |
|---|---|---|---|
| 🚀 | 위임 발사 | 🏁 | 완료 |
| 🛸 | 중간 관리자 | 💥 | 실패 |
| 📡 | n/m 수신 중 | 🗒️ | 임무 보고 |
| 🔀 | 모델 변경 | 🧭 | 오케스트레이터 의견 |
| 📞 | 먼저 묻는 질문 | 🌙 | 자리 비움(`/liftoff` 뒤 `/land` 전까지) |

## 설치

### 1. Claude Code 플러그인 (스킬 + `/adhd` 명령 + 상기 훅)

```bash
claude plugin install awwsome-skills --marketplace awwsome/skills
```

`--marketplace` 옵션이 없는 예전 Claude Code에서는 두 단계로 나눕니다.

```bash
claude plugin marketplace add awwsome/skills
claude plugin install awwsome-skills@awwsome
```

한 프로젝트에만 넣으려면 그 프로젝트 폴더에서 `--scope local`을 붙입니다. 설치한 뒤 새 세션을 열거나, 열려 있는 세션에서 `/reload-plugins`를 실행합니다.

플러그인으로 설치하면 이름 앞에 플러그인 이름이 붙습니다. 스킬은 `awwsome-skills:adhd-mode`, `awwsome-skills:oc`, 명령은 `/awwsome-skills:adhd`입니다. 평소처럼 "adhd 모드 켜"라고 말해도 되고, `oc` 한 단어만 보내도 `awwsome-skills:oc`가 켜집니다. 문장 속에 섞인 oc는 호출로 보지 않습니다.

### 2. 여러 에이전트에 스킬 파일만 (`npx skills`)

[skills CLI](https://github.com/vercel-labs/skills)로 Claude Code, Codex, Cursor 등 설치된 에이전트의 스킬 폴더에 넣습니다.

```bash
npx skills add awwsome/skills -g
```

질문 없이 모든 스킬을 모든 에이전트에 넣으려면 `npx skills add awwsome/skills -g --all`, 하나만 넣으려면 `--skill adhd-mode`처럼 이름을 줍니다. `-g`를 빼면 지금 폴더(프로젝트)에만 들어갑니다.

이 방법은 **스킬 파일(`SKILL.md`)만** 설치합니다. `/adhd` 명령과 adhd 상기 훅은 들어가지 않습니다. 훅이 없으면 긴 대화나 대화 요약(compact) 뒤에 에이전트가 모드를 잊을 수 있습니다. 필요하면 아래 "훅 직접 등록"을 따릅니다.

### 3. 여러 머신에서 이 저장소를 정본으로 (git clone + 심링크)

머신마다 저장소를 받고, 에이전트 공용 스킬 폴더(`~/.agents/skills`)에 심링크를 겁니다. Claude Code의 `~/.claude/skills`도 같은 곳을 가리키게 합니다. 이렇게 두면 어느 머신에서 스킬을 고쳐도 git 작업 폴더가 바로 바뀌고, push만 하면 다른 머신에 퍼집니다.

```bash
git clone https://github.com/awwsome/skills.git ~/Documents/GitHub/skills
mkdir -p ~/.agents/skills ~/.claude/skills
for s in oc adhd-mode liftoff land; do
  ln -sfn ~/Documents/GitHub/skills/skills/$s ~/.agents/skills/$s
  ln -sfn ../../.agents/skills/$s ~/.claude/skills/$s
done
```

`npx skills`로 먼저 넣은 적이 있으면 그 복사본 폴더를 지우고 위 링크를 겁니다. 그대로 두면 `npx skills update`가 링크를 복사본으로 덮을 수 있으니 `~/.agents/.skill-lock.json`에서 해당 스킬 항목도 지웁니다.

## 쓸 때마다 최신판으로

모든 스킬은 본문 맨 앞의 "시작 전: GitHub 최신판 받기" 명령부터 실행합니다. git으로 받은 폴더면 `git pull --ff-only`, 복사본이면 GitHub의 SKILL.md를 내려받아 덮어씁니다. 바뀌었으면 새 판을 다시 읽고 따릅니다. 새 스킬을 이 저장소에 더할 때도 같은 절을 맨 앞에 넣습니다.

## 전제 조건

- `liftoff`·`land`는 메모를 어디 두고 알림을 어떻게 보낼지 설정 파일(`~/.config/land-liftoff/config.json`, 또는 환경변수 `LAND_LIFTOFF_CONFIG`가 가리키는 파일)에서 읽습니다. 설정은 셸 명령 세 개(`liftoff`·`land`·`status`)와 로컬 메모 폴더(`memoFallbackDir`), 사람이 읽을 위치 안내(`where`)입니다. 명령이 돌려줄 JSON 모양은 각 SKILL.md에 있습니다. 설정이 없으면 로컬 메모와 T3 리캡만 합니다. 예시는 nexus 레포 `ops/land-liftoff.config.example.json`입니다.

  ```json
  {
    "liftoff": "curl -fsS -X POST -H 'content-type: text/markdown' --data-binary @{memo} https://<서버>/api/away/liftoff",
    "land": "curl -fsS -X POST https://<서버>/api/away/land",
    "status": "curl -fsS https://<서버>/api/away/status",
    "memoFallbackDir": "~/.local/state/land-liftoff",
    "where": "메모·알림·메신저 에이전트가 어디 있는지 한 줄"
  }
  ```
- `land`·`liftoff`는 T3 Code의 `t3_thread_list`·`t3_environment_links`·`t3_thread_read`·`t3_pending_request`·`t3_thread_send`가 있으면 그것으로 스레드를 모으고 답을 넘깁니다. 없으면 대화에서 아는 것과 설정 명령의 결과만 씁니다.
- `oc` 스킬은 T3 Code의 `delegate_task`, `orchestrator_capabilities` 같은 오케스트레이션 도구가 있다고 전제합니다. 이 도구가 없는 환경에서는 위임 규칙을 그대로 따를 수 없습니다.
- adhd 상기 훅은 `python3`(표준 라이브러리만 사용)가 필요합니다.
- `adhd-mode`의 그림 규칙은 T3 Code의 `html_preview`·`html_render` 도구가 있으면 쓰고, 없으면 코드 블록 그림으로 대신합니다.

## adhd 상기 훅

`hooks/adhd-mode-reminder.py`는 매 턴(`UserPromptSubmit`)과 대화 요약 직후(`SessionStart`의 `compact`)에 돕니다. 대화 기록(transcript)에서 adhd 모드를 켠 기록과 끈 기록 중 마지막 것을 보고, 켜져 있을 때만 짧은 상기 문구를 넣습니다. 꺼져 있으면 아무것도 출력하지 않고, 어떤 오류가 나도 조용히 끝납니다.

### 훅 직접 등록 (`npx skills`로 설치한 경우)

이 저장소의 `hooks/adhd-mode-reminder.py`를 원하는 곳(예: `~/.claude/hooks/`)에 복사하고, `~/.claude/settings.json`의 `hooks`에 아래를 넣습니다. 이미 다른 훅이 있으면 배열에 덧붙입니다.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "python3 -I \"$HOME/.claude/hooks/adhd-mode-reminder.py\"", "timeout": 5 }] }
    ],
    "SessionStart": [
      { "matcher": "compact", "hooks": [{ "type": "command", "command": "python3 -I \"$HOME/.claude/hooks/adhd-mode-reminder.py\"", "timeout": 5 }] }
    ]
  }
}
```

플러그인으로 설치했다면 이 단계는 필요 없습니다. 두 방법을 함께 쓰면 상기 문구가 두 번 들어갑니다.

## 끄기

- adhd 모드: "adhd off", "adhd 꺼", `/adhd off`(플러그인은 `/awwsome-skills:adhd off`). 에이전트가 "adhd 모드를 껐어요."로 답하면 훅도 상기를 멈춥니다.
- oc 모드: "오케스트레이터 모드 끝". 돌고 있는 위임이 있으면 계속 둘지 멈출지 묻습니다.
- 플러그인 자체를 끄거나 지우기:

  ```bash
  claude plugin disable awwsome-skills@awwsome
  claude plugin uninstall awwsome-skills@awwsome
  ```

- `npx skills`로 넣은 스킬 지우기: `npx skills remove adhd-mode oc -g`

## 라이선스

MIT
