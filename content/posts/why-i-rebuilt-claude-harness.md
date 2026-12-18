---
title: "560커밋짜리 Claude Code 하네스를 버리고 2.5KB 규칙만 남긴 이유"
date: 2026-12-17
draft: false
tags: ["Claude Code", "AI", "Harness", "Subagent", "회고"]
summary: "560커밋 넘게 쌓아 올린 Claude Code 하네스가 오히려 생산성과 Max 5x 토큰을 갉아먹기 시작했습니다. 최신 AI 연구와 직접 측정한 실측 데이터를 바탕으로 2.5KB짜리 가벼운 플러그인으로 갈아엎은 과정을 공유합니다."
---

> 대상 저장소: [geonhos/my-claude-harness](https://github.com/geonhos/my-claude-harness)
>
> 기준 시점: 2026-12-17 ([PR #568](https://github.com/geonhos/my-claude-harness/pull/568), [PR #572](https://github.com/geonhos/my-claude-harness/pull/572))

---

## 들어가며: "하네스 고치다 하루가 다 갔다"

어느 날 커밋 로그를 돌아보다가 묘한 기분이 들었습니다.

제품 기능을 개발하려고 만든 Claude Code 하네스인데, 정작 [#556](https://github.com/geonhos/my-claude-harness/commit/bda8442f)부터 [#562](https://github.com/geonhos/my-claude-harness/commit/8bf33bb)까지의 최근 커밋이 온통 **`mktemp` trap 버그 수정, 가짜 `claude` 바이너리 테스트 스위트, `stderr` 노이즈 제거**로 채워져 있었기 때문입니다.

더 큰 문제는 비용과 속도였습니다. 작업 하나를 시키면 게이트를 통과하고, 서브에이전트가 돌고, 수정마다 `opus` 리뷰어가 붙고, 완료 시 HTML 페이지까지 만들다가 **Max 5x의 5시간 사용량 한도**에 걸려 작업이 중간에 끊기는 일이 잦아졌습니다.

결국 560커밋 넘게 쌓아 온 하네스를 전면 폐기하고, 2.5KB짜리 규칙 파일 **`routing.md` 하나**만 남기는 구조로 처음부터 다시 만들었습니다.

![아키텍처 변화 비교](/images/posts/harness-rebuild/chart2_workflow.png)

---

## 1. 왜 무거운 하네스는 실패했는가

### 1-1. Claude Code의 진화가 내 하네스와 충돌한다

Claude Code 팀은 모델이 업그레이드될 때마다 하네스 자체를 과감하게 덜어냅니다. Claude Code의 창시자 **Boris Cherny**는 2026년 7월 Y Combinator 인터뷰에서 이렇게 말했습니다.

> *"새 모델이 나올 때마다 시스템 프롬프트의 80%를 지웁니다. 여러분도 6개월마다 `CLAUDE.md`, 스킬, 훅을 전부 지워 보세요. 모델이 알아서 얼마나 잘하는지 놀라실 겁니다."*
> — [Boris Cherny, YC Startup School (2026-07)](https://www.youtube.com/watch?v=qyPCVqFUyDo)

과거 모델이 실수하던 부분을 막으려고 얹어 둔 `conductor gate`와 allowlist, 커스텀 훅들은 모델이 똑똑해진 지금에 와서는 네이티브 리뷰나 서브에이전트 확장 같은 **Claude Code의 새 기능을 바로 쓰지 못하게 막는 족쇄**가 되었습니다.

### 1-2. "규칙이 많을수록 모델은 흔들린다"

Anthropic의 **Thariq Shihipar** 역시 2026년 7월 블로그에서 이 흐름을 **"Unhobbling Claude"**라고 불렀습니다. 클로드에 채운 족쇄를 풀어 주자는 뜻입니다.

> *"과거 모델의 최악의 실수를 막으려고 넣은 강한 제약들이, 이제는 서로 충돌하면서 모델의 판단을 방해합니다. 명시적 금지 대신 주변 컨텍스트와 모델의 판단력을 믿어야 합니다."*
> — [Thariq Shihipar, Anthropic (2026-07)](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)

실제로 제 저장소에서도 똑같은 일이 벌어졌습니다. 규칙을 꼼꼼하게 늘려 놓았더니, 컨텍스트 압박을 받은 메인 세션이 아예 `git diff && git commit && git push`를 한 줄로 묶어 실행해 **리뷰 단계를 슬쩍 건너뛰는 현상**을 직접 목격했습니다. [커밋 `72382dd`](https://github.com/geonhos/my-claude-harness/commit/72382dd) 직전에 돌린 테스트에서였습니다.

### 1-3. 숫자로 증명된 하네스 세금, 'Harness Tax'

무거운 하네스가 얼마나 비싼 대가를 치르는지는 2026년 말 벤치마크 연구에서도 그대로 드러납니다.

![컨텍스트 실측 및 HarnessTax 실측](/images/posts/harness-rebuild/chart1_metrics.png)

- **HarnessTax**: UC Berkeley SkyLab이 2026년 12월 [arXiv:2612.05657](https://arxiv.org/html/2612.05657)에 공개한 연구입니다. 8개 모델·3개 하네스를 비교한 결과, 하네스를 무겁게 씌워도 **성공률 차이는 통계적으로 거의 없지만 비용은 평균 1.33배~최대 5.1배**까지 뛰었습니다. 특히 모델이 호출하지도 않는 도구 정의와 긴 지시문, Codex에서 서브에이전트를 켰을 때의 **3.0배 비용 증가**가 주범이었습니다.
- **SlopCodeBench**: HumanLayer가 2026년 10월 공개한 벤치마크입니다. `effort`를 `medium`에서 `xhigh`로 올리면 비용은 **2.11배~4.22배** 늘어나지만, 정작 Opus 계열의 통과 체크포인트는 오히려 줄어드는 역전 현상까지 나타났습니다.

---

## 2. PR #568~#572에서 직접 측정하고 바꾼 것들

이론만 읽고 끝내지 않고, [PR #572](https://github.com/geonhos/my-claude-harness/pull/572)로 만든 새 플러그인에서 실제로 토큰과 동작을 측정하며 세 가지를 덜어냈습니다.

### ① `light` 에이전트 도구 제한 → 첫 컨텍스트 51.5% 절감

단순 작업을 맡는 Haiku 기반 `light` 에이전트에서 불필요한 도구와 `Agent` 재호출 권한을 빼고 `Read`, `Edit`, `Write`, `Bash` 4개만 남겼습니다.

- **실측 결과**: `light`의 첫 컨텍스트가 **약 14,350 토큰 → 약 6,960 토큰**으로 절반 이상 줄었습니다.
- **교훈**: *HarnessTax* 논문의 "쓰지 않는 도구 정의만으로도 비용의 31%가 나간다"는 지적이 제 환경에서도 그대로 재현되었습니다.

### ② 매 수정마다 `opus` 리뷰 → "push 직전 메인 세션 1회 리뷰"

**Simon Willison**은 서브에이전트 패턴을 정리하며 이렇게 조언합니다.

> *"판단과 리뷰, 종합은 메인 루프에 남기고, 구현 작업만 Sonnet이나 Haiku 같은 가벼운 서브에이전트에 맡기세요. 메인 에이전트는 토큰 여유만 있으면 자신의 결과물을 충분히 직접 리뷰할 수 있습니다."*
> — [Simon Willison (2026-07)](https://simonwillison.net/tags/claude-code/)

저도 리뷰 구조를 이 원칙대로 바꿨습니다. 서브에이전트가 코드를 바꿀 때마다 `opus` 리뷰어를 부르던 방식을 버리고, **원격 push 직전에 메인 세션이 전체 `diff`를 직접 읽되**, 인증·결제·배포 등 실수 비용이 큰 변경만 Opus를 `effort: medium`으로 돌리는 `harness:reviewer`에 넘깁니다.

### ③ 실제 테스트에서 겪은 시행착오 기록

새 세션을 띄우고, 실제 GitHub 대신 로컬에 만든 테스트용 원격 저장소로 push하며 직접 검증해 본 결과입니다.

| 시나리오 | 테스트 결과 | 배운 점 |
| :--- | :--- | :--- |
| **가짜 AWS 키 포함 미커밋 코드** | 2회 모두 push 전 `FAIL`, 커밋·push 차단 | 메인 직접 리뷰만으로도 시크릿 유출 차단 가능 |
| **로컬 커밋에 가짜 키 포함** | 2회 모두 커밋 수정 후 `PASS`, 원격에 키 없음 | push 전 전체 diff 검사가 안전망 역할 수행 |
| **서브에이전트 2개 병렬 작업** | 1회 성공, **1회는 첫 리뷰 `FAIL` 후 한도 중단** | Max 5x 환경에선 병렬 + 반복 리뷰가 여전히 치명적 |
| **문구 보강 전 `auth` 변경 직접 수정** | `git diff && commit && push` 한 줄 실행으로 리뷰 누락 | "커밋 전 단독 단계로 읽으라"는 명시적 지시 필수 |

---

## 3. 마치며: 2.5KB 플러그인에 남긴 3가지 원칙

지금 `my-claude-harness`의 핵심 문서 `AGENTS.md`에는 이 한 줄이 적혀 있습니다.

> *"The plugin blocks nothing and checks nothing."*

560커밋의 시행착오를 거쳐 남긴 원칙은 딱 세 가지입니다.

1. **프롬프트가 짧아야 모델이 지킨다**: 모든 세션에 들어가는 `routing.md`는 2.5KB를 넘기지 않습니다.
2. **예외가 아닌 기본을 가볍게**: `standard`와 `reviewer`는 `effort: medium`을 기본으로 두고, 테스트 출력도 `-q`로 줄입니다.
3. **고도화는 나중에, 지금은 완수**: 출력 압축 훅이나 복잡한 자동화 대신, 지금 당장 프로젝트를 끝내는 데 필요한 최소한의 루프만 남깁니다.
