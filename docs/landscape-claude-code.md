# 비교 메모: Claude Code Projects · Channels

로드맵을 정할 때 참고하는 메모입니다. 2026-12-06 기준 공개 기사와 공식 문서를 읽고 정리했습니다. 직접 써 보고 확인한 내용은 아닙니다. Projects는 베타라서 세부 내용(동시 실행 수, 사용량, 로컬 실행 여부)이 기사마다 다르고 바뀔 수 있습니다.

## 1. Claude Code Projects (2026-09-17 재출시, 베타)

**무엇인가**: 진행자 에이전트가 큰 개발 목표를 작은 작업(thread)으로 나눠 여러 Claude Code 클라우드 세션에 동시에 맡기는 기능입니다.

- 작업마다 클라우드 세션, 브랜치, 저장소 사본이 따로 생깁니다.
- 작업들이 프로젝트 기억, 목표, 파일, 산출물을 공유합니다.
- Team·Enterprise 제공과 로컬 실행은 "추후"라고 알려져 있습니다.
- 여러 작업을 동시에 돌리면 토큰 사용량도 그만큼 늘어난다는 보도가 있습니다.

### AgentAgency와 같은 점

| Claude Code Projects | AgentAgency |
|---|---|
| 진행자가 목표를 여러 작업으로 나눔 | 진행자 AI, 하위 작업 분할 |
| 작업마다 세션·브랜치 | 작업 공간, `aa/task-…` 브랜치 |
| 공유 기억·목표·파일 | PostgreSQL 기억, Context Builder |
| PR로 결과 제출 | GitHub PR → 승인 후 병합 |

### Claude 쪽이 나은 점

- 공식 클라우드에서 실행됩니다. 작은 서버의 메모리·스왑, CLI 로그인, 세션 끊김 문제가 없습니다. 2026년 11월에 AgentAgency에서 고친 문제 상당수가 이 종류였습니다.
- 동시 실행 규모가 큽니다.
- Claude Code와 바로 이어져 있어 유지보수 부담이 없습니다.

### AgentAgency에만 있는 것

1. **여러 회사 AI가 섞인 팀**: Claude가 만들고 Codex가 리뷰하는 식의 교차 검증. Projects는 Claude만 씁니다.
2. **가진 구독 전부 활용**: Claude, ChatGPT(Codex), Cursor, Gemini 구독을 함께 씁니다. 종량제 API는 자동 전환하지 않습니다.
3. **자체 호스팅**: 대화, 기억, 작업 상태가 내 서버 DB에 남습니다.
4. **사람 같은 팀 경험**: 세계관, 성격별 말투, 카톡 같은 대화, 단톡방 같은 토론.
5. **위험도별 승인과 자동 진행**: 운영 배포, 삭제, 유료 API는 자동 진행 중에도 다시 묻습니다.
6. **코딩 밖의 업무**: 출처가 달린 보고서를 만드는 Research Agency.

## 2. Claude Code Channels (2026-03 출시)

**무엇인가**: 실행 중인 Claude Code 세션 하나를 Telegram이나 Discord 봇과 연결해, 폰에서 지시하고 같은 채팅으로 답을 받는 기능입니다. 원격 조종용 통로에 가깝습니다.

- 설정: BotFather 봇 생성 → `/plugin install telegram@claude-plugins-official` → `/telegram:configure <토큰>` → `claude --channels plugin:telegram@claude-plugins-official` → `/telegram:access pair <코드>`, `/telegram:access policy allowlist`
- 세션이 켜져 있는 동안에만 동작합니다. 꺼져 있을 때 온 메시지는 사라진다는 사용기가 있습니다.
- Claude 하나와의 1:1 대화입니다. 팀, 역할, 승인 절차, 기억 DB는 없습니다.

| | Channels | AgentAgency |
|---|---|---|
| 구조 | Claude 세션 1개 ↔ 봇 | 진행자 + 여러 에이전트(Claude·Codex·Cursor·Gemini) |
| 대화 | 1:1 지시와 답변 | 단톡방 토론, 프로젝트별 Topic |
| 작업 흐름 | Claude Code가 하는 대로 | 기획 → 구현 → 품질 게이트 → 교차 리뷰 → PR → 승인 |
| 기억 | 세션 맥락 | PostgreSQL 영구 저장 |
| 승인 | Claude Code 권한 설정 | 위험도별 승인 카드, 자동 진행 |

같은 서버에서 함께 쓸 때: 봇 토큰은 따로 만들어야 합니다. 같은 토큰을 두 프로그램이 Long Polling하면 Telegram이 충돌 오류(409)를 내서 한쪽이 멈춥니다. 1GB 서버에서는 Claude Code 세션을 하나 더 상주시키면 메모리가 빠듯합니다.

## 3. 로드맵 시사점

**방향**: "Claude만 쓰는 코딩 팀"으로는 공식 기능과 경쟁하지 않습니다. 겹치지 않는 쪽에 집중합니다.

> 여러 AI 회사가 한 팀으로 일하고, 서로 리뷰하고, Telegram에서 성격대로 대화하는 내가 소유한 AI 회사

후보 (우선순위 미정):

- **교차 모델 리뷰 강화**: 구현과 리뷰를 다른 회사 모델이 맡는 것을 기본으로 하고, 모델별로 잘 잡아낸 문제를 성과 지표로 보여 주기.
- **의견 비교**: 같은 질문에 Claude·Codex·Gemini가 각자 답하고 진행자가 차이를 정리.
- **에이전트별 Telegram 봇 (3단계)**: 에이전트마다 자기 이름과 프로필로 말하게 해서 단톡방 경험 완성.
- **무거운 실행은 외부로**: 작은 서버는 조율과 기억만 맡고, 구현은 Codex Cloud처럼 클라우드 실행기로 보내는 방식을 넓히기. Claude Code Projects를 실행기로 쓸 수 있는 공식 방법이 생기면 검토(쿠키·비공식 세션 자동화는 쓰지 않는다는 원칙 유지).
- **함께 쓰기 안내**: 큰 Claude 전용 작업은 Projects, 아이디어 회의·교차 리뷰·여러 모델 비교는 AgentAgency로 나누는 사용법을 문서화.

## 출처

- [Claude Code Projects Gets a Major Relaunch for Managing Parallel AI Agents in the Cloud (iTechPost)](https://www.itechpost.com/articles/237367/20260918/claude-code-projects-gets-major-relaunch-managing-parallel-ai-agents-cloud.htm)
- [Claude Projects Threads: How Anthropic's New Agentic Coordinator Works (MindStudio)](https://www.mindstudio.ai/blog/claude-projects-agentic-os-threads)
- [Anthropic Turns Claude Code Into a Multi-Agent Team With New Projects Beta (Startup Fortune)](https://startupfortune.com/anthropic-turns-claude-code-into-a-multi-agent-team-with-new-projects-beta/)
- [Claude Code Projects Brings Coordinated Cloud Agents (CCTest)](https://cctest.ai/en/articles/claude-code-reworks-projects-for-coordinated-cloud-agents)
- [Anthropic keeps pushing Claude Code toward autonomous coding (The Decoder)](https://the-decoder.com/anthropic-keeps-pushing-claude-code-toward-autonomous-coding-with-new-parallel-agent-workflows/)
- [Claude Code Channels 공식 문서](https://code.claude.com/docs/ko/channels)
- [I Set Up Claude Code Channels with Telegram on Day One (Medium)](https://medium.com/@craig_mccart/i-set-up-claude-code-channels-with-telegram-on-day-one-heres-what-the-docs-don-t-tell-you-3f6c9e1a4d59)
- [Claude Code Channels — event-driven AI agents (htek.dev)](https://htek.dev/articles/claude-code-channels-anthropic-event-driven-ai-agents)
