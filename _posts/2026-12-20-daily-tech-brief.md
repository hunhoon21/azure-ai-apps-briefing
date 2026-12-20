---
title: "Codex의 방송 모드, 가려지는 범위부터 확인"
date: 2026-12-20 21:23:00 +0900
series: daily
period: "2026-12-19 09:00–2026-12-20 09:00"
description: "Codex 방송 모드에서 대화 제목이 가려지는지 확인. OpenCode와 Perplexity의 Gemini Helium 적용 범위도 점검."
---

## 먼저 볼 것

**Codex 화면을 공유한다면 대화 제목과 사이드바부터 확인.** 방송 모드가 나왔지만, 고정된 대화나 제목을 더 가리는 방안은 아직 제안 단계. 외부 시연에는 별도 작업 공간과 테스트 데이터를 쓰는 편이 안전함.

## 오늘의 소식과 반응

### Codex: 방송 모드 도입

- **제품팀 공개 안내 (12/20 05:20):** OpenAI 팀원이 X에서 방송 모드(Streamer Mode)가 적용됐다고 알림. 고정된 대화·사용자 지정 섹션을 숨기거나 제목을 첫 글자로 줄이는 방안은 별도 답글에서 의견을 요청한 제안으로, 출시 기능이 아님. [출시 안내](https://x.com/trq212/status/2134383291226787907) · [사이드바 제안](https://x.com/trq212/status/2134383293135200449)
- **X 의견 (12/20 05:24·05:26):** 첫 글자가 같은 대화는 구별하기 어렵다는 지적과, 방송할 프로젝트만 보이는 별도 작업 공간을 두자는 제안이 나옴. 두 답글은 설계 의견이며 현재 제품 동작을 확인한 사용 보고는 아님. [제목 구분 문제](https://x.com/KyrelleBuckley/status/2134384456366784949) · [별도 작업 공간 제안](https://x.com/Skins_Dev/status/2134384962308649077)

### Gemini Helium: OpenCode 기본 모델과 Perplexity 선택지에 추가

- **공급사 발표 (12/19 09:42):** Perplexity가 X에서 Search와 Computer의 모델 선택기에 Helium을 추가했다고 발표. [Perplexity 원문](https://x.com/perplexity_ai/status/2134086822766759970) · [Google 모델 발표—집계 기간 이전](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- **공식 릴리스 (12/20 06:22):** OpenCode `2.6.5`는 Google AI 요금제를 쓰는 새 세션과 터미널 UI 로그인에서 Helium을 `high` 추론 설정으로 기본 선택. 이미 구성한 기본 모델은 유지. [OpenCode 2.6.5 릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)
- **Reddit 의견 (12/20 05:41):** Perplexity의 Helium 공지에 기존 Carbon이 더 낫다는 선호가 한 건 올라옴. 댓글만으로 Carbon 제거 범위나 두 모델의 성능 차이를 확인할 수는 없음. [Reddit 공지](https://www.reddit.com/r/perplexity_ai/comments/1yoss5w/gemini_helium_is_now_live_on_perplexity/) · [댓글](https://www.reddit.com/r/perplexity_ai/comments/1yoss5w/comment/19udibwkh8i80/)
- **실무 확인:** 같은 모델이라도 앱마다 기본 추론 설정과 선택지가 다름. 업그레이드 후 실제 선택된 모델을 확인하고, 평소 작업으로 완료 시간과 사용량을 비교.
