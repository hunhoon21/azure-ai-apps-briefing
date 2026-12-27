---
title: "GitHub 비밀 스캔, Anthropic OAuth 자격 증명 탐지 확대"
date: 2026-12-27 09:00:00 +0900
series: daily
period: "2026-12-26 09:00–2026-12-27 09:00"
description: "Anthropic OAuth 자격 증명 푸시 차단, gBench의 평가 비교, Codex 연휴 사용량 한도 관련 의견을 정리."
---

## 먼저 볼 것

**Anthropic OAuth를 쓰는 앱은 GitHub 저장소의 푸시 보호가 켜져 있는지 확인.** 새 탐지 규칙이 추가됐어도 푸시 보호가 꺼져 있으면 이 규칙으로 푸시를 차단하지 않음. 이미 노출된 자격 증명은 파일에서 지우는 데 그치지 말고 폐기하거나 교체.

## 오늘의 소식과 반응

### GitHub: Anthropic OAuth와 Baseten 키 탐지 확대

- **공식 공지 (12/27 05:43):** 푸시 보호(Push protection)를 켠 저장소에서는 Anthropic OAuth 액세스 토큰, 갱신 토큰, 클라이언트 비밀값을 포함한 푸시를 기본 차단. 공개 저장소에서 감지된 Baseten API 키는 발급사에 알림을 보냄. 두 동작은 별개. [GitHub 변경 내역](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)
- **실무 확인:** 공개 저장소에서는 무료로 제공. 조직의 비공개·내부 저장소는 GitHub Secret Protection 사용 여부를 확인. 기존에 유출된 키가 자동으로 폐기됐다고 가정하지 않음. [지원하는 비밀값과 알림 유형](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns)

### gBench 0.8.0: 같은 평가 문항으로 두 실행 비교

- **공식 릴리스 (12/27 01:29):** Google DeepMind의 평가 도구가 같은 문항에 대한 두 실행을 짝지어 비교하는 `gbench --compare`와 완료된 평가 결과를 읽는 Model Context Protocol(MCP) 서버를 추가. 사실 근거 평가도 추가했지만 새로운 모델 순위를 발표한 것은 아님. [gBench 0.8.0 릴리스](https://github.com/google-deepmind/gbench/releases/tag/v0.8.0)
- **실무 확인:** 모델이나 프롬프트를 바꿀 때 입력·채점 기준을 고정하고, 평균 점수뿐 아니라 어느 문항의 결과가 바뀌었는지 확인. [결과 비교 문서](https://google-deepmind.github.io/gbench/results/)

### Codex: 연휴 사용량 초기화는 계정에서 확인

- **X 공급사 팀원 발언 (12/26 15:40):** 며칠 동안 매일 사용량을 초기화하는 방안을 언급. 대상 요금제와 적용 일정이 확정됐다는 공지는 아님. [X 답글](https://x.com/thsottiaux/status/2136713824992731588)
- **X 의견 (12/26 15:46):** 같은 대화에서 Plus의 5시간 한도 때문에 사용이 어렵다며 변경을 요청한 답글이 있었음. 초기화가 실제로 적용됐는지, 어느 한도가 초기화되는지 확인한 사례는 아님. 장시간 작업은 계정의 남은 사용량과 초기화 시각을 직접 확인한 뒤 시작. [X 사용자 답글](https://x.com/RinSega01/status/2136715300725026985) · [Codex 요금과 사용량 안내](https://learn.chatgpt.com/docs/pricing#included-usage)

Reddit은 확인을 시도한 Codex 게시글에서 접근 제한이 걸려 원문과 댓글을 읽지 못했으므로 이번 호에 반영하지 않음.
