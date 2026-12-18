---
title: "Claude Code 업데이트 핵심 정리 (v1.0 ~ v2.1.352)"
date: 2026-12-18
draft: false
tags: ["Claude Code", "Anthropic", "AI", "CLI", "Changelog"]
summary: "Claude Code의 주요 업데이트를 버전별로 핵심만 추려 정리합니다. 모델 업그레이드, 신규 기능, 플랫폼 지원 등 메이저 변경사항을 v2.1.352 기준으로 한눈에 볼 수 있습니다."
---

> 원본: [anthropics/claude-code CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
>
> 마지막 업데이트: 2026-12-18, v2.1.352 기준

---

## v2.1.153~v2.1.352 한눈에 보기

- **모델 세대 교체**: Opus 4.8 다음으로 Fable 5, Sonnet 5, Opus 5가 나왔고, 이어서 Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2까지 나왔습니다. 5세대 모델은 모두 1M 컨텍스트를 지원합니다.
- **에이전트 운영**: 동적 워크플로, `/fork` 백그라운드 세션, 세션 간 `SendMessage`, 자체 호스팅 러너가 더해졌습니다.
- **auto 모드 기본화**: v2.1.284부터는 권한 모드를 정하지 않으면 auto 모드로 시작합니다. 이어서 `/auto-mode-setup`이 생기고 클라우드 프로바이더 지원도 넓어졌습니다.
- **확장성**: Claude Mods, Code Mode, MCP 서버 스킬과 이벤트 구독, 모델 전환 hook이 생겼습니다.
- **코드 리뷰**: `/code-review`에 `--max-findings`, `--stack`이 붙었고, `/eval-builder`로 과거 PR을 대상으로 리뷰 품질을 검증할 수 있습니다.

---

## 모델 업그레이드 이력

| 버전 | 모델 변경 |
|------|----------|
| [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) | Microsoft Foundry 기본 모델을 **Sonnet 5.5**로 변경, Foundry에서 Sonnet 4·Opus 4·Opus 4.1 퇴출 처리 |
| [v2.1.321](https://github.com/anthropics/claude-code/releases/tag/v2.1.321) | **Claude Fable 5.2** 출시, 기본 Fable 모델 · 1M 컨텍스트, Mtok당 $8/$40 |
| [v2.1.316](https://github.com/anthropics/claude-code/releases/tag/v2.1.316) | Opus 4.8 fast mode 지원 중단 예고, 2026-11-30 제거 · Opus 5.5로 이전 권장 |
| [v2.1.293](https://github.com/anthropics/claude-code/releases/tag/v2.1.293) | **Claude Haiku 5.5** 출시, Anthropic API 기본 Haiku 모델 · 1M 컨텍스트, Mtok당 $0.10/$0.50 |
| [v2.1.287](https://github.com/anthropics/claude-code/releases/tag/v2.1.287) | Bedrock·Vertex·Foundry·Claude apps gateway에서 Opus 4.7 이상과 Fable에 1M 컨텍스트 기본 적용 |
| [v2.1.284](https://github.com/anthropics/claude-code/releases/tag/v2.1.284) | **Claude Sonnet 5.5** 출시, Anthropic API 기본 Sonnet 모델 · 1M 컨텍스트, Mtok당 $2/$10 |
| [v2.1.280](https://github.com/anthropics/claude-code/releases/tag/v2.1.280) | **Claude Opus 5.5** 출시, 기본 Opus 모델 · 1M 컨텍스트, Mtok당 $4/$20 · Pro·Team Standard 기본 모델을 Sonnet에서 Opus로 변경 |
| [v2.1.257](https://github.com/anthropics/claude-code/releases/tag/v2.1.257) | **Claude Fable 5.1** 출시, 기본 Fable 모델 · 1M 컨텍스트, Mtok당 $10/$50 |
| [v2.1.251](https://github.com/anthropics/claude-code/releases/tag/v2.1.251) | 좌석 기반 Enterprise 기본 모델을 Opus 5로 변경, `/effort`가 모델별로 기본 effort 저장 |
| [v2.1.219](https://github.com/anthropics/claude-code/releases/tag/v2.1.219) | **Claude Opus 5** 출시, 기본 Opus 모델 · 1M 컨텍스트 · fast mode 대상에서 Opus 4.7 제외 |
| [v2.1.207](https://github.com/anthropics/claude-code/releases/tag/v2.1.207) | Bedrock·Vertex·Claude Platform on AWS 기본 모델을 Opus 4.8로 변경 |
| [v2.1.198](https://github.com/anthropics/claude-code/releases/tag/v2.1.198) | 내장 Explore 에이전트가 haiku 대신 메인 세션 모델을 상속, opus가 상한 |
| [v2.1.197](https://github.com/anthropics/claude-code/releases/tag/v2.1.197) | **Claude Sonnet 5** 출시, Claude Code 기본 모델 · 네이티브 1M 컨텍스트, 8월 31일까지 Mtok당 $2/$10 프로모션 |
| [v2.1.170](https://github.com/anthropics/claude-code/releases/tag/v2.1.170) | **Claude Fable 5** 출시 |
| [v2.1.154](https://github.com/anthropics/claude-code/releases/tag/v2.1.154) | **Claude Opus 4.8** 출시, 기본 effort high · fast mode가 표준 요금 2배로 2.5배 속도 |
| [v2.1.142](https://github.com/anthropics/claude-code/releases/tag/v2.1.142) | Fast mode **Opus 4.7** 기본 적용 |
| [v2.1.111](https://github.com/anthropics/claude-code/releases/tag/v2.1.111) | **Claude Opus 4.7** 출시, **xhigh** effort 레벨 추가, Max 구독자 Auto mode |
| [v2.1.94](https://github.com/anthropics/claude-code/releases/tag/v2.1.94) | 기본 effort를 **high로 상향** (API-key·Bedrock/Vertex/Foundry·Team·Enterprise) |
| [v2.1.77](https://github.com/anthropics/claude-code/releases/tag/v2.1.77) | Opus 4.6 기본 최대 출력 64k 토큰, Opus 4.6·Sonnet 4.6 상한 128k 토큰으로 확대 |
| [v2.1.75](https://github.com/anthropics/claude-code/releases/tag/v2.1.75) | Opus 4.6 **1M 컨텍스트 윈도우 기본 적용** (Max/Team/Enterprise) |
| [v2.1.73](https://github.com/anthropics/claude-code/releases/tag/v2.1.73) | Bedrock/Vertex/Foundry 기본 Opus를 4.6으로 변경 (기존 4.1) |
| [v2.1.68](https://github.com/anthropics/claude-code/releases/tag/v2.1.68) | Opus 4.6 기본 effort를 medium으로 변경 (Max/Team), Opus 4·4.1 퇴출 |
| [v2.1.45](https://github.com/anthropics/claude-code/releases/tag/v2.1.45) | Claude Sonnet 4.6 지원 |
| [v2.1.36](https://github.com/anthropics/claude-code/releases/tag/v2.1.36) | Opus 4.6 Fast mode 지원 |
| [v2.1.32](https://github.com/anthropics/claude-code/releases/tag/v2.1.32) | **Claude Opus 4.6** 출시 |
| [v2.0.51](https://github.com/anthropics/claude-code/releases/tag/v2.0.51) | **Opus 4.5** 출시, Pro 사용자 extra usage로 사용 가능 |
| [v2.0.17](https://github.com/anthropics/claude-code/releases/tag/v2.0.17) | Haiku 4.5 모델 셀렉터 추가, Explore subagent에 Haiku 적용 |
| [v1.0.69](https://github.com/anthropics/claude-code/releases/tag/v1.0.69) | Opus 4.1로 업그레이드 |

---

## Major Feature Release

| 버전 | 카테고리 | 핵심 기능 | 설명 |
|------|---------|----------|------|
| [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) | Extensibility | **`--stack` 리뷰 & MCP 파라미터 규칙** | `/code-review`의 `--stack`으로 쌓인 브랜치를 한 번에 리뷰, MCP 도구 파라미터 단위 deny/ask 규칙 |
| [v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349) | Integration | **MCP 서버 이벤트 구독** | Pro·Max·Ultra에서 옵트인 베타로 MCP 서버 이벤트 구독, Claude API 문서를 검색하는 내장 플러그인 Claude Platform 추가 |
| [v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) | Automation | **`/eval-builder` & auto mode 허용 프롬프트** | 유료 플랜 베타인 `/eval-builder`로 과거 PR에 `/code-review` 검증, auto mode가 막은 동작을 멈춘 뒤 허용 여부를 묻는 프롬프트 |
| [v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) | Agent | **워크플로 재개** | `/workflows`에서 `p`로 실패·중단한 워크플로 재개, 끝난 에이전트는 다시 실행하지 않음 |
| [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) | Extensibility | **`Interrupt` hook & `--web` 커넥터** | 턴 중단 시 발생하는 `Interrupt` hook, `claude mcp add --web`으로 원격 MCP 서버를 claude.ai 커넥터로 추가 |
| [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) | Skills | **MCP 서버 스킬 & `PreSkillShellCommand`** | 베타로 MCP 서버 스킬을 `server:skill` 형태로 `/` 메뉴에 표시, 스킬 인라인 셸 명령을 로드 시점에 거부하는 `PreSkillShellCommand` hook |
| [v2.1.330](https://github.com/anthropics/claude-code/releases/tag/v2.1.330) | Integration | **Enterprise Admin Console 로그인 & easel mod** | `claude auth login` 후 조직 설정과 클라우드 프로바이더·게이트웨이 자동 적용, 차트를 그리는 내장 mod easel 추가 |
| [v2.1.329](https://github.com/anthropics/claude-code/releases/tag/v2.1.329) | UX | **`/tasks` 확장** | 예약 작업, `/loop` 웨이크업, 목표, 포크를 `/tasks`에 표시, `/mcp`에 원격 HTTP MCP 서버 거부 메시지 표시 |
| [v2.1.328](https://github.com/anthropics/claude-code/releases/tag/v2.1.328) | Platform | **클라우드 프로바이더 auto 모드 확대** | Opus 4.6·Sonnet 4.6 auto 모드를 Bedrock, Google Cloud Agent Platform, Foundry, Claude apps gateway로 확대, `mcp_tool` hook에 `onFailure` 차단 옵션 |
| [v2.1.323](https://github.com/anthropics/claude-code/releases/tag/v2.1.323) | Extensibility | **Code Mode & 플러그인 `engines`** | Claude가 JavaScript로 도구를 호출하는 실험적 Code Mode, `plugin.json`의 `engines["claude-code"]`로 지원 버전 밖 플러그인 설치 차단 |
| [v2.1.319](https://github.com/anthropics/claude-code/releases/tag/v2.1.319) | Automation | **MCP 태스크 백그라운드 & `denyInsteadOfPrompting`** | MCP 서버 태스크 호출을 즉시 백그라운드로 전환, `permissions.denyInsteadOfPrompting`으로 권한 프롬프트 대신 거부하고 턴 계속 진행 |
| [v2.1.316](https://github.com/anthropics/claude-code/releases/tag/v2.1.316) | Mgmt | **게이트웨이 그룹 예산 & 서브에이전트 effort** | Claude apps gateway 그룹 공유 월 예산 `pooled_budget`, `CLAUDE_CODE_SUBAGENT_EFFORT`로 서브에이전트 기본 effort 지정 |
| [v2.1.310](https://github.com/anthropics/claude-code/releases/tag/v2.1.310) | Platform | **Monitor 도구 확대** | Bedrock·Vertex·Foundry와 텔레메트리 비활성 환경에서 Monitor 도구와 플러그인 모니터 사용, 긴 foreground sleep 차단 |
| [v2.1.304](https://github.com/anthropics/claude-code/releases/tag/v2.1.304) | Automation | **`/auto-mode-setup`** | 프로젝트와 최근 세션을 읽어 auto mode에 환경을 학습시키는 안내형 설정 |
| [v2.1.299](https://github.com/anthropics/claude-code/releases/tag/v2.1.299) | Performance | **유휴 compaction** | 200K 토큰 이상 대화가 약 54분 유휴 상태면 프롬프트 캐시 만료 전에 compaction, `idleCompaction` 설정으로 끄기 |
| [v2.1.296](https://github.com/anthropics/claude-code/releases/tag/v2.1.296) | Agent | **서브에이전트 `autoCompactWindow`** | 서브에이전트별 auto-compact 시점 지정, `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`로 워크플로 에이전트 모델 통일 |
| [v2.1.295](https://github.com/anthropics/claude-code/releases/tag/v2.1.295) | Extensibility | **hook `onFailure` & OSC 7501** | command·HTTP hook 실패 시 동작을 차단하는 `onFailure`, 터미널에 작업 상태를 알리는 OSC 7501 Program Status Protocol |
| [v2.1.292](https://github.com/anthropics/claude-code/releases/tag/v2.1.292) | Agent | **Agent 도구 `effort`** | Agent 도구 `effort` 파라미터로 서브에이전트 effort 지정, `claude plugin install --marketplace` 추가 |
| [v2.1.288](https://github.com/anthropics/claude-code/releases/tag/v2.1.288) | UX | **에이전트 뷰 검색 & `--max-findings`** | 에이전트 뷰에서 `Ctrl+F`로 세션 이름 검색, `/code-review --max-findings`로 보고 건수 조정 |
| [v2.1.287](https://github.com/anthropics/claude-code/releases/tag/v2.1.287) | Extensibility | **Claude Mods** | 플러그인이 더 깊은 동작까지 바꾸는 Claude Mods 도입, 놓친 점을 짚어 주는 내장 mod You should know 추가 |
| [v2.1.285](https://github.com/anthropics/claude-code/releases/tag/v2.1.285) | Security | **`allowedProviders` 관리 설정** | 머신이 쓸 수 있는 API 프로바이더 제한, `claude --desktop`으로 현재 디렉터리를 데스크톱 앱에서 열기 |
| [v2.1.284](https://github.com/anthropics/claude-code/releases/tag/v2.1.284) | UX | **auto 모드 기본 & Ultracode 토글** | 권한 모드를 정하지 않은 터미널·VS Code 세션은 모든 플랜·프로바이더에서 auto 모드로 시작, `/effort`의 Ultracode를 별도 토글로 분리 |
| [v2.1.280](https://github.com/anthropics/claude-code/releases/tag/v2.1.280) | Model | **Claude Opus 5.5** | Opus 5.5 출시와 함께 기본 Opus 모델로 전환, Pro·Team Standard 기본 모델도 Opus로 변경 |
| [v2.1.277](https://github.com/anthropics/claude-code/releases/tag/v2.1.277) | Integration | **AGENTS.md 지원** | CLAUDE.md가 없는 프로젝트에서 AGENTS.md를 대신 읽음, `/config`의 Project instructions에서 변경 |
| [v2.1.275](https://github.com/anthropics/claude-code/releases/tag/v2.1.275) | UX | **send-now 키 & claude.ai 스킬 동기화** | `ctrl+enter`로 현재 턴을 끊고 대기 메시지 즉시 전송, claude.ai 계정의 스킬과 플러그인을 터미널에 동기화 |
| [v2.1.260](https://github.com/anthropics/claude-code/releases/tag/v2.1.260) | UX | **풀스크린 diff 패널** | 대화 옆에 커밋 전 변경 사항을 실시간으로 보여 주는 패널, `/diff`로 토글 |
| [v2.1.251](https://github.com/anthropics/claude-code/releases/tag/v2.1.251) | Extensibility | **`PreModelSwitch` & `PostModelSwitch` hook** | 모델 전환을 차단·확인·주석 처리하는 hook, `/cost`에 세션별 프롬프트 캐시 적중 현황 표시 |
| [v2.1.248](https://github.com/anthropics/claude-code/releases/tag/v2.1.248) | Security | **`--restricted` 모드** | `--restricted` 또는 `CLAUDE_CODE_RESTRICTED=1`로 명령·코드 실행 도구와 `WebFetch`를 빼고 작업 디렉터리 안의 파일 도구만 유지 |
| [v2.1.224](https://github.com/anthropics/claude-code/releases/tag/v2.1.224) | Agent | **세션 간 `SendMessage` & 자체 호스팅 러너** | 세션끼리 `SendMessage`로 메시지 교환, `ListAgents`로 탐색, `claude self-hosted-runner`로 내 머신을 세션 실행 환경으로 사용 |
| [v2.1.219](https://github.com/anthropics/claude-code/releases/tag/v2.1.219) | Model | **Claude Opus 5** | Opus 5 출시와 함께 기본 Opus 모델로 전환, 1M 컨텍스트, `/claude-api` 스킬 기본 모델도 Opus 5로 변경 |
| [v2.1.212](https://github.com/anthropics/claude-code/releases/tag/v2.1.212) | Agent | **`/fork` 백그라운드 세션** | `/fork`가 대화를 새 백그라운드 세션으로 복사해 `claude agents`에 별도 행으로 표시 |
| [v2.1.208](https://github.com/anthropics/claude-code/releases/tag/v2.1.208) | UX | **스크린 리더 모드** | `claude --ax-screen-reader`로 일반 텍스트 렌더링, 메모리 사용량과 세션 트랜스크립트 크기 감소 |
| [v2.1.198](https://github.com/anthropics/claude-code/releases/tag/v2.1.198) | Agent | **에이전트 알림 & `/dataviz` 스킬** | `claude agents` 세션이 입력을 기다리거나 끝나면 `Notification` hook 발생, 차트·대시보드 디자인용 `/dataviz` 스킬 |
| [v2.1.197](https://github.com/anthropics/claude-code/releases/tag/v2.1.197) | Model | **Claude Sonnet 5** | Sonnet 5 출시와 함께 Claude Code 기본 모델로 전환, 네이티브 1M 컨텍스트 |
| [v2.1.196](https://github.com/anthropics/claude-code/releases/tag/v2.1.196) | Agent | **백그라운드 세션 안정성** | 프로세스 중지·재시작·업데이트에도 장시간 명령과 워크플로 유지, 데몬 재시작으로 끝난 워커는 에이전트 뷰를 열 때 자동 재개 |
| [v2.1.186](https://github.com/anthropics/claude-code/releases/tag/v2.1.186) | Integration | **`claude mcp login`/`logout`** | `/mcp` 메뉴 없이 CLI에서 MCP 서버 인증, SSH에서는 `--no-browser` 사용 |
| [v2.1.170](https://github.com/anthropics/claude-code/releases/tag/v2.1.170) | Model | **Claude Fable 5** | Mythos급 모델을 일반 사용이 가능하도록 안전하게 다듬은 Fable 5 출시 |
| [v2.1.169](https://github.com/anthropics/claude-code/releases/tag/v2.1.169) | Mgmt | **`--safe-mode` & `/cd`** | `--safe-mode`로 CLAUDE.md·플러그인·스킬·hook·MCP 서버를 모두 끄고 시작, `/cd`로 프롬프트 캐시를 유지한 채 작업 디렉터리 이동 |
| [v2.1.166](https://github.com/anthropics/claude-code/releases/tag/v2.1.166) | Stability | **`fallbackModel` 설정** | 기본 모델이 과부하거나 쓸 수 없으면 최대 3개 대체 모델을 차례로 시도, `--fallback-model`을 대화형 세션에도 적용 |
| [v2.1.154](https://github.com/anthropics/claude-code/releases/tag/v2.1.154) | Automation | **Opus 4.8 & 동적 워크플로** | Opus 4.8 출시, 수십~수백 개 에이전트를 백그라운드에서 조율하는 워크플로, `/workflows`로 실행 목록 확인 |
| [v2.1.152](https://github.com/anthropics/claude-code/releases/tag/v2.1.152) | UX | **`/code-review --fix` & `MessageDisplay` hook** | `/code-review --fix`로 리뷰 결과 워킹 트리 자동 적용, `/simplify`가 `/code-review --fix` 호출, `MessageDisplay` hook으로 어시스턴트 메시지 변환/숨기기, `--fallback-model` 폴백 모델 전환, Auto mode 옵트인 동의 불필요, `disallowed-tools` frontmatter |
| [v2.1.149](https://github.com/anthropics/claude-code/releases/tag/v2.1.149) | UX | **`/usage` 카테고리별 분류 & `/diff` 스크롤** | `/usage`에 스킬·서브에이전트·플러그인·MCP 서버별 사용량 분류, `/diff` 상세 보기 키보드 스크롤(j/k, PgUp/PgDn), GFM 태스크 리스트 체크박스 렌더링, `allowAllClaudeAiMcps` 관리 설정 |
| [v2.1.147](https://github.com/anthropics/claude-code/releases/tag/v2.1.147) | UX | **`/code-review` 커맨드 & 백그라운드 세션 고정** | `/simplify` → `/code-review`로 리네이밍 (effort 레벨 지원), `--comment`로 GitHub PR 인라인 코멘트, 백그라운드 세션 idle 시에도 유지·업데이트 시 자동 재시작 |
| [v2.1.144](https://github.com/anthropics/claude-code/releases/tag/v2.1.144) | UX | **백그라운드 세션 `/resume` & 사용량 크레딧** | `/resume`으로 백그라운드 세션 재연결(경과 시간 표시), `/model`이 현재 세션만 변경(`d`로 기본값), "extra usage" → "usage credits" 리네이밍 |
| [v2.1.142](https://github.com/anthropics/claude-code/releases/tag/v2.1.142) | Platform | **`claude agents` CLI 플래그 확장** | `claude agents`에 `--model`, `--effort`, `--permission-mode`, `--mcp-config` 등 플래그 추가, Fast mode Opus 4.7 기본 적용, `/web-setup` GitHub App 교체 경고 |
| [v2.1.139](https://github.com/anthropics/claude-code/releases/tag/v2.1.139) | UX | **에이전트 뷰 (Research Preview) & `/goal`** | `claude agents`로 전체 세션 목록 확인, `/goal`로 완료 조건 설정, `/scroll-speed` 마우스 휠 조절, 트랜스크립트 탐색(`?` 단축키, `{`/`}` 프롬프트 이동, `v` 토글) |
| [v2.1.133](https://github.com/anthropics/claude-code/releases/tag/v2.1.133) | Extensibility | **`worktree.baseRef` & effort 환경변수** | `worktree.baseRef`로 브랜치 베이스 설정(`fresh`/`head`), hooks에 `effort.level` 및 `$CLAUDE_EFFORT` 전달, `parentSettingsBehavior` 관리 키 |
| [v2.1.126](https://github.com/anthropics/claude-code/releases/tag/v2.1.126) | Platform | **`/model` 게이트웨이 탐색 & `claude project purge`** | `/model` 피커에 게이트웨이 `/v1/models` 목록, `claude project purge`로 프로젝트 데이터 삭제, PowerShell Windows 기본 셸 전환 |
| [v2.1.121](https://github.com/anthropics/claude-code/releases/tag/v2.1.121) | Extensibility | **`alwaysLoad` MCP & PostToolUse 출력 교체** | MCP 서버 `alwaysLoad` 옵션, `claude plugin prune`, PostToolUse hooks로 도구 출력 교체 가능, Vertex X.509 인증서 지원, 업그레이드 후 시작 속도 향상 |
| [v2.1.120](https://github.com/anthropics/claude-code/releases/tag/v2.1.120) | Platform | **Windows Git 불필요 & `claude ultrareview`** | Windows에서 Git for Windows 없이 사용 가능, `claude ultrareview [target]` 서브커맨드, `${CLAUDE_EFFORT}` 스킬 참조, Read 도구 malware 알림 제거 |
| [v2.1.119](https://github.com/anthropics/claude-code/releases/tag/v2.1.119) | UX | **`/config` 영구 저장 & PowerShell 자동 승인** | `/config` 설정이 `~/.claude/settings.json`에 영구 저장, `prUrlTemplate` PR URL 템플릿, PowerShell 도구 자동 승인, `--from-pr` GitLab/Bitbucket URL 지원 |
| [v2.1.118](https://github.com/anthropics/claude-code/releases/tag/v2.1.118) | UX | **vim visual mode & 커스텀 테마** | vim `v`/`V` 비주얼 모드, `/cost`+`/stats` → `/usage` 통합, `/theme` 커스텀 테마(`~/.claude/themes/`), hooks에서 MCP 도구 호출(`type: "mcp_tool"`), `DISABLE_UPDATES` 환경변수 |
| [v2.1.116](https://github.com/anthropics/claude-code/releases/tag/v2.1.116) | Performance | **`/resume` 대폭 가속 & MCP 지연 로딩** | 대형 세션 `/resume` 대폭 가속, MCP 리소스 지연 로딩으로 시작 속도 향상, 풀스크린 스크롤링 개선, 인라인 thinking 진행 표시 |
| [v2.1.113](https://github.com/anthropics/claude-code/releases/tag/v2.1.113) | Platform | **네이티브 바이너리 전환** | 번들 JavaScript → 플랫폼별 네이티브 바이너리 전환, `sandbox.network.deniedDomains` 설정, `/ultrareview` 속도 향상, 서브에이전트 10분 stall 실패 처리 |
| [v2.1.111](https://github.com/anthropics/claude-code/releases/tag/v2.1.111) | Model | **Claude Opus 4.7 & Auto Mode** | Opus 4.7 출시 및 xhigh effort, Max 구독자 Auto mode (옵트인 불필요), `/ultrareview` 클라우드 코드 리뷰, `/effort` 인터랙티브 슬라이더, "Auto (match terminal)" 테마, `/less-permission-prompts` 스킬 |
| [v2.1.110](https://github.com/anthropics/claude-code/releases/tag/v2.1.110) | UX | **`/tui` 전환 & Push Notification** | `/tui fullscreen`으로 동일 세션 내 flicker-free 렌더링 전환, 모바일 푸시 알림 도구 추가 (Remote Control + "Push when Claude decides" 설정 시), `Ctrl+O`를 verbose transcript 토글로 단순화하고 포커스 뷰는 `/focus`로 분리, `/plugin` 설치 탭 개선 |
| [v2.1.108](https://github.com/anthropics/claude-code/releases/tag/v2.1.108) | UX | **`/recap` 세션 복귀 & 1시간 캐시** | `/recap`으로 세션 복귀 시 컨텍스트 요약, `ENABLE_PROMPT_CACHING_1H`로 1시간 프롬프트 캐시 TTL 옵트인 (API-key·Bedrock·Vertex·Foundry), 모델이 `/init`·`/review`·`/security-review` 등 빌트인 슬래시 커맨드를 Skill 도구로 호출 가능, `/undo`=`/rewind` 별칭, 언어 grammar on-demand 로딩으로 메모리 절감 |
| [v2.1.105](https://github.com/anthropics/claude-code/releases/tag/v2.1.105) | Automation | **PreCompact 차단 & 플러그인 모니터** | PreCompact hook에서 compaction 차단 가능 (exit 2 또는 `{"decision":"block"}`), 플러그인 `monitors` 매니페스트 키로 세션 시작/스킬 호출 시 백그라운드 모니터 자동 구동, `EnterWorktree`에 `path` 파라미터로 기존 worktree 전환, `/proactive`=`/loop` 별칭, 정지된 API 스트림 5분 후 중단 후 non-streaming 재시도 |
| [v2.1.101](https://github.com/anthropics/claude-code/releases/tag/v2.1.101) | UX | **`/team-onboarding` & `/ultraplan`** | `/team-onboarding`으로 팀원 온보딩 가이드 자동 생성, `/ultraplan` 원격 클라우드 환경 자동 생성, OS CA 인증서 신뢰 기본 적용 (엔터프라이즈 TLS 프록시), 포커스 모드 요약 개선, 세션 제목으로 `--resume` 가능 |
| [v2.1.98](https://github.com/anthropics/claude-code/releases/tag/v2.1.98) | Platform | **Vertex AI 위저드 & PID 샌드박스** | Google Vertex AI 대화형 셋업 위저드, Linux PID namespace 서브프로세스 샌드박싱, `Monitor` 도구 추가, `CLAUDE_CODE_PERFORCE_MODE` Perforce 지원, `CLAUDE_CODE_SCRIPT_CAPS` 스크립트 호출 제한 |
| [v2.1.97](https://github.com/anthropics/claude-code/releases/tag/v2.1.97) | UX | **Focus View & NO_FLICKER 안정화** | `Ctrl+O` 포커스 뷰 토글, statusline `refreshInterval` 주기 갱신, Cedar 구문 하이라이팅, Bridge 세션에 로컬 git 정보 표시, NO_FLICKER 다수 수정 |
| [v2.1.94](https://github.com/anthropics/claude-code/releases/tag/v2.1.94) | Platform | **Bedrock Mantle 지원 & effort high 기본** | `CLAUDE_CODE_USE_MANTLE=1`로 Mantle 지원, 기본 effort medium→high 변경, Console 로그인 수정, `--resume` worktree 직접 재개 |
| [v2.1.92](https://github.com/anthropics/claude-code/releases/tag/v2.1.92) | UX | **Bedrock 셋업 위저드 & `/cost` 세부 표시** | 로그인 화면에서 Bedrock 대화형 설정 위저드, `/cost`에 모델별·캐시 히트 비용 분류, `forceRemoteSettingsRefresh` 정책, `/release-notes` 버전 선택 UI |
| [v2.1.91](https://github.com/anthropics/claude-code/releases/tag/v2.1.91) | Extensibility | **MCP 대용량 결과 & 플러그인 실행파일** | MCP 도구 결과 최대 500K까지 크기 제한 재정의, 플러그인 `bin/` 실행파일 지원, `disableSkillShellExecution` 설정 |
| [v2.1.90](https://github.com/anthropics/claude-code/releases/tag/v2.1.90) | UX | **`/powerup` 기능 튜토리얼** | 기능별 애니메이션 데모로 학습하는 `/powerup` 커맨드, auto 모드 사용자 제한 지시 반영 수정, SSE 대용량 프레임 선형 시간 처리 |
| [v2.1.89](https://github.com/anthropics/claude-code/releases/tag/v2.1.89) | Automation | **`defer` 권한 결정 & Flicker-free 렌더링** | PreToolUse hooks에 `"defer"` 결정 추가, `CLAUDE_CODE_NO_FLICKER=1` alt-screen 렌더링, `PermissionDenied` hook, auto 모드 거부 알림 및 `/permissions` Recent 탭 재시도 |
| [v2.1.86](https://github.com/anthropics/claude-code/releases/tag/v2.1.86) | Stability | **세션 안정성 & 토큰 최적화** | `--resume` 호환성 수정, Read 도구 토큰 절감 포맷, `@` 멘션 JSON 이스케이프 제거, 메모리 렌더 캐시 누수 수정 |
| [v2.1.85](https://github.com/anthropics/claude-code/releases/tag/v2.1.85) | Extensibility | **Hook 조건부 필터링 & MCP OAuth RFC 9728** | hooks에 `if` 필드로 조건부 실행, MCP OAuth RFC 9728 Protected Resource Metadata, PreToolUse hooks `AskUserQuestion` 응답 지원 |
| [v2.1.84](https://github.com/anthropics/claude-code/releases/tag/v2.1.84) | Platform | **PowerShell 도구 & IME 입력 수정** | Windows PowerShell 도구 opt-in 프리뷰, CJK IME 인라인 렌더링 수정, `TaskCreated` hook, idle-return 프롬프트(75분+), 토큰 1M+ 표기 개선 |
| [v2.1.83](https://github.com/anthropics/claude-code/releases/tag/v2.1.83) | Mgmt | **`managed-settings.d/` & 트랜스크립트 검색** | 관리 설정 drop-in 디렉토리, `CwdChanged`/`FileChanged` hook, 트랜스크립트 `/` 검색, `sandbox.failIfUnavailable`, 이미지 `[Image #N]` 칩, subagent `initialPrompt` |
| [v2.1.81](https://github.com/anthropics/claude-code/releases/tag/v2.1.81) | Automation | **`--bare` 모드 & Channels 릴레이** | 스크립팅용 `--bare` 플래그 (hooks/LSP/플러그인 생략), `--channels`로 MCP 서버가 권한 승인 프롬프트를 모바일로 전달 가능 |
| [v2.1.80](https://github.com/anthropics/claude-code/releases/tag/v2.1.80) | Extensibility | **Channels (Research Preview)** | MCP 서버가 세션에 메시지를 push할 수 있는 `--channels`, 스킬/슬래시커맨드에 `effort` frontmatter 지원, statusline에 `rate_limits` 필드 추가 |
| [v2.1.79](https://github.com/anthropics/claude-code/releases/tag/v2.1.79) | IDE | VS Code Remote Control | VS Code에서 `/remote-control`로 claude.ai/code와 브릿지 세션, AI 기반 세션 탭 타이틀 자동 생성 |
| [v2.1.78](https://github.com/anthropics/claude-code/releases/tag/v2.1.78) | Extensibility | Streaming 개선 & 플러그인 데이터 | 응답 텍스트 라인별 스트리밍, `${CLAUDE_PLUGIN_DATA}` 영구 저장소, `StopFailure` hook, tmux passthrough 알림 지원 |
| [v2.1.77](https://github.com/anthropics/claude-code/releases/tag/v2.1.77) | Performance | **출력 토큰 대폭 확대** | Opus 4.6 기본 64k, 상한 128k 토큰, `/copy N` 인덱스 지원, `/fork` → `/branch` 리네임, 세션 재개 최대 45% 빨라짐 |
| [v2.1.76](https://github.com/anthropics/claude-code/releases/tag/v2.1.76) | Integration | **MCP Elicitation** | MCP 서버가 태스크 중 사용자에게 구조화된 입력을 요청 가능 (폼/브라우저 URL), `/effort` 커맨드, `worktree.sparsePaths` 설정 |
| [v2.1.75](https://github.com/anthropics/claude-code/releases/tag/v2.1.75) | Model | **Opus 4.6 1M 컨텍스트 기본** | Max/Team/Enterprise에서 Opus 4.6 1M 컨텍스트 기본 적용, `/color` 커맨드, 메모리 파일에 last-modified 타임스탬프 |
| [v2.1.74](https://github.com/anthropics/claude-code/releases/tag/v2.1.74) | UX | `/context` 커맨드 & 메모리 설정 | `/context`로 컨텍스트 사용량 분석 및 최적화 팁 제공, `autoMemoryDirectory` 설정, 스트리밍 버퍼 메모리 누수 수정 |
| [v2.1.73](https://github.com/anthropics/claude-code/releases/tag/v2.1.73) | Stability | `modelOverrides` & 안정성 패치 | 모델 피커 항목을 커스텀 provider 모델 ID로 매핑, Bedrock/Vertex/Foundry 기본 Opus 4.6 적용, CPU 100% 프리즈 수정 |
| [v2.1.72](https://github.com/anthropics/claude-code/releases/tag/v2.1.72) | UX | Effort 단순화 & Plan 개선 | effort 레벨을 low/medium/high로 단순화 (○ ◐ ●), `/plan` 설명 인자 지원, `ExitWorktree` 도구, `/copy` 파일 쓰기(`w`키), bash 파싱 네이티브 모듈 전환, 번들 ~510KB 축소 |
| [v2.1.71](https://github.com/anthropics/claude-code/releases/tag/v2.1.71) | Automation | **`/loop` 커맨드 & Cron 스케줄링** | `/loop 5m check the deploy` 식의 반복 실행 커맨드, 세션 내 cron 스케줄링, `voice:pushToTalk` 키 리바인딩, 장시간 세션 stdin 프리즈 수정 |
| [v2.1.70](https://github.com/anthropics/claude-code/releases/tag/v2.1.70) | Stability | 서드파티 API & VS Code 안정성 | `ANTHROPIC_BASE_URL` 서드파티 게이트웨이 400 에러 수정, Windows/WSL 비ASCII 클립보드 수정, VS Code 세션 관리 아이콘·MCP 관리 다이얼로그 추가 |
| [v2.1.69](https://github.com/anthropics/claude-code/releases/tag/v2.1.69) | Skills | `/claude-api` 스킬 & 다국어 음성 | Claude API 개발용 스킬, 음성 STT 20개 언어로 추가, effort 표시 UI, `sandbox.enableWeakerNetworkIsolation`, `/reload-plugins`, 다수 메모리 누수 수정 |
| [v2.1.68](https://github.com/anthropics/claude-code/releases/tag/v2.1.68) | Model | **Opus 4.6 medium effort 기본** | Max/Team 구독자 기본 effort를 medium으로 변경, "ultrathink" 키워드 부활 (high effort), Opus 4·4.1 퇴출 → 자동 4.6 이관 |
| [v2.1.63](https://github.com/anthropics/claude-code/releases/tag/v2.1.63) | Extensibility | HTTP Hooks & 메모리 누수 다수 수정 | HTTP hooks (POST JSON) 추가, `/simplify`·`/batch` 번들 슬래시 커맨드, 프로젝트 설정/auto memory가 git worktree 간 공유, 10+ 메모리 누수 수정 |
| [v2.1.59](https://github.com/anthropics/claude-code/releases/tag/v2.1.59) | UX | **Auto Memory** & `/copy` | 유용한 컨텍스트를 자동으로 auto-memory에 저장, `/copy` 커맨드에 코드 블록 선택 UI 추가 |
| [v2.1.53](https://github.com/anthropics/claude-code/releases/tag/v2.1.53) | Stability | Windows & 크로스 플랫폼 안정성 | Windows ARM64 크래시 수정, WASM 인터프리터 크래시 수정, UI 깜빡임 수정, `ctrl+f` 일괄 에이전트 종료 개선 |
| [v2.1.51](https://github.com/anthropics/claude-code/releases/tag/v2.1.51) | Platform | Remote Control & Managed Settings | `claude remote-control` 서브커맨드, macOS plist / Windows Registry로 관리형 설정, 커스텀 npm 레지스트리 지원 |
| [v2.1.50](https://github.com/anthropics/claude-code/releases/tag/v2.1.50) | Performance | 메모리 최적화 & 1M 컨텍스트 | 장시간 세션 메모리 누수 수정, Opus 4.6 fast mode 1M 컨텍스트 윈도우, `claude agents` CLI 명령 추가 |
| [v2.1.49](https://github.com/anthropics/claude-code/releases/tag/v2.1.49) | Isolation | Git Worktree 세션 | `--worktree` (`-w`) 플래그로 격리된 git worktree 세션 지원, subagent에도 `isolation: "worktree"` 모드 추가 |
| [v2.1.47](https://github.com/anthropics/claude-code/releases/tag/v2.1.47) | Stability | 안정성 일괄 패치 | PDF 대화 compaction 수정, Windows MSYS2/Cygwin bash 수정, `chat:newline` keybinding 등 70+ 버그픽스 |
| [v2.1.46](https://github.com/anthropics/claude-code/releases/tag/v2.1.46) | Integration | claude.ai MCP 커넥터 | claude.ai의 MCP 커넥터를 Claude Code에서 사용 가능 |
| [v2.1.32](https://github.com/anthropics/claude-code/releases/tag/v2.1.32) | Multi-Agent | **Agent Teams** (Research Preview) | 다중 에이전트 협업 기능, 자동 메모리 기록/회상, "Summarize from here" 메시지 셀렉터 |
| [v2.1.18](https://github.com/anthropics/claude-code/releases/tag/v2.1.18) | UX | 커스텀 키보드 단축키 | 컨텍스트별 설정 가능한 키보드 단축키 및 chord 시퀀스 지원 |
| [v2.1.16](https://github.com/anthropics/claude-code/releases/tag/v2.1.16) | Task Mgmt | 태스크 관리 시스템 | 의존성 추적이 가능한 새로운 태스크 관리 시스템 |
| [v2.1.3](https://github.com/anthropics/claude-code/releases/tag/v2.1.3) | Skills | Slash commands + Skills 통합 | 슬래시 커맨드와 스킬을 하나로 합쳐 단순화 |
| [v2.1.2](https://github.com/anthropics/claude-code/releases/tag/v2.1.2) | Platform | Windows winget 설치 | Windows Package Manager 설치 지원, OSC 8 하이퍼링크 |
| [v2.0.72](https://github.com/anthropics/claude-code/releases/tag/v2.0.72) | Integration | **Claude in Chrome** (Beta) | Chrome 확장 프로그램 연동, `@` 멘션 3배 속도 향상 |
| [v2.0.64](https://github.com/anthropics/claude-code/releases/tag/v2.0.64) | Core | 비동기 실행 & `/stats` | Agent/bash 비동기 실행, `/stats` 통계, `/rename` 세션 이름, `.claude/rules/` 지원 |
| [v2.0.60](https://github.com/anthropics/claude-code/releases/tag/v2.0.60) | Agent | **Background Agent** | 백그라운드 에이전트 지원, `&`로 웹에 백그라운드 태스크 전송 |
| [v2.0.51](https://github.com/anthropics/claude-code/releases/tag/v2.0.51) | Product | **Claude Code for Desktop** | 데스크톱 앱 출시, Plan Mode 개선, 사용량 한도 알림 개선 |
| [v2.0.45](https://github.com/anthropics/claude-code/releases/tag/v2.0.45) | Platform | Microsoft Foundry 지원 | MS Foundry 지원, `PermissionRequest` hook, 백그라운드 태스크 `&` 전송 |
| [v2.0.28](https://github.com/anthropics/claude-code/releases/tag/v2.0.28) | Agent | Plan subagent & Subagent 재개 | Plan subagent 도입, subagent 재개 가능, 동적 모델 선택, `--max-budget-usd` 플래그 |
| [v2.0.24](https://github.com/anthropics/claude-code/releases/tag/v2.0.24) | Security | **Sandbox Mode** | Linux/Mac BashTool 샌드박스 모드 릴리스, Claude Code Web teleport 지원 |
| [v2.0.20](https://github.com/anthropics/claude-code/releases/tag/v2.0.20) | Skills | **Claude Skills** | 스킬 시스템 도입 |
| [v2.0.12](https://github.com/anthropics/claude-code/releases/tag/v2.0.12) | Extensibility | **Plugin System** | 플러그인 시스템 릴리스, `/plugin install`, marketplace, 구조 검증 |
| [v2.0.10](https://github.com/anthropics/claude-code/releases/tag/v2.0.10) | Core | 터미널 렌더러 재작성 | 새 터미널 렌더러, `Ctrl+G` 외부 에디터, PreToolUse hook 입력 수정 |
| [v2.0.0](https://github.com/anthropics/claude-code/releases/tag/v2.0.0) | **Major** | **v2.0 릴리스** | VS Code 네이티브 확장, 새 UI, `/rewind`, `/usage`, Tab 사고모드 토글, `Ctrl+R` 히스토리 검색, Agent SDK |
| [v1.0.60](https://github.com/anthropics/claude-code/releases/tag/v1.0.60) | Agent | 커스텀 Subagent | 특정 태스크용 커스텀 subagent 생성 기능 |
| [v1.0.58](https://github.com/anthropics/claude-code/releases/tag/v1.0.58) | Tool | PDF 읽기 지원 | Read 도구에서 PDF 파일 직접 읽기 가능 |
| [v1.0.51](https://github.com/anthropics/claude-code/releases/tag/v1.0.51) | Platform | **Windows 네이티브 지원** | Git for Windows 기반 네이티브 Windows 지원 |
| [v1.0.44](https://github.com/anthropics/claude-code/releases/tag/v1.0.44) | UX | `/export` & MCP 개선 | 대화 공유 `/export`, MCP 리소스 링크, `Ctrl+Z` suspend 변경 |
| [v1.0.38](https://github.com/anthropics/claude-code/releases/tag/v1.0.38) | Extensibility | **Hooks 시스템** | 커스터마이징을 위한 hooks 시스템 릴리스 |
| [v1.0.30](https://github.com/anthropics/claude-code/releases/tag/v1.0.30) | Skills | 커스텀 슬래시 커맨드 | bash 실행, `@`-mention, thinking 지원 커스텀 슬래시 커맨드 |

---

## 주요 키보드 단축키 변경 이력

| 버전 | 변경 내용 |
|------|----------|
| v2.1.349 | 샌드박스 네트워크 프롬프트에서 `Ctrl+X` 다음 `O`로 이번 세션 허용, `Y`로 항상 허용 |
| v2.1.348 | 풀스크린 빈 프롬프트에서 `Shift+Left`로 텍스트 선택, `Ctrl+]`로 링크 열기 |
| v2.1.347 | auto mode가 막은 동작을 `ctrl+x y`로 항상 허용, `ctrl+x o`로 한 번 허용 |
| v2.1.326 | `Ctrl+O`로 숨겨진 시작 알림 표시, 서브에이전트 뷰에 `esc to stop` 힌트 |
| v2.1.323 | 패널 포커스·닫기 키와 `/diff to close` 힌트를 `?` 단축키 안내에 추가 |
| v2.1.312 | 풀스크린에서 대기 메시지의 "to send now" 힌트를 클릭해 즉시 전송 |
| v2.1.309 | 즉시 전송 키 `ctrl+enter` 큐잉 동작 수정, `ctrl+o` 트랜스크립트에 다른 에이전트·세션의 대기 메시지 표시 |
| v2.1.305 | `/artifacts` 삭제 확인을 1 또는 Enter는 유지, 2는 삭제, Esc는 취소로 변경, `y`/`n`은 더 이상 동작하지 않음 |
| v2.1.301 | vim 모드 `%` 모션으로 짝 괄호 이동, d/c/y와 조합 가능 |
| v2.1.288 | 에이전트 뷰 `Ctrl+F` 세션 검색, `Alt+↑/↓` 그룹 이동, `Ctrl+C`로 지운 프롬프트를 `↑`로 복구 |
| v2.1.284 | `effortSlider:decreaseEffort`, `increaseEffort`, `toggleUltracode` 키바인딩 액션 추가 |
| v2.1.275 | send-now 키 `ctrl+enter` 또는 `ctrl+x ctrl+s` 추가 |
| v2.1.260 | 풀스크린에서 `ctrl+l`·`cmd+k`로 터미널 `clear`처럼 트랜스크립트 뷰 초기화 |
| v2.1.257 | `/btw` 기록 탐색을 `Shift+←`/`Shift+→` 또는 `[`/`]`로 변경 |
| v2.1.248 | 에이전트 뷰 입력에서 `shift+enter`는 줄바꿈, `ctrl+enter`는 전송 후 접속 |
| v2.1.187 | `/btw`에서 ←/→로 이전 답변 탐색, 풀스크린 선택 메뉴 마우스 클릭 지원 |
| v2.1.163 | `/btw`에서 `c`로 마크다운 원문 클립보드 복사 |
| v2.1.153 | `/model` 선택이 새 세션 기본값으로 저장, `s`로 현재 세션만 전환, 키바인딩 `modelPicker:setAsDefault` → `modelPicker:thisSessionOnly` |
| v2.1.152 | vim NORMAL 모드에서 `/` → 역방향 히스토리 검색 |
| v2.1.139 | 트랜스크립트 `?` 단축키 목록, `{`/`}` 프롬프트 이동, `v` 토글 |
| v2.1.132 | `Ctrl+Y`: 지운 입력 복원 |
| v2.1.118 | vim `v`/`V` 비주얼 모드, `/cost`+`/stats` → `/usage` 통합 |
| v2.1.113 | 풀스크린 `Shift+↑/↓` 선택 확장, `Ctrl+A/E` 줄 시작/끝 이동, Windows `Ctrl+Backspace` 단어 삭제 |
| v2.1.111 | `/effort` 인터랙티브 슬라이더(화살표 키), `Ctrl+U` 입력 버퍼 초기화, `Ctrl+Y` 복원, `Ctrl+L` 풀스크린 재렌더링 |
| v2.1.110 | `Ctrl+O`를 normal/verbose transcript 토글 전용으로 변경, 포커스 뷰는 `/focus` 커맨드로 분리 |
| v2.1.108 | `/undo`가 `/rewind` 별칭으로 추가, `/resume` 피커가 현재 디렉토리 세션 기본 노출·`Ctrl+A`로 전체 프로젝트 |
| v2.1.105 | `/proactive`가 `/loop` 별칭으로 추가, `Ctrl+J` 줄바꿈 미동작 수정, alt+enter ESC-prefix 인코딩 터미널 줄바꿈 수정 |
| v2.1.101 | `Ctrl+]`, `Ctrl+\`, `Ctrl+^` 일부 터미널 미작동 수정 |
| v2.1.97 | `Ctrl+O`: NO_FLICKER 모드 포커스 뷰 토글 (프롬프트·도구 요약·최종 응답만 표시) |
| v2.1.92 | `/tag` 및 `/vim` 커맨드 제거, `/release-notes` 버전 선택 UI |
| v2.1.89 | auto 모드 거부 명령 `/permissions` Recent 탭 표시, `r`키 재시도 |
| v2.1.84 | `Ctrl+X Ctrl+E`: 외부 에디터 열기 별칭 (readline 네이티브), `chat:killAgents`/`chat:fastMode` 리바인딩 가능 |
| v2.1.83 | 트랜스크립트 모드에서 `/` 검색, `n`/`N` 탐색, 백그라운드 에이전트 종료 `Ctrl+F` → `Ctrl+X Ctrl+K`로 변경 |
| v2.1.78 | `Ctrl+U`: normal 모드에서 readline kill-line으로 변경 (반페이지 스크롤은 transcript 모드 전용) |
| v2.1.77 | `/copy N`: N번째 최신 어시스턴트 응답 복사, `/fork` → `/branch` 리네임 |
| v2.1.71 | `voice:pushToTalk` 키바인딩 리바인딩 가능 (기본값: Space) |
| v2.1.69 | `Ctrl+U`: 빈 bash 프롬프트에서 bash 모드 종료, 숫자 키패드 지원 |
| v2.1.49 | `Ctrl+F`: 백그라운드 에이전트 종료 (2회 눌러 확인) |
| v2.1.18 | 커스텀 키보드 단축키 시스템 도입 |
| v2.0.72 | 사고 모드 토글: `Tab` → `Alt+T` |
| v2.0.65 | `Alt+P`: 프롬프트 작성 중 모델 전환 |
| v2.0.0 | `Ctrl+R`: 히스토리 검색, `Tab`: 사고모드 토글 |
| v1.0.71 | `Ctrl+B`: bash 백그라운드 실행 |
| v1.0.48 | Vim `c`, `f/F`, `t/T` 모션 추가 |
| v1.0.44 | `Ctrl+Z`: suspend로 변경 (undo는 `Ctrl+U`) |
| v1.0.30 | `Ctrl+R`: 타임스탬프 및 `Ctrl+C` 핸들링 |

---

## 플랫폼 & 인프라 지원 확대

| 버전 | 플랫폼 | 내용 |
|------|--------|------|
| v2.1.352 | Platform | Google Cloud의 Claude 모델에서 `/fast` fast mode 지원, 거부되면 표준 속도로 전환 |
| v2.1.347 | Security | macOS·Linux·WSL에서 홈 폴더, 디스크 전체, 최상위 시스템 폴더 대상 `rm` 거부 |
| v2.1.345 | Platform | `/login`에 Vertex AI Workforce Identity, Foundry Microsoft Entra ID 로그인 추가 |
| v2.1.335 | Linux | Linux 데스크톱에서 `/desktop`, `claude --desktop` 지원 |
| v2.1.334 | Windows | Arm 기반 Windows에서 `/desktop`, `claude --desktop` 지원 |
| v2.1.330 | VS Code | `/fork`, `/workflows`와 `claudeCode.escapeStopsClaude`·`claudeCode.pinPrompt`·`claudeCode.contextUsageThreshold` 설정 추가 |
| v2.1.330 | Windows | 내장 ripgrep 검색마다 콘솔 호스트를 띄우지 않게 해 Grep·Glob 속도 개선 |
| v2.1.322 | Platform | Vertex global·us·eu 리전에서 fast mode 지원 |
| v2.1.314 | VS Code | VS Code와 Claude Desktop Code 탭에 유휴 compaction 추가 |
| v2.1.310 | Platform | Bedrock·Vertex·Foundry에서 Monitor 도구 사용, Linux `/sandbox`가 Ubuntu AppArmor 제한과 해제 방법 안내 |
| v2.1.309 | macOS | Xcode·Command Line Tools가 없는 Mac에서 시작마다 설치 대화상자가 뜨던 문제 수정 |
| v2.1.305 | Linux | `sandbox.allowNestedUserNamespaces`로 샌드박스 명령의 user namespace 생성 허용 |
| v2.1.300 | Platform | Claude Platform on AWS에서 `/advisor` 지원 |
| v2.1.290 | VS Code | 메시지 타임스탬프 기본 표시, 대기 메시지 스크린 리더 안내 |
| v2.1.287 | Platform | Bedrock·Vertex·Foundry·게이트웨이에서 Opus 4.7 이상과 Fable에 1M 컨텍스트 기본 적용, `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`이면 200K 유지 |
| v2.1.286 | VS Code | 응답 북마크와 질문 카드 옵션 미리보기 추가 |
| v2.1.283 | Platform | Claude apps gateway에 Bedrock Mantle용 `mantle` 업스트림 추가 |
| v2.1.280 | VS Code | `/status`, `/sandbox`, `/chrome`, `/export`, `/plan` 대화상자 추가 |
| v2.1.257 | VS Code | 입력 푸터에 모델 선택 pill, Effort 행과 More models 페이지 추가 |
| v2.1.248 | Platform | Bedrock·Vertex·Foundry와 텔레메트리 비활성 환경에서 세션 간 메시징 지원 |
| v2.1.239 | Windows | 세션 간 메시징 `SendMessage` Windows 지원 |
| v2.1.224 | Platform | `claude self-hosted-runner`로 자체 머신·컨테이너에서 웹·모바일·데스크톱 세션 실행 |
| v2.1.207 | Platform | Bedrock·Vertex AI·Foundry에서 `CLAUDE_CODE_ENABLE_AUTO_MODE` 없이 auto mode 사용 |
| v2.1.198 | Platform | 게이트웨이 업스트림에 Claude Platform on AWS `anthropicAws` 추가, 모델 없음 응답이면 페일오버 체인 진행 |
| v2.1.196 | Windows | 백그라운드 셸을 종료하지 않고 넘겨 장시간 명령 유지 |
| v2.1.172 | Platform | Bedrock이 `AWS_REGION`이 없으면 `~/.aws` 설정에서 리전을 읽고 `/status`에 출처 표시 |
| v2.1.162 | Windows | 백슬래시·대소문자 변형 경로로 쓴 권한 규칙이 매칭되지 않던 문제 수정 |
| v2.1.157 | Terminal | WSL 이미지·스크린샷 붙여넣기 수정, Windows 탐색기 이미지 드래그 지원 |
| v2.1.152 | Perf | thinking 요약 3초 이상 유지·마크다운 렌더·10줄 제한, 풀스크린 "Thinking for Ns" 실시간 카운트, 장시간 세션 터미널 스타일링 저하 수정 |
| v2.1.149 | Security | `find` macOS 시스템 파일/vnode 테이블 고갈 수정, PowerShell 권한 우회·변수 추적 권한 분석 갭 수정 |
| v2.1.143 | Platform | PowerShell Windows 3P 사용자 기본 활성화, `-ExecutionPolicy Bypass` 기본 적용 |
| v2.1.139 | Platform | **에이전트 뷰** (`claude agents`) Research Preview, MCP stdio 서버 `CLAUDE_PROJECT_DIR` 수신, Remote MCP 재시도 전체 사용자 활성화 |
| v2.1.132 | Platform | `CLAUDE_CODE_SESSION_ID` Bash 환경변수, `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` 네이티브 스크롤백, JetBrains IDE 2025.2 스크롤 수정 |
| v2.1.126 | Platform | PowerShell Windows 기본 셸 전환, `/model` 게이트웨이 `/v1/models` 탐색, 호스트 관리 배포 시 analytics 자동 비활성화 중지 |
| v2.1.121 | Platform | Windows Git for Windows 불필요, Vertex X.509 인증서 지원, MCP 일시적 오류 자동 재시도, 이미지 무제한 메모리 증가 수정 |
| v2.1.118 | UX | 커스텀 테마 `~/.claude/themes/`, WSL Windows managed settings 상속, `/color` claude.ai 동기화 |
| v2.1.117 | Perf | 네이티브 빌드 내장 도구 (macOS/Linux), Windows 실행파일 캐싱, MCP 동시 연결 가속 |
| v2.1.116 | Perf | `/resume` 대형 세션 대폭 가속, MCP 리소스 지연 로딩, 풀스크린 스크롤링 개선 |
| v2.1.113 | Platform | **플랫폼별 네이티브 바이너리** 전환 (번들 JS 교체), `/ultrareview` 속도 향상, `/loop` Esc 취소 |
| v2.1.111 | Platform | Auto mode 옵트인 불필요, 읽기 전용 bash 명령 권한 프롬프트 생략, 세션 시작 에러 메시지 억제 |
| v2.1.110 | Perf | MCP SSE/HTTP 응답 중 연결 드롭 시 무한 대기 수정, non-streaming 폴백 재시도 multi-minute 행 수정, 텍스트 선택 중 도구 실행 시 fullscreen CPU 과부하 수정, 동기화 출력 미지원 터미널(Terminal.app 등) 시작 렌더링 수정 |
| v2.1.108 | Perf | 파일 읽기·편집·구문 강조 메모리 풋프린트 축소 (language grammar on-demand 로딩), `ENABLE_PROMPT_CACHING_1H`로 1시간 캐시 TTL 옵트인, `DISABLE_TELEMETRY` 구독자 5분 fallback 수정 |
| v2.1.105 | Perf | 정지된 API 스트림 5분 무응답 후 중단·non-streaming 재시도, 긴 단일 라인 파일 쓰기 UI truncate, 네트워크 에러 즉시 재시도 메시지 표시 |
| v2.1.105 | Terminal | SSH/mosh 상 Ghostty/Kitty/Alacritty/WezTerm/foot/rio/Contour 16색 팔레트 수정, `rich`/`loguru` 클릭 링크 bash 출력 수정, ASCII art 리딩 공백 보존 |
| v2.1.101 | Perf | 장시간 세션 가상 스크롤러 메모리 누수 수정, 대형 세션 `--resume`/`--continue` 컨텍스트 유실 수정, 하드코딩 5분 타임아웃 제거 |
| v2.1.101 | Platform | OS CA 인증서 스토어 기본 신뢰 (엔터프라이즈 TLS 프록시), Bedrock SigV4 403 인증 오류 수정 |
| v2.1.98 | Security | Linux PID namespace 서브프로세스 격리, 백슬래시 이스케이프 Bash 권한 우회 수정, 복합 명령 강제 프롬프트 우회 수정 |
| v2.1.98 | Platform | Google Vertex AI 대화형 셋업 위저드, Perforce `p4 edit` 모드, kitty 키보드 프로토콜 대문자 소문자 변환 수정 |
| v2.1.97 | Perf | MCP HTTP/SSE 재연결 시 ~50MB/hr 버퍼 누수 수정, 429 재시도 지수 백오프 최소값 적용, 세션 트랜스크립트 크기 최적화 |
| v2.1.94 | Platform | Amazon Bedrock Mantle 지원 (`CLAUDE_CODE_USE_MANTLE=1`), CJK UTF-8 스트림 깨짐 수정 |
| v2.1.92 | Perf | Write 도구 diff 대형 파일 60% 속도 향상, Linux sandbox `apply-seccomp` 헬퍼 npm/native 빌드 모두 포함 |
| v2.1.91 | Perf | Edit 도구 shorter `old_string` 앵커로 출력 토큰 절감 |
| v2.1.90 | Perf | WASM yoga-layout → 순수 TypeScript 구현 전환, `/powerup` 기능 튜토리얼 |
| v2.1.89 | Perf | autocompact 무한 루프 수정, 중첩 CLAUDE.md 중복 주입 방지, Bash 도구 포맷터/린터 파일 변경 감지 경고 |
| v2.1.86 | Perf | Read 도구 토큰 사용량 절감 포맷, `@` 멘션 JSON 이스케이프 제거 |
| v2.1.85 | MCP | MCP OAuth RFC 9728 Protected Resource Metadata discovery |
| v2.1.84 | Platform | PowerShell 도구 opt-in 프리뷰, CJK IME 인라인 수정, Scalar/GVFS partial clone 대량 blob 다운로드 수정 |
| v2.1.83 | Mgmt | `managed-settings.d/` drop-in 디렉토리, `sandbox.failIfUnavailable`, `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 자격 증명 제거 |
| v2.1.81 | MCP | MCP OAuth Client ID Metadata Document (CIMD / SEP-991) 지원 |
| v2.1.80 | Perf | 대형 저장소(250k 파일) 시작 시 메모리 ~80MB 절감 |
| v2.1.79 | VS Code | `/remote-control` 브릿지, AI 세션 타이틀, 시작 메모리 ~18MB 절감 |
| v2.1.78 | Terminal | tmux passthrough 알림 지원 (iTerm2/Kitty/Ghostty), 라인별 응답 스트리밍 |
| v2.1.77 | Performance | macOS 시작 ~60ms 단축, `--resume` 최대 45% 빨라짐·~100-150MB 메모리 절감 |
| v2.1.76 | MCP | MCP Elicitation — 서버가 태스크 중 구조화된 입력 요청 가능 |
| v2.1.75 | Managed | Windows managed settings 경로 변경: `C:\Program Files\ClaudeCode\managed-settings.json` |
| v2.1.74 | Platform | RTL 텍스트(히브리어, 아랍어) Windows Terminal/VS Code 렌더링 수정, macOS 마이크 권한 entitlement 추가 |
| v2.1.73 | Platform | Amazon Linux 2 (glibc 2.26) 네이티브 모듈 지원, Bedrock/Vertex/Foundry 기본 Opus 4.6 |
| v2.1.72 | VS Code | `vscode://anthropic.claude-code/open` URI 핸들러 추가, effort 표시 인디케이터 |
| v2.1.70 | VS Code | 세션 관리 아이콘, Plan 마크다운 뷰, 네이티브 MCP 서버 관리 다이얼로그 |
| v2.1.69 | Voice | 음성 STT 20개 언어 지원 (러시아어, 폴란드어, 터키어, 네덜란드어 등 10개 추가) |
| v2.1.51 | Mgmt | macOS plist / Windows Registry 관리형 설정 |
| v2.1.41 | ARM64 | Windows ARM64 네이티브 바이너리 |
| v2.1.2 | Windows | winget 패키지 매니저 설치 |
| v2.0.45 | Cloud | Microsoft Foundry 지원 |
| v2.0.0 | IDE | VS Code 네이티브 확장 |
| v1.0.73 | Linux | Alpine, musl 지원 |
| v1.0.51 | Windows | 네이티브 Windows 지원 (Git for Windows) |
| v1.0.35 | MCP | OAuth Authorization Server discovery |

---

## SDK / API 주요 변경

| 버전 | 변경 내용 |
|------|----------|
| v2.1.349 | 클라우드·`-p`·Agent SDK 세션에서 백그라운드 명령이 2시간 한도에 닿아도 대기 지속 또는 재개 가능 |
| v2.1.347 | **Breaking**: Agent SDK 앱과 GitHub Actions에서 `$`나 대괄호 같은 셸 구문이 든 읽기 전용 Bash 명령에 앱 권한 또는 `Bash` allow 규칙 필요 |
| v2.1.337 | auto mode가 동작을 검사하지 못하면 `claude -p`와 SDK 실행이 `is_error: true`·종료 코드 1로 끝남, `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`로 해제 |
| v2.1.333 | 호스트가 사라지면 SDK 세션이 백그라운드 명령·모니터·wakeup 종료, `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0`으로 해제 |
| v2.1.328 | `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`로 `claude -p`의 `--resume`·`--continue` 시 보류된 도구 호출 실행 중단 |
| v2.1.327 | `claude mcp add-json <name> -`로 stdin에서 서버 JSON 읽기 |
| v2.1.323 | `claude -p`·SDK 세션에서 hook이 오래 걸리면 30초마다 진행 heartbeat 전송 |
| v2.1.318 | `claude auth status`에 `loginExpiresAt`, `claude -p` JSON 결과에 `credential_expires_at` 추가 |
| v2.1.317 | Agent SDK hook 콜백에 `onFailure: "block"` 추가 |
| v2.1.307 | `/claude-api`가 API 버전 `2026-10-21` 이전 지원, SDK `setModel()` 전환 확인 대기 5초 → 15초 |
| v2.1.304 | SDK·headless에서 큰 compaction 세션 resume 후 첫 요청 속도 개선 |
| v2.1.302 | `claude -p`·Agent SDK·데스크톱 앱·VS Code에서 fork 서브에이전트 기본 활성화, `CLAUDE_CODE_FORK_SUBAGENT=0`으로 끄기 |
| v2.1.296 | Read 도구 `allow_large` 옵션, 서브에이전트 frontmatter `autoCompactWindow` 추가 |
| v2.1.292 | Agent 도구 `effort` 파라미터, `claude -p`·SDK 시작 시 HTTP·SSE MCP 서버 `resources/list` 대기 제거 |
| v2.1.290 | mod `turn.step` 결과에 `serverToolUses`, 플러그인 hook `tool.check` 이벤트에 `agentId` 추가 |
| v2.1.288 | 구조화 출력을 끄는 `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` 추가 |
| v2.1.287 | OpenTelemetry `user_prompt` 이벤트에 `prompt_text` 추가 |
| v2.1.285 | `claude plugin configure <plugin>` 추가, `--values-stdin`으로 값 저장 |
| v2.1.283 | `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`로 `x-claude-code-prompt-id` 게이트웨이 힌트 헤더 활성화 |
| v2.1.260 | 헤드리스 세션에 `/reload-plugins` 추가, `/advisor` 텍스트 형식 지원 |
| v2.1.259 | 무인 헤드리스 호스트용 `--permission-prompts none`, 프롬프트가 필요한 동작은 자동 거부 |
| v2.1.219 | 헤드리스 stream-json init 이벤트에 `mcp_server_errors` 추가 |
| v2.1.212 | 헤드리스·SDK 세션이 `set_model` 컨트롤 요청을 턴 도중에 적용 |
| v2.1.211 | `--forward-subagent-text`와 `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT`로 서브에이전트 텍스트를 stream-json 출력에 포함 |
| v2.1.198 | `Notification` hook에 `agent_needs_input`·`agent_completed` 추가 |
| v2.1.193 | `claude_code.assistant_response` OpenTelemetry 로그 이벤트 추가, `OTEL_LOG_ASSISTANT_RESPONSES=1`이 아니면 응답 텍스트 마스킹 |
| v2.1.183 | 요청 모델이 지원 중단되거나 자동 업데이트되면 `-p` 모드에서 stderr 경고 |
| v2.1.181 | `/config key=value`로 프롬프트에서 설정 변경, `-p`와 Remote Control에서도 동작 |
| v2.1.153 | `--strict-mcp-config`가 `--agents`·SDK `agents`의 인라인 `mcpServers`를 지우지 않음 |
| v2.1.152 | `disallowed-tools` frontmatter, `MessageDisplay` hook, `--fallback-model`, `SessionStart` hook `reloadSkills`/`sessionTitle`, `pluginSuggestionMarketplaces` 관리 설정, `/reload-skills` 커맨드 |
| v2.1.149 | `allowAllClaudeAiMcps` 관리 설정, `claude agents --json`, `agent_id`/`parent_agent_id` OTEL 스팬 |
| v2.1.147 | `/code-review --comment` GitHub PR 인라인 코멘트, 백그라운드 세션 고정(idle 유지·업데이트 재시작) |
| v2.1.145 | 상태바 JSON에 GitHub repo/PR 정보, Stop hook `background_tasks`/`session_crons` 입력, 슬래시 커맨드 마우스 호버/클릭 |
| v2.1.143 | `worktree.bgIsolation: "none"` 직접 편집, 플러그인 의존성 강제 적용, 백그라운드 세션 모델/effort 유지 |
| v2.1.142 | `claude agents` 플래그(`--model`, `--effort`, `--permission-mode` 등), `/web-setup` GitHub App 교체 경고 |
| v2.1.141 | `terminalSequence` hook 출력 필드, `ANTHROPIC_WORKSPACE_ID`, `/feedback` 다중 세션, Rewind "Summarize up to here" |
| v2.1.139 | `/goal` 완료 조건, hook `args: string[]` (exec 형식), `CLAUDE_PROJECT_DIR` MCP stdio, `/scroll-speed`, `/context all` 스킬별 토큰 추정 |
| v2.1.136 | `settings.autoMode.hard_deny` 무조건 차단, `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL` |
| v2.1.133 | `worktree.baseRef` (`fresh`/`head`), `parentSettingsBehavior` 관리 키, hooks `effort.level`/`$CLAUDE_EFFORT`, `sandbox.bwrapPath`/`sandbox.socatPath` |
| v2.1.132 | `CLAUDE_CODE_SESSION_ID`, `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` |
| v2.1.129 | `--plugin-url <url>`, `CLAUDE_CODE_FORCE_SYNC_OUTPUT`, `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE`, `skillOverrides` 설정 |
| v2.1.126 | `claude project purge [path]`, `--dangerously-skip-permissions` 보호 경로 우회, `claude auth login` OAuth 코드 붙여넣기 |
| v2.1.122 | `ANTHROPIC_BEDROCK_SERVICE_TIER` 환경변수, `/resume` PR URL 검색 |
| v2.1.121 | `alwaysLoad` MCP 옵션, `claude plugin prune`, PostToolUse hooks 출력 교체, SDK `mcp_authenticate` `redirectUri`, Vertex X.509 |
| v2.1.120 | `claude ultrareview [target]`, `${CLAUDE_EFFORT}` 스킬 참조, `AI_AGENT` gh 어트리뷰션 |
| v2.1.119 | `/config` 설정 `~/.claude/settings.json` 영구 저장, `prUrlTemplate`, `CLAUDE_CODE_HIDE_CWD`, PostToolUse `duration_ms`, `--from-pr` GitLab/Bitbucket |
| v2.1.118 | hooks `type: "mcp_tool"` MCP 도구 호출, `DISABLE_UPDATES`, auto mode `"$defaults"` 머지, `claude plugin tag`, WSL managed settings 상속 |
| v2.1.117 | `CLAUDE_CODE_FORK_SUBAGENT=1` 포크 서브에이전트, 에이전트 frontmatter `mcpServers`, `/model` 재시작 후 유지, Advisor Tool |
| v2.1.113 | `sandbox.network.deniedDomains` 설정, 네이티브 바이너리 optional dependency, 서브에이전트 10분 stall 실패, `/extra-usage` Remote Control 지원 |
| v2.1.111 | `xhigh` effort 레벨, `/ultrareview` 클라우드 코드 리뷰, `/less-permission-prompts` 스킬, `OTEL_LOG_RAW_API_BODIES`, headless `stream-json` `plugin_errors` |
| v2.1.110 | `/tui` 커맨드 및 `tui` 설정, 모바일 push notification 도구, `autoScrollEnabled` 설정, `Ctrl+G` 외부 에디터에 Claude 마지막 응답을 주석 컨텍스트로 포함 옵션, SDK/headless 세션 `TRACEPARENT`/`TRACESTATE` 환경변수 읽기, `--resume`/`--continue`로 미만료 스케줄 태스크 부활, Bash 도구 문서화된 최대 timeout 강제 |
| v2.1.108 | `ENABLE_PROMPT_CACHING_1H` (1시간 프롬프트 캐시 TTL), `FORCE_PROMPT_CACHING_5M`, `/recap` (세션 복귀 컨텍스트), `CLAUDE_CODE_ENABLE_AWAY_SUMMARY`로 텔레메트리 비활성화 시 강제, 모델이 Skill 도구로 `/init`·`/review`·`/security-review` 호출 가능, `/undo`=`/rewind` 별칭, `/model` 중간 전환 경고 (캐시 무효화 이유), prompt caching 비활성 시 시작 경고 |
| v2.1.105 | `EnterWorktree` `path` 파라미터, PreCompact hook `{"decision":"block"}` compaction 차단, 플러그인 `monitors` 매니페스트 키 (세션 시작/스킬 호출 자동 구동), `/proactive`=`/loop` 별칭, MCP 대용량 truncation 포맷별 레시피 (`jq` JSON, Read chunk 크기 계산), 스킬 description 250→1536자 확장, stale agent worktree squash-merge 정리 |
| v2.1.101 | `/team-onboarding` 팀원 온보딩 가이드 생성, `/ultraplan` 원격 환경 자동 생성, `--resume <name>` 세션 타이틀 지원, brief 모드 재시도 개선, SDK `query()` subprocess/temp 파일 break/await 정리, OTEL `OTEL_LOG_USER_PROMPTS`/`OTEL_LOG_TOOL_DETAILS`/`OTEL_LOG_TOOL_CONTENT` 지원 |
| v2.1.98 | `Monitor` 도구 (백그라운드 스크립트 이벤트 스트리밍), `CLAUDE_CODE_PERFORCE_MODE`, `CLAUDE_CODE_SCRIPT_CAPS`, `--exclude-dynamic-system-prompt-sections` 크로스유저 캐싱, LSP `clientInfo` 식별, W3C `TRACEPARENT` Bash 전파 |
| v2.1.97 | statusline `refreshInterval` 주기 갱신, `workspace.git_worktree` statusline 입력, `sandbox.network.allowMachLookup` macOS 적용, Bash OTEL `TRACEPARENT` 환경변수 전파, `/claude-api` 스킬에 Managed Agents 추가 |
| v2.1.94 | `CLAUDE_CODE_USE_MANTLE=1` Bedrock Mantle 지원, `keep-coding-instructions` frontmatter, `hookSpecificOutput.sessionTitle` (UserPromptSubmit), 플러그인 스킬 frontmatter `name` 기반 호출명 |
| v2.1.92 | `forceRemoteSettingsRefresh` 정책 (fail-closed), `/cost` 모델별·캐시 히트 분류, Bedrock 대화형 셋업 위저드 |
| v2.1.91 | MCP `_meta["anthropic/maxResultSizeChars"]` (최대 500K), `disableSkillShellExecution` 설정, 플러그인 `bin/` 실행파일 |
| v2.1.90 | SSE 대용량 프레임 선형 시간 처리, SDK 대화 transcript 이차 시간 → 선형 최적화 |
| v2.1.89 | PreToolUse `"defer"` 결정, `PermissionDenied` hook, `CLAUDE_CODE_NO_FLICKER=1`, `MCP_CONNECTION_NONBLOCKING`, Edit symlink 대상 체크, hook `if` 복합 명령 매칭 수정 |
| v2.1.86 | `.jj`/`.sl` VCS 디렉토리 제외, Read 도구 compact 라인 넘버 포맷, `@` 멘션 토큰 오버헤드 절감 |
| v2.1.85 | hooks `if` 조건부 필터 (permission rule 문법), PreToolUse `updatedInput`으로 `AskUserQuestion` 자동 응답, `OTEL_LOG_TOOL_DETAILS=1` |
| v2.1.84 | PowerShell 도구 (Windows opt-in), `TaskCreated` hook, `CLAUDE_STREAM_IDLE_TIMEOUT_MS`, `allowedChannelPlugins` 관리 설정, MCP 설명 2KB 제한, idle-return 프롬프트 |
| v2.1.83 | `managed-settings.d/` drop-in, `CwdChanged`/`FileChanged` hook, `sandbox.failIfUnavailable`, `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`, subagent `initialPrompt`, `TaskOutput` → `Read` 전환 |
| v2.1.81 | `--bare` 플래그 (hooks/LSP/플러그인 생략), `--channels` 권한 릴레이 |
| v2.1.80 | `--channels` (Research Preview), statusline `rate_limits` 필드, 스킬/커맨드 `effort` frontmatter |
| v2.1.79 | `--console` 플래그 (Anthropic Console API 인증), `CLAUDE_CODE_PLUGIN_SEED_DIR` 다중 경로 지원 |
| v2.1.78 | `StopFailure` hook, `${CLAUDE_PLUGIN_DATA}` 영구 저장소, `ANTHROPIC_CUSTOM_MODEL_OPTION` 환경변수, Agent 도구에서 `resume` 파라미터 제거 → `SendMessage` 사용 |
| v2.1.77 | Opus 4.6 기본 출력 64k / 상한 128k 토큰, `allowRead` 샌드박스 설정 |
| v2.1.76 | `Elicitation`·`ElicitationResult` hooks, `PostCompact` hook, `-n`/`--name` 세션명 플래그, `worktree.sparsePaths`, `/effort` 커맨드 |
| v2.1.74 | `autoMemoryDirectory` 설정, `SessionEnd` hook timeout `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`로 설정 가능 |
| v2.1.73 | `modelOverrides` 설정 (모델 피커 → 커스텀 provider ID 매핑) |
| v2.1.72 | `CLAUDE_CODE_DISABLE_CRON` 환경변수, Agent 도구에 `model` 파라미터 복원, SDK `query()` 프롬프트 캐시 무효화 수정 (토큰 비용 최대 12배 절감) |
| v2.1.69 | `InstructionsLoaded` hook 이벤트, hook 이벤트에 `agent_id`·`agent_type`·`worktree` 필드 추가, `${CLAUDE_SKILL_DIR}` 변수 |
| v2.1.63 | `ENABLE_CLAUDEAI_MCP_SERVERS` 환경변수로 claude.ai MCP 서버 옵트아웃 지원 |
| v2.1.51 | `CLAUDE_CODE_ACCOUNT_UUID`, `CLAUDE_CODE_USER_EMAIL`, `CLAUDE_CODE_ORGANIZATION_UUID` 환경변수 추가 |
| v2.1.49 | SDK model info에 `supportsEffort`, `supportedEffortLevels`, `supportsAdaptiveThinking` 추가 |
| v2.1.33 | `Task(agent_type)` 구문으로 sub-agent 제한, `memory` frontmatter |
| v2.0.28 | `--max-budget-usd` 플래그 추가 |
| v2.0.0 | Claude Agent SDK로 리브랜딩, `--agents` 플래그 |
| v1.0.82 | 요청 취소, `additionalDirectories` 옵션 |
| v1.0.59 | 도구 확인(tool confirmation) 지원 |

---

## 보안 관련 주요 패치

| 버전 | 내용 |
|------|------|
| v2.1.352 | MCP 도구 파라미터 단위 deny/ask 규칙 지원 |
| v2.1.347 | macOS·Linux·WSL에서 홈 폴더와 시스템 폴더 대상 `rm` 거부 검사 추가 |
| v2.1.346 | macOS·Linux 샌드박스에서 Claude Code 프로그램 자체를 읽기 전용으로 유지 |
| v2.1.345 | `sandbox.allowManagedExcludedCommandsOnly`로 샌드박스 제외 명령을 관리자만 지정 |
| v2.1.325 | zstd 압축 응답 디코딩 보안 문제 수정 |
| v2.1.321 | MCP OAuth 요청이 리다이렉트 때 refresh token 등 비밀 값을 다른 호스트로 보내던 문제 수정, 읽기 전용 Bash 명령이 권한 프롬프트 없이 샌드박스 밖에서 실행되던 문제 수정 |
| v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories`로 모든 권한 모드에서 작업 디렉터리 밖 쓰기 차단 |
| v2.1.310 | 파일 읽기 권한 프롬프트에 심볼릭 링크 대상 경로 표시 |
| v2.1.309 | Windows PowerShell에서 인자가 붙은 `Set-Location`·`cd`가 자동 승인되던 문제 수정 |
| v2.1.299 | MCP 허용 규칙을 이름이 정확히 같은 서버에만 적용, claude.ai 커넥터 프록시의 HTTP 리다이렉트 추적 중단 |
| v2.1.292 | PreToolUse hook 승인과 auto mode가 UNC 네트워크 경로 파일 읽기 권한 프롬프트를 우회하던 문제 수정 |
| v2.1.290 | `rg`, `git grep`처럼 와일드카드로 확장되는 읽기 전용 명령이 자동 승인되던 문제 수정 |
| v2.1.289 | 샌드박스 auto-allow에서 환경 변수 접두 뒤 명령이 Bash deny/ask 규칙을 피하던 문제 수정 |
| v2.1.288 | bypassPermissions 모드에서 `bash -c`·`sh -c` 안의 위험한 `rm`이 프롬프트 없이 실행되던 문제 수정 |
| v2.1.285 | 프로젝트 설정이 관리자 필수 샌드박스를 넓히거나 끄지 못하게 변경 |
| v2.1.260 | zsh `REPORTTIME`·`REPORTMEMORY`·`DIRSTACKSIZE` 할당에 숨긴 명령 치환이 자동 승인되던 문제 수정 |
| v2.1.257 | Bash `Read()`·`Edit()` deny 규칙이 `< file` 리다이렉트와 `tac`, `egrep`에 적용되지 않던 문제 수정 |
| v2.1.234 | 원격 파일 읽기·세션 복원·CLAUDE.md include에서 Windows NT 네임스페이스 `\??\` 경로 거부 |
| v2.1.232 | PowerShell 변수 쓰기 파라미터로 `$PSDefaultParameterValues`를 덮어쓰는 권한 우회 수정 |
| v2.1.196 | `claude mcp list`·`get`이 커밋된 `.claude/settings.json`으로 자체 승인된 `.mcp.json` 서버를 실행하지 않음 |
| v2.1.187 | `sandbox.credentials`로 샌드박스 명령의 자격 증명 파일·비밀 환경 변수 읽기 차단 |
| v2.1.161 | `claude mcp` list·get·add가 비밀 값을 출력하지 않도록 `${VAR}` 확장 중단, 자격 증명 헤더·URL 비밀 값 마스킹 |
| v2.1.160 | 셸 시작 파일 `.zshenv`·`.zlogin`·`.bash_login`과 `~/.config/git/` 쓰기 전 확인 프롬프트 |
| v2.1.149 | PowerShell 빌트인 cd 함수 권한 우회 수정, 샌드박스 write allowlist git worktree 수정, PowerShell prefix/wildcard allow 규칙 수정, 변수 추적 권한 분석 갭 수정 |
| v2.1.147 | 엔터프라이즈 로그인 제한 미적용 수정 |
| v2.1.145 | 변수 할당을 통한 권한 프롬프트 우회 수정, MCP 프롬프트 슬래시 커맨드 유효성 검증 오류 수정 |
| v2.1.136 | plan mode 파일 쓰기 미차단 수정, redacted thinking 블록 API 400 오류 수정 |
| v2.1.126 | `allowManagedDomainsOnly` 설정 무시 수정, Windows 클립보드 EDR 노출 수정 |
| v2.1.119 | `blockedMarketplaces` 강제 적용, `${ENV_VAR}` 미치환 수정 |
| v2.1.116 | 샌드박스 auto-allow 경로 안전성 확장, Indic 스크립트 렌더링 수정 |
| v2.1.113 | 위험한 삭제 대상 감지, Bash deny exec 래퍼 우회 수정, `find -exec` 자동 승인 차단, `Cmd+Backspace`/`Ctrl+U` 삭제 동작 수정 |
| v2.1.111 | 읽기 전용 bash 명령 권한 프롬프트 생략 (보안과 UX 균형), 429 rate-limit 오류 수정 |
| v2.1.110 | "Open in editor" 액션에서 신뢰되지 않은 파일명 기반 커맨드 인젝션 방지 강화, `PermissionRequest` hooks의 `updatedInput`이 `permissions.deny`에 재검증되지 않던 버그 수정, `setMode:'bypassPermissions'` 업데이트가 `disableBypassPermissionsMode` 정책 준수 |
| v2.1.101 | POSIX `which` 폴백 LSP 바이너리 탐지 커맨드 인젝션 취약점 수정, `permissions.deny` 규칙이 PreToolUse hook `permissionDecision: "ask"` 우회하는 버그 수정, 서브에이전트 worktree 격리 시 Read/Edit 접근 거부 수정 |
| v2.1.98 | 백슬래시 이스케이프 플래그 Bash 권한 우회 수정, 복합 Bash 명령 강제 프롬프트 우회 수정, `/dev/tcp`·`/dev/udp` 리다이렉트 프롬프트 미표시 수정, env-var 접두사 읽기 전용 명령 권한 수정, `grep -f`/`rg -f` 외부 패턴 파일 프롬프트 미표시 수정, Linux PID namespace 서브프로세스 샌드박싱 |
| v2.1.97 | `--dangerously-skip-permissions` protected path 승인 후 accept-edits 강등 수정, Bash 도구 env-var 접두사·네트워크 리다이렉트 권한 강화, managed-settings allow 규칙 삭제 후 재시작 전까지 활성 유지 버그 수정, `permissions.additionalDirectories` 세션 중 변경 미적용 수정 |
| v2.1.92 | Linux sandbox `apply-seccomp` 헬퍼 npm/native 빌드 모두 포함 |
| v2.1.90 | `.husky` 보호 디렉토리 추가 (acceptEdits 모드) |
| v2.1.89 | Edit/Read symlink 대상 경로 검증, auto 모드 사용자 제한 지시("don't push" 등) 반영 수정, autocompact 무한 루프 방지 |
| v2.1.86 | 공식 마켓플레이스 플러그인 스크립트 macOS/Linux "Permission denied" 수정 (v2.1.83 회귀) |
| v2.1.85 | `deniedMcpServers` 설정이 claude.ai MCP 서버 차단하지 않는 버그 수정 |
| v2.1.84 | `--mcp-config` CLI 플래그가 `allowedMcpServers`/`deniedMcpServers` 관리 정책 우회하는 취약점 수정, Partial clone 대량 blob 다운로드 방지 |
| v2.1.83 | `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`로 하위 프로세스에서 Anthropic/클라우드 자격 증명 제거 |
| v2.1.78 | 샌드박스 의존성 누락 시 자동 비활성화 대신 경고 표시, `bypassPermissions` 모드에서 `.git`/`.claude` 등 보호 디렉토리 쓰기 권한 수정 |
| v2.1.77 | PreToolUse hooks의 `"allow"` 반환이 `deny` 권한 규칙 우회하는 취약점 수정 (Enterprise managed settings 포함) |
| v2.1.74 | managed policy `ask` 규칙이 user `allow` 또는 skill `allowed-tools`에 의해 우회되는 취약점 수정 |
| v2.1.69 | gitignore 디렉토리에서 중첩 스킬 탐색 차단, `.mcp.json` 서버 자동 활성화 trust 다이얼로그 수정, symlink bypass 보안 수정 |
| v2.1.51 | `statusLine`·`fileSuggestion` hooks가 workspace trust 없이 실행되는 취약점 수정 |
| v2.1.38 | heredoc delimiter 파싱 보완 (command smuggling 방지) |
| v2.1.34 | bash permission bypass 취약점 수정 |
| v2.1.7 | wildcard permission rules 보안 취약점 수정 |
| v2.1.6 | shell line continuation을 통한 permission bypass 수정 |
| v2.1.2 | bash 처리 시 command injection 취약점 수정 |
| v2.0.24 | BashTool 샌드박스 모드 릴리스 |
| v1.0.124 | Bash tool permission check 보안 취약점 수정 |
| v1.0.120 | Bash permission check 보안 취약점 수정 |

---

> 이 페이지는 [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)를 기반으로 주요 변경사항만 발췌하여 정리한 것입니다. 전체 내용은 원본을 참고하세요.
