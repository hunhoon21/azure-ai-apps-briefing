---
title: "vLLM 0.36.0: 모델·GPU·API 조합별로 업그레이드 검증"
date: 2026-12-26 09:00:00 +0900
series: daily
period: "2026-12-25 09:00–2026-12-26 09:00"
description: "vLLM 서빙 변경, Copilot CLI 사전 릴리스의 GitHub 인증 분리, Antigravity 한국어 지원과 사용량 경험을 정리."
---

## 먼저 볼 것

**vLLM 0.36.0은 운영 환경과 같은 모델·GPU 조합에서 먼저 검증.** 릴리스에 나온 가속 기능은 특정 하드웨어와 실행 방식에 해당함. 기존 이미지와 새 이미지에 같은 입력을 넣어 첫 토큰 지연, 출력 품질, 도구 호출 결과를 비교한 뒤 전환.

## 오늘의 소식과 반응

### vLLM 0.36.0: 추론 서버의 모델·API 지원 확대

- **공식 릴리스 (12/25 19:21):** Qwen4 혼합 전문가(Mixture of Experts, MoE) 모델 지원을 NVIDIA·AMD ROCm·Intel XPU에 추가. NVIDIA Hopper에서는 FlashAttention 4를 통한 FP8 키·값(KV) 캐시 처리를 지원하고, Rust 프런트엔드에는 Anthropic Messages API 경로를 추가. [vLLM 0.36.0 릴리스](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)
- **실무 확인:** Azure 가상 머신이나 Azure Kubernetes Service(AKS)에 직접 운영하는 vLLM에도 검토할 변경. Azure 관리형 모델 서비스의 기능 추가는 아님. Messages API를 쓰는 앱은 기존 요청 형식과 스트리밍·도구 호출을 그대로 처리하는지 별도 확인.

### GitHub Copilot CLI: 기본 GitHub 도구 인증 분리

- **공식 사전 릴리스 (12/26 05:18):** `1.0.130-10`에서 기본 GitHub Model Context Protocol(MCP) 서버에 별도 인증을 설정할 수 있게 됨. 일부 형식의 URL에서 잘못된 호스트를 기준으로 차단 규칙을 확인하던 문제도 수정. 정식 채널 변경과는 구분. [Copilot CLI 사전 릴리스](https://github.com/github/copilot-cli/releases/tag/v1.0.130-10)
- **실무 확인:** 별도 인증을 검토한다면 필요한 저장소와 권한만 부여하고, 차단 규칙과 승인 안내가 예상대로 동작하는지 확인.

### Google Antigravity: 한국어 화면 제공

- **공식 X 안내 (12/25 14:53):** 데스크톱 앱이 한국어를 포함한 30개 언어를 지원. 시작할 때 시스템 언어를 따르고, 설정에서 재시작 없이 바꿀 수 있음. 변경 내역에는 재로그인 전 언어 메뉴가 보이지 않던 문제를 2.43.1에서 수정했다고 명시. [X 원글](https://x.com/antigravity/status/2136339492994711864) · [Antigravity 변경 내역](https://antigravity.google/docs/changelog/)
- **공개 반응:** X 답글에서는 중국어 간체 화면을 반기는 의견이 있었음(12/25 15:34, 기능에 대한 의견). 별도 Reddit 글에서는 Ultra 요금제로 복잡한 코드 감사를 하다가 약 두 시간 만에 한도에 닿았다고 보고한 반면, 같은 글의 다른 사용자는 장시간 써도 한도에 닿지 않았다고 답함(12/25 20:31–22:01, 사용 보고). 사용 조건이 같지 않아 요금제별 지속 시간으로 일반화할 수 없음. [X 답글](https://x.com/u4VZkuHDS387958/status/2136349826455683277) · [Reddit 사용 보고](https://www.reddit.com/r/AntigravityGoogle/comments/1yt90mp/just_in_2_hrs_ultra_plan_out_of_usage/) · [작업 범위 설명](https://www.reddit.com/r/AntigravityGoogle/comments/1yt90mp/comment/19unjfph3scdd/) · [다른 사용 경험](https://www.reddit.com/r/AntigravityGoogle/comments/1yt90mp/comment/19unn74ik0811/)
