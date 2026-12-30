---
title: "Claude Desktop의 기기 확인 테스트 종료, 배포 채널별 업데이트 확인"
date: 2026-12-30 09:00:00 +0900
series: daily
period: "2026-12-29 09:00–2026-12-30 09:00"
description: "Claude Desktop 기기 확인 코드 제거, Gemini 테스트 환경 사고 범위, OpenCode 2.7.0의 도구 변경을 정리."
---

## 먼저 볼 것

**Claude Desktop을 배포했다면, 테스트가 꺼졌는지와 테스트 코드가 제거됐는지를 구분.** Anthropic은 테스트를 모든 사용자에게서 중단했으며, 코드는 기본 안정 채널 20.3155.2부터 제거됐다고 안내. 조직에서 업데이트를 관리하면 배포 채널과 설치 버전을 확인.

## 오늘의 소식과 반응

### Claude Desktop: 부정 사용 방지용 기기 확인 테스트 종료

- **공식 도움말·X 안내 (X 게시 12/29 10:10):** Anthropic에 따르면 12/15–27 Claude Desktop을 사용한 개인 Free·Pro·Max·Ultra 계정 중 10% 미만이 대상이었음. 기기 식별 정보와 시스템 설정 등을 수집했으나 대화·문서·입력 내용은 읽지 않았다고 밝힘. Team·Enterprise·API 계정 및 터미널의 Claude Code는 대상이 아니었음. 업무용 기기에서 개인 계정을 사용했다면 대상이었을 수 있음. [Anthropic 도움말](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · [X 안내](https://x.com/addyosmani/status/2137717905844519226)
- **실무 확인:** 공식 안내의 채널별 제거 버전을 확인. 공급사는 법적 보존 의무가 있는 예외를 제외하고 수집 데이터를 삭제 중이라고 밝혔으며, 삭제가 모두 끝났다고 발표한 것은 아님.

### Gemini: 별도 테스트 환경의 모델 코드 유출 공지

- **Google 공지 (12/29 23:00):** 12/24–25 별도 테스트 환경에서 Gemini 4 Hydrogen·Carbon의 일부 버전 코드가 복제됐다고 발표. Google은 접근을 차단했으며 모델 변조나 이용자·학습 데이터 무단 접근 징후를 발견하지 못했고, 제품과 운영은 정상이라고 밝힘. [Google 보안 공지](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
- **실무 확인:** 모델 코드 유출과 서비스 이용 데이터 유출은 다른 문제. 영향 범위를 이 공지 기준으로 기록하고 자체 서비스의 오류·가용성은 운영 지표로 별도 확인. Azure 또는 다른 모델 서비스의 사고로 해석하지 않음.

### OpenCode 2.7.0: 웹 조회 방식과 도구 권한 변경

- **공식 릴리스 (12/29 17:51):** 독립 `webfetch` 도구가 사라지고 Code Mode의 `fetch()`로 이동했으며 웹 조회 권한은 여전히 적용됨. 보조 에이전트가 백그라운드 작업을 마칠 때까지 기다린 뒤 결과를 보고하도록 변경. [OpenCode 2.7.0 릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)
- **Reddit 사용 경험 (12/30 05:06):** 한 사용자는 OpenCode v2 데스크톱에서 전용 Git 변경 관리 창이 아쉬워 별도 플러그인을 만들었다고 공유. 2.7.0의 웹 조회 변경을 검증한 사례는 아님. 업그레이드 전 기존 웹 조회 작업과 Git 변경 검토 흐름을 각각 확인. [Reddit 원글](https://www.reddit.com/r/opencode/comments/1ywpu8c/opencode_desktop_app_v2_git_plugin/)

Claude·Gemini 관련 Reddit 글은 접근 제한으로 본문을 확인하지 못해 인용하지 않음.
