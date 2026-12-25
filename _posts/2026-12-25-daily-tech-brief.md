---
title: "Foundry 호스팅 에이전트, azd 확장 1.5.0 업데이트 전 송신 정책 확인"
date: 2026-12-25 09:00:00 +0900
series: daily
period: "2026-12-24 09:00–2026-12-25 09:00"
description: "Foundry 호스팅 에이전트의 송신 정책 변경, JetBrains용 Copilot 예약 실행 미리 보기, Google AI Studio의 앱 생성과 운영 지표를 구분해 정리."
---

## 먼저 볼 것

**Foundry 호스팅 에이전트에 `egressPolicy.mode`가 남아 있다면, 확장을 올리기 전에 외부 연결 정책부터 옮길 것.** 같은 제한이 참조 정책에 적용됐는지 확인한 뒤 새 에이전트 버전을 배포. 기존 최신 배포본에도 필드가 남아 있다면 로컬 설정만 수정해선 최적화 배포를 진행할 수 없음.

## 오늘의 소식과 반응

### Azure Developer CLI: 호스팅 에이전트 설정 형식 변경

- **공식 릴리스 (12/24 15:14):** Azure Developer CLI(`azd`) 에이전트 확장 1.5.0은 호스팅 에이전트 정의에 직접 적던 `egressPolicy.mode`를 더 이상 받지 않음. 네트워크 송신 제한은 책임 있는 AI(Responsible AI, RAI) 정책에 두고 `policies[].raiPolicyName`으로 참조. 확장이 정책을 자동으로 만들거나 옮기지는 않음. [확장 릴리스](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.5.0)
- **실무 확인:** `azd ai agent optimize deploy`가 원격 최신 버전의 기존 필드 때문에 중단되면, 지원 형식으로 수정한 새 버전을 먼저 배포한 뒤 다시 실행. 확장 릴리스만으로 Azure 서비스의 전체 리전 적용 여부를 판단하지 않음.

### JetBrains용 GitHub Copilot: 예약 실행 미리 보기

- **공식 공지 (12/25 04:35):** `cron` 표현식으로 자동화 실행 시각을 지정하고 실행 중인 작업을 중단하는 기능은 미리 보기. 에이전트 세션의 보조 승인(Assisted approvals)은 정식 제공. Model Context Protocol(MCP) 서버가 입력을 요청하면 채팅에서 양식을 열거나 브라우저 링크로 응답할 수 있음. [GitHub 변경 내역](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)
- **실무 확인:** 원격 접근을 켠 경우 다른 Copilot 클라이언트에서 이 컴퓨터에 세션을 만들 수 있고, 해당 허용 설정은 기본으로 켜짐. 조직에서 샌드박스 정책을 적용하면 로컬 에이전트 실행 환경이 꺼지는 변경도 함께 확인.

### Google AI Studio Build: 앱 생성 수는 운영 지표와 별개

- **공급사 측 설명 (12/25 06:34·07:06):** Google AI Studio 팀원이 Build에서 만든 앱이 5천만 개를 넘었다고 X에서 밝힘. 전체 생성 건수에 대한 설명이며 활성 사용자나 운영 유지율을 공개한 것은 아님. [X 원글](https://x.com/OfficialLoganK/status/2136213844511060276) · [후속 설명](https://x.com/OfficialLoganK/status/2136221886979911943) · [Build 제품 문서](https://aistudio.google.com/docs/aistudio-build-mode)
- **공개 반응:** X에서는 생성량만 보고 실제로 쓸 만한 앱이 얼마나 되는지 알기 어렵다는 취지의 반응이 있었음(12/25 07:00, 의견). Reddit에서는 개인 사이트를 만들어 본 한 사용자가 결과물이 전형적인 AI 생성 디자인처럼 보였다고 보고함(12/24 23:04, 개별 경험). 도입 검토에는 생성 건수보다 실제 사용자 흐름, 접근성, 배포 후 수정에 드는 시간을 확인. [X 답글](https://x.com/gnotnuk/status/2136220481070022821) · [Reddit 사용 보고](https://www.reddit.com/r/GoogleAIStudio/comments/1ysmezo/ia_studio_for_personal_webpages/)
