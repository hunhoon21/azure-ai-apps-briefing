---
title: "CrewAI 1.15.56: 브라우저 도구와 배포 검사 수정"
date: 2026-12-28 09:00:00 +0900
series: daily
period: "2026-12-27 09:00–2026-12-28 09:00"
description: "CrewAI 업데이트 후 브라우저 도구와 배포를 검증하고, Gemini 암호 분석 보호 조치와 Google AI Studio 외부 배포 계획을 구분해 정리."
---

## 먼저 볼 것

**CrewAI에서 로그인 상태를 사용하는 브라우저 도구가 있다면 1.15.56으로 업데이트하고 사이트 이동과 인증 흐름을 확인.** 이번 버전은 Selenium 도구가 쿠키를 원래 사이트에만 보내도록 수정함. 로그인 뒤 여러 사이트를 오가는 작업은 테스트 환경에서 먼저 확인.

## 오늘의 소식과 반응

### CrewAI 1.15.56: 브라우저 쿠키 전송과 배포 검사 수정

- **공식 릴리스 (12/28 06:56):** `SeleniumScrapingTool`의 쿠키 전송 범위를 원래 사이트로 제한. 배포 검사 중 프로젝트 파일이 NumPy 같은 라이브러리 대신 로드되는 문제와 계획을 세운 채팅에서 도구 결과가 사라지던 문제도 수정. [CrewAI 1.15.56 릴리스](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56)
- **실무 확인:** 브라우저 도구의 로그인·사이트 이동과 배포 검사, 후속 단계에서 이전 도구 결과를 사용하는 흐름을 각각 확인. Azure나 브라우저 자체의 변경이 아니라 CrewAI 패키지 업데이트임.

### Gemini Carbon·Neon: 암호 분석 관련 보호 조치 적용 중

- **공급사 공지 (12/27 원문 표시일):** Google DeepMind가 널리 쓰이는 암호 체계를 약화하는 요청을 제한하기 위해 Gemini Carbon과 Neon에 보호 조치를 순차 적용. 양자내성암호(Post-Quantum Cryptography, PQC) 전환과 보안 검토 같은 방어 목적은 계속 지원한다는 설명이며, 정상 요청도 일부 거절될 수 있다고 밝힘. [DeepMind 공지](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)
- **실무 확인:** 암호 라이브러리 전환이나 코드 검토에 Gemini를 연결했다면 정상 업무 요청으로 회귀 검증. 모델이 요청을 거절할 때는 작업을 완료로 처리하지 않고 사람이 검토할 수 있도록 남김.

### Google AI Studio: 외부 코딩 에이전트에서 배포하는 기능은 테스트 중

- **X 제품팀 설명 (12/28 02:22):** Antigravity, Codex, Claude Code 등에서 Google AI Studio로 무료 배포하는 기능을 조기 접근으로 테스트 중이라고 설명. 출시일·연동 방식·사용량 한도는 밝히지 않음. [X 원글](https://x.com/OfficialLoganK/status/2137237622418530322)
- **X 의견 (12/28 03:22):** 명령줄 도구(CLI)를 뜻하는지 묻는 답글이 있었으나, 제품팀 원글은 CLI를 명시하지 않음. 당장 배포가 필요하다면 공식 문서에 나오는 AI Studio Build의 Cloud Run 게시 경로와 적용 가능한 요금을 확인. [X 답글](https://x.com/AunySillyMe/status/2137252812782543288) · [Build 게시 문서](https://aistudio.google.com/docs/aistudio-build-mode#deploy-or)

Google AI Studio 관련 Reddit 목록에는 접근 제한이 있었고, 열람 가능한 다른 글에서도 이 기능을 직접 사용했다는 보고는 확인하지 못함.
