---
title: "Pydantic AI 2.85.0: 업데이트 전 MCP 도구 반환 형식 확인"
date: 2026-12-29 09:00:00 +0900
series: daily
period: "2026-12-28 09:00–2026-12-29 09:00"
description: "Pydantic AI의 MCP 호환성 변경, Codex Cloud의 iOS 미리 보기 범위, Unsloth Qwen4 양자화 평가를 정리."
---

## 먼저 볼 것

**Pydantic AI에서 MCP 도구의 반환 스키마를 직접 읽는 코드가 있다면 2.85.0 적용 전에 확인.** `return_schema`가 `{ "result": ... }` 전체가 아니라 `result` 안의 값을 바로 설명하도록 바뀜. 기존 도구 호출과 결과 검증이 그대로 이어지는지 점검한 뒤 업데이트.

## 오늘의 소식과 반응

### Pydantic AI 2.85.0: MCP 스킬과 반환 스키마 변경

- **공식 릴리스 (12/29 02:07):** Model Context Protocol(MCP) 서버의 스킬을 필요할 때 불러오는 기능이 추가됨. 도구의 `return_schema`는 `result` 안의 값을 직접 기술하도록 변경. Pax에서는 신뢰하지 않는 폴더의 보조 에이전트를 실행하기 전에 사람의 승인이 필요함. [Pydantic AI 2.85.0 릴리스](https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0)
- **실무 확인:** 새 스킬을 발견하는 것과 실행을 허용하는 권한을 별개로 검토. 기존 도구의 구조화된 결과를 샘플로 비교하고, 형식이 맞지 않을 때 호출 앱이 오류를 알리는지 확인.

### Codex Cloud: iPhone·iPad 앱을 브라우저에서 미리 보기

- **공식 X 안내 (12/29 03:38):** 데스크톱이나 모바일에서 Codex Cloud에 iOS 앱을 설명하고 채팅 옆에서 동작을 확인하며 수정할 수 있음. OpenAI 도움말 기준으로 Codex Cloud를 쓸 수 있는 Plus·Pro·Business가 대상. [OpenAI Developers 원글](https://x.com/OpenAIDevs/status/2137619257206976604) · [Codex Cloud 도움말](https://help.openai.com/en/articles/20001545-using-codex-cloud)
- **실무 확인:** 브라우저 미리 보기 링크를 열어도 기기에 앱이 설치되지는 않음. 화면과 흐름을 빠르게 검토하는 데 쓰고, 네이티브 앱의 빌드·서명·설치는 Xcode가 있는 Mac에서 별도로 진행.

### Unsloth: Qwen4용 Dynamic 3.5 양자화 모델 공개

- **공식 발표 (Desktop 베타 공개 12/29 00:48):** Unsloth가 Qwen4-35B-A3B의 새 GGUF 양자화 모델을 공개하고 긴 입력을 사용한 코딩 평가 결과를 공유. 공급사가 선택한 모델과 평가 조건의 결과이며 다른 용도의 품질을 보장하지 않음. [Unsloth 평가 문서](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs) · [Desktop 베타 릴리스](https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta)
- **Reddit 의견과 공급사 답변:** 한 댓글은 코딩 중심 평가로 창작 등 다른 작업의 거동까지 판단할 수 있는지 물음(12/29 04:16). 다국어 품질 질문에 Unsloth 측은 보정에 여러 언어 데이터를 넣었지만 다국어를 별도로 검증하지 않았다고 답함(12/29 02:25). 국내 서비스에 적용한다면 코딩 점수와 별개로 실제 한국어 입력과 구조화 출력부터 비교. [공급사 Reddit 원글](https://www.reddit.com/r/LocalLLaMA/comments/1yvptcd/introducing_qwen4_dynamic_v35_unsloth_ggufs/) · [평가 범위 의견](https://www.reddit.com/r/LocalLLaMA/comments/1yvptcd/comment/19utgkjor0yrl/) · [다국어 평가 답변](https://www.reddit.com/r/LocalLLaMA/comments/1yvptcd/comment/19utbn2y56802/)

X에서는 Codex 공식 원글을 확인했으나 답글은 직접 확인하지 못해 인용하지 않음.
