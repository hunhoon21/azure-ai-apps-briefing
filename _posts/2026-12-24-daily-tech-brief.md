---
title: "Codex CLI 0.180.0, 오래 걸리는 MCP 작업의 진행 상태 표시"
date: 2026-12-24 09:00:00 +0900
series: daily
period: "2026-12-23 09:00–2026-12-24 09:00"
description: "Codex CLI의 장기 작업 지원과 데이터베이스 변경 검토, Vibe Max 요금제, ChatGPT dot의 Mac 회의 메모를 정리."
---

## 먼저 볼 것

**Codex에서 오래 걸리는 도구 작업을 쓴다면, 업데이트 후 완료·오류가 제대로 전달되는지 먼저 확인.** 진행 상태가 보이는 것과 데이터베이스 변경을 맡겨도 되는 것은 별개. 개발 환경에서 확인하고 운영 반영은 기존 검토 절차를 유지.

## 오늘의 소식과 반응

### Codex CLI 0.180.0: 장기 도구 작업 추적

- **공식 릴리스 (12/23 10:47):** Model Context Protocol(MCP) 도구가 장기 작업을 반환하면 Codex가 완료까지 추적하고 터미널 화면과 `codex exec`에 진행 상태를 표시. `codex exec`와 `codex review`에서 추론 강도를 지정하는 `--effort`도 추가. [Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- **Reddit 의견·사용 사례 (12/24 03:31–05:20):** Supabase에 Codex를 연결한 개발자가 데이터베이스 변경을 어디까지 맡길지 질문. 한 답글은 개발 환경에서만 실행하고 운영 반영 전에 검토하자고 제안. 다른 답글은 에이전트가 변경 파일을 작성하면 사람이 검토한 뒤 기존 배포 절차로 적용하는 방식이 자신의 작업에 맞았다고 설명. 0.180.0의 장기 작업 기능을 검증한 사례는 아님. [Reddit 원글](https://www.reddit.com/r/codex/comments/1ys0iqv/how_much_are_you_guys_letting_codex_do_through/) · [개발·운영 분리 의견](https://www.reddit.com/r/codex/comments/1ys0iqv/comment/19ukiu6ojtcw1/) · [변경 파일 검토 사례](https://www.reddit.com/r/codex/comments/1ys0iqv/comment/19ukma9yhzwqq/)
- **실무 확인:** 연동 범위는 대상 프로젝트로 제한하고 조회만 필요하면 읽기 전용 사용. [Supabase 공식 권장 사항](https://supabase.com/docs/guides/ai-tools/mcp#security-risks)

### Mistral Vibe Max: 코딩 도구 한도 확대

- **공식 발표 (12/23 17:01):** Max는 월 74.99달러(세금 별도). 명령줄·개발 환경(IDE)·웹의 Vibe 사용량 한도를 Pro의 5배로 안내. 별도로 과금하는 API 요금과는 구분. [X 발표](https://x.com/MistralAI/status/2135646884492714155) · [공식 요금표](https://mistral.ai/pricing/)
- **X 의견 (12/23 17:31):** 다른 에이전트 실행 도구에서도 구독을 쓰고 싶다는 요청이 한 건 나옴. 지원 발표가 아니므로 외부 도구가 주 사용 경로라면 구독에 포함된다고 가정하지 않음. [X 답글](https://x.com/mythosrm/status/2135654616754721054)

### ChatGPT dot: Mac에서 회의 메모

- **제품 안내 (12/23 16:15):** 지원 대상인 Business·Enterprise 사용자의 macOS 앱에 순차 적용 중이며, Enterprise는 관리자가 먼저 활성화. 회의 참가자로 들어가는 봇이 아니라 Mac의 마이크와 시스템 오디오를 사용. [X 안내](https://x.com/gdb/status/2135635288143909067) · [공식 사용 가이드](https://learn.chatgpt.com/docs/dots/meetings)
- **실무 확인:** 참가자에게 자동으로 녹음을 알리지 않으므로 모두의 동의를 받은 뒤 시작. 메모 공유 전에 요약과 후속 조치를 확인. [OpenAI 도움말](https://help.openai.com/en/articles/20001546-the-meetings-plugin-in-chatgpt)
