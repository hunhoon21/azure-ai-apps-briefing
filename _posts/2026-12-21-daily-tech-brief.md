---
title: "OpenCode 원격 플러그인, 서버별 설정부터 확인"
date: 2026-12-21 09:00:00 +0900
series: daily
period: "2026-12-20 09:00–2026-12-21 09:00"
description: "OpenCode의 원격 플러그인은 실험 기능. Qwen Code의 재시도 수정과 Grok Bot 데이터 사용 관련 공개 반응도 확인."
---

## 먼저 볼 것

**OpenCode 원격 플러그인은 운영 서버에 바로 켜기보다 테스트 서버에서 먼저 확인.** 서버를 바꿨을 때 표시되는 플러그인과 참조하는 설정이 예상과 일치하는지 확인하고, 기존 화면 꾸미기 플러그인도 따로 점검.

## 오늘의 소식과 반응

### OpenCode 2.6.6: 웹과 원격 서버의 화면 플러그인

- **공식 릴리스 (12/20 16:28):** 화면 플러그인(GUI plugin)을 OpenCode Web과 Desktop에 연결한 원격 `opencode serve` 서버에서 쓸 수 있게 됨. 실험 기능이며 플러그인 검색과 자격 증명 참조 범위는 서버별로 나뉨. [2.6.6 릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)
- **Reddit 사용 보고 (12/21 05:12·05:37):** 한 사용자는 Desktop에서 메모리 사용량이 줄었다고 보고했고, 답글에서 CLI(명령줄 인터페이스)가 아닌 Desktop 사용이라고 명시. 동일 환경의 전후 비교는 공개하지 않음. 다른 사용자는 플러그인으로 화면 스타일을 바꾸던 기능이 돌아오길 바란다고 밝힘. 원격 플러그인 지원이 예전 스타일 변경과의 호환을 뜻하지는 않음. [Desktop 사용 보고](https://www.reddit.com/r/opencode/comments/1ypnw3v/my_opinion_on_new_opencode_update_266/) · [사용 환경 답글](https://www.reddit.com/r/opencode/comments/1ypnw3v/comment/19ufae3m32ep1/) · [스타일 변경 의견](https://www.reddit.com/r/opencode/comments/1ypnw3v/comment/19ufad168biec/)

### Qwen Code 0.30.9: 429 재시도 수정

- **공식 릴리스 (12/21 03:54):** 0.30.8에서 HTTP 429(요청 한도 초과)가 발생했을 때 재시도 간격이 과도하게 늘어나는 문제를 수정. 로컬 관리형 에이전트를 미리 시작해 두는 기능도 추가됐지만 별도로 켜야 함. [0.30.9 릴리스](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9)
- **실무 확인:** 0.30.8에서 요청 한도에 걸린 뒤 작업이 오래 멈췄다면, 업데이트하고 같은 요청량에서 429 발생과 재시도 대기 시간을 구분해 확인. 재시도 수정이 공급사 요청 한도를 늘리는 것은 아님.

### Grok Bot: 데이터 사용 설명과 설정 확인

- **X 공급사 측 설명 (12/21 00:23):** Grok Bot이 답을 틀리거나 작업을 끝내지 못한 사례를 제품 개선에 활용하려는 취지라고 설명. 게시글만으로 수집 범위나 보존 기간이 정해졌다고 볼 수는 없음. [X 원글](https://x.com/elonmusk/status/2134671113447731499)
- **X 사용 보고 (12/21 00:42):** 한 사용자는 모바일과 데스크톱에서 관련 설정이 비활성화돼 켤 수 없었다고 보고. 적용 범위나 원인은 확인되지 않음. 업무용으로 검토한다면 사용하는 제품의 데이터 처리 조건을 먼저 확인하고, 확인 전에는 민감한 작업 기록을 보내지 않음. [X 답글](https://x.com/rheddle/status/2134675701169054044)
