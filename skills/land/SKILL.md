---
name: land
description: 사용자가 자리에 돌아와 앉을 때 부른다. /liftoff 시각 뒤에 바뀐 것만(T3 스레드 - 이 맥과 연결된 다른 맥 포함, 메신저 대화, 인수인계 메모) 모아 한 화면 리캡으로 보여 주고, 메신저에서 받은 답을 해당 작업 스레드에 넘기고, 메신저 알림 전달을 끈다. 사용 시점 - "/land", "land", "랜드", "자리 왔어", "돌아왔어 리캡", "자리 비움 꺼". 떠날 때는 liftoff 스킬.
---

# 복귀 리캡 (/land)

사용자가 자리에 돌아왔다. 사용자는 떠나기 전 대화를 거의 기억하지 못한다고 본다. 목표는 **한 화면만 읽고 지금 무엇을 하면 되는지 알게 하는 것**이다. 떠난 뒤 바뀐 것만 다룬다.

## 시작 전: GitHub 최신판 받기

이 스킬의 정본은 GitHub `awwsome/skills`다. 불러올 때마다 본문을 따르기 전에 아래 명령부터 실행한다. `<스킬 폴더>`는 이 SKILL.md가 있는 폴더다(Claude Code에서는 스킬을 불러올 때 알려 주는 Base directory).

```bash
f="$(realpath "<스킬 폴더>/SKILL.md")"; d="$(dirname "$f")"; h="$(shasum "$f")"
if git -C "$d" rev-parse --git-dir >/dev/null 2>&1; then git -C "$d" pull --ff-only -q
else curl -fsSL https://raw.githubusercontent.com/awwsome/skills/main/skills/land/SKILL.md -o "$f.new" && mv "$f.new" "$f"; fi
[ "$h" = "$(shasum "$f")" ] && echo "최신판 그대로" || echo "새 판으로 바뀜"
```

- "새 판으로 바뀜"이 나오면 SKILL.md를 다시 읽고 새 판을 따른다.
- 네트워크 오류나 pull 충돌로 실패하면 지금 판으로 계속하고, 실패했다는 사실만 한 줄로 알린다.

## 설정

`liftoff` 스킬과 같은 파일을 쓴다. 위치는 환경변수 `LAND_LIFTOFF_CONFIG`, 없으면 `~/.config/land-liftoff/config.json`. 이 스킬이 쓰는 키:

- `land`: 리캡 재료를 받고 자리 비움을 끄는 셸 명령. 표준 출력 JSON:
  ```json
  {
    "ok": true, "wasAway": true, "since": "<떠난 시각 ISO>", "landedAt": "…", "minutes": 312,
    "memo": { "path": "…", "text": "<메모 마크다운>" },
    "notifications": [ { "at": "…", "kind": "t3-done|t3-failed|t3-question|ops|capture|away", "title": "…", "text": "…", "via": "discord|push|none", "ok": true, "context": {} } ],
    "questions": [ { "ref": "q1", "threadId": "…", "environmentId": "…", "requestId": "…", "title": "…", "question": "…", "answers": [ { "text": "…", "at": "…" } ] } ],
    "discord": { "messages": [ { "at": "…", "from": "user|agent", "text": "…" } ], "truncated": false },
    "t3": { "lastOkAt": "…", "failures": 0, "lastError": null }
  }
  ```
- `status`: `land`가 실패할 때 읽기만 하는 명령(자리 비움을 끄지 않는다).
- `memoFallbackDir`: 서버에 닿지 않을 때 메모를 찾을 이 맥의 폴더.

설정이 없으면 `memoFallbackDir` 기본값(`~/.local/state/land-liftoff`)의 최신 메모 `left_at`을 기준 시각으로 T3 리캡만 한다.

## 할 일

1. **최신판 받기**와 **설정 읽기**.
2. **`land` 명령을 실행한다**(Bash, 30초 안). JSON의 `since`가 기준 시각이다.
   - 실패하면 `status`를 한 번 부른다. 그것도 실패하면 `memoFallbackDir`의 최신 메모 frontmatter `left_at`을 기준으로 삼고, 리캡 맨 끝에 `⚠️ 서버에 닿지 않아 메신저 대화를 못 봤고 알림 전달도 아직 켜져 있어요. 서버가 돌아오면 /land 를 한 번 더 불러 주세요.`를 쓴다.
   - `wasAway: false`면 이미 꺼져 있던 것이다. 그래도 `since`(마지막 떠난 시각)부터 리캡하고 첫 줄에 "(자리 비움은 이미 꺼져 있었어요)"를 붙인다.
3. **T3 변화를 모은다.** T3 Code 도구가 있을 때.
   - `t3_thread_list`(`allProjects: true`, `includeSubagents: true`, `limit: 50`)를 이 맥에서, 그리고 `t3_environment_links` 중 `reachable`인 맥마다 `environmentId`를 넣어 부른다. 응답은 최근순이니 `updatedAt < since`인 스레드가 나올 때까지만 `cursor`로 더 받는다. 닿지 않는 맥은 "<이름> 맥에 닿지 않음" 한 줄로 남긴다.
   - `updatedAt ≥ since`인 스레드만 본다. 지금 이 스레드는 뺀다. 정리(settled)된 스레드도 넣되 "정리됨"으로 표시한다.
   - 나누기: `completed`·`idle`이고 `pendingBackgroundTasks`가 없으면 **끝남**, `failed`·`interrupted`·`cancelled`는 **실패**, `running` 등은 **아직 도는 중**(개수만), `waiting`은 하위 작업 기다림이라 하위 스레드로 본다. 열린 선택지 질문(`t3_pending_request` list)이 있거나 마지막 어시스턴트 메시지가 사용자에게 묻는 말이면 **정할 일**.
   - 최상위 스레드(`parentThreadId` 없음)의 끝남·실패·정할 일은 `t3_thread_read`(`limit: 2`, `maxCharsPerItem: 1500`)로 마지막 메시지를 읽어 한 줄로 줄인다.
   - 하위 스레드(`parentThreadId` 있음)는 **읽지 않는다.** 하위 스레드의 마지막 결과를 읽으면 T3가 "전달됨"으로 처리해 부모 오케스트레이터가 결과를 못 받을 수 있다. 제목과 상태만 쓰고 부모 아래로 묶는다. 내용은 부모 스레드의 마지막 메시지에서 찾는다. 하위 스레드는 결과가 부모에게 가면 T3가 저절로 정리(settled)하니 정리됨이어도 빼지 않는다.
4. **메신저에서 받은 답을 넘긴다.** `questions[]` 중 `answers`가 있는 것마다:
   - 그 스레드가 아직 그 질문을 기다리는지 먼저 본다. 질문 뒤에 사용자가 T3에서 이미 답했으면 넘기지 않고 "이미 T3에서 답함"으로 적는다.
   - `requestId`가 있고 그 요청이 아직 열려 있으면 `t3_pending_request`(`action: "read"`)로 질문과 선택지를 읽고, 답을 선택지에 맞춰 `action: "respond"`로 보낸다. 선택지와 분명히 맞지 않으면 보내지 않고 정할 일 카드로 올린다.
   - 아니면 `t3_thread_send`(`mode: "auto"`, `environmentId` 포함)로 보낸다. 본문: `디스코드에서 받은 답(<ref>, <시각>): <답>`.
   - 보낸 결과(보냄·건너뜀·실패와 이유)를 리캡 "메신저에서"에 적는다.
5. **메신저 대화를 요약한다.** `discord.messages`에서 위 4에 쓴 답은 빼고, 사용자가 묻거나 시킨 것과 에이전트가 한 일만 1-3줄로 줄인다. 메신저 세션은 읽어서 요약만 한다. 옮기거나 멈추지 않는다.
6. **메모와 맞춰 본다.** 메모 "돌고 있는 일" 중 3에서 끝남·실패로 안 나온 것은 "아직 도는 중"에 넣고, "기다리는 결정" 중 아직 안 정해진 것은 정할 일 카드 후보로 넣는다.
7. **리캡을 쓴다.** 아래 형식, 한 화면(카드 빼고 25줄 안).

## 리캡 형식

```
🛬 09:30-15:12 (5시간 42분) 사이에 바뀐 것 · 정할 일 2개(맨 아래)
✅ 끝난 일 3
- 콘텐츠 DB 2단계 조사 — 갈무리를 DB 로 옮기는 순서 정리 끝 [스레드 link]
- …
❌ 실패한 일 1
- 크리에이터 발굴 — 로그인 세션 끊김. 서버맥에서 다시 로그인하면 돼요
⏳ 아직 도는 중 2 · T3 에 닿지 않은 시간 있음(메인맥 잠자기)
💬 메신저에서
- 12:10 "발굴 왜 실패했어?" → 에이전트가 로그를 보고 세션 끊김이라고 답함
- q1 답 "A로" → 콘텐츠 DB 스레드에 넘김 ✅

### ✅ 결정 1. ~할까요?
(adhd-mode 결정 카드 형식)
```

- 순서는 **끝난 일 → 실패한 일 → 아직 도는 중 → 메신저에서 → 정할 일(결정 카드)** 이다. 비어 있는 묶음은 줄째 뺀다.
- 묶음마다 5개까지 쓰고 나머지는 "외 N개". 물으면 보여 준다.
- 한 줄은 "무엇이 달라졌나"를 쓴다. "작업 완료"가 아니라 "조사 끝: 3단계 순서 정리됨"처럼.
- 스레드는 도구가 준 `link`를 그대로 붙인다.
- 정할 일은 `adhd-mode`의 결정 카드 형식(무슨 일이냐면·왜 지금·선택지(추천 먼저)·안 정하면)으로, 최대 3개. 넘치면 "이건 추천대로 할게요: ~"로 넘기되 실제로 넘길 수 있는 것만. 카드의 답은 사용자가 이 스레드에서 하고, 받으면 해당 스레드에 넘긴다.
- 정할 일이 없으면 사용자가 바로 할 수 있는 다음 행동 하나로 끝낸다.
- 알림 장부(`notifications`)는 리캡 재료일 뿐 그대로 옮겨 적지 않는다. `ops`·`capture` 알림(자동화·갈무리 실패)은 "실패한 일"에 한 줄씩 넣는다.

## 다른 모드와 함께 쓰기

- `oc`가 켜져 있으면 답 맨 위에 `oc`의 상태 줄을 붙이되, 자리 비움을 끄는 이 답부터 상태 줄의 `🌙 자리 비움`을 뗀다. 리캡을 쓰는 일은 오케스트레이터가 직접 해도 되는 "이미 받은 결과를 정리해 답하는 일"로 본다. 답 넘기기도 직접 한다(도구 호출 몇 번).
- `adhd-mode`가 꺼져 있어도 정할 일은 결정 카드 형식을 쓴다. 이 스킬은 앞 대화를 기억하지 못하는 사람을 전제로 한다.
