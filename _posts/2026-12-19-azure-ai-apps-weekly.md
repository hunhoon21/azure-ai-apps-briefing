---
title: "GPT-4o 전환 준비와 GPT-6.3 Astra 정식 출시"
date: 2026-12-19 00:00:00 +0900
period: "2026-12-12–2026-12-18"
description: "1월에 종료되는 GPT-4o 배포를 먼저 확인. Astra 도입 비용과 처리 위치, 프롬프트 에이전트의 운영 버전 고정도 점검."
---

## 먼저 할 일

- **1월 14일 전 — GPT-4o 배포 확인.** Azure 퍼블릭 클라우드의 `gpt-4o` `2024-05-13`만 해당하는 기한. 배포 목록을 유형별로 분류하고, Provisioned는 대체 배포를 만들어 트래픽을 옮길 일정 확정. Global Batch는 자동 전환을 전제로 두지 말고 별도 전환 경로 확인.
- **다음 배포 전 — 운영 프롬프트 에이전트 버전 고정.** 운영 트래픽을 검증된 버전에 유지하고, 후보 버전을 지정해 응답 품질과 도구 호출을 확인한 뒤 전환.
- **Astra 검토 시 — 대상 구독과 처리 위치를 먼저 확인.** 한국 내 처리가 필수라면 아시아·태평양(APAC) Data Zone만으로 요건을 충족한다고 판단하지 않음.

## 이번 주 변경

### 12/15 · Microsoft Foundry에서 GPT-6.3 Astra 정식 출시

- **공식 발표:** Global Standard, Data Zone Standard(미국·유럽·아시아태평양), Global Provisioned Throughput, 미국 Data Zone Provisioned Throughput으로 제공. 실제 배포 가능 여부는 구독에서 확인. 오디오·비디오 인식과 장시간 실행 모드(persistent mode)는 후속 제공. [Foundry 공식 발표](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/gpt-6-3-astra-is-broadly-available-in-microsoft-foundry/4582566)
- **운영 판단:** 발표 기준 Global Standard에서는 토큰 100만 개당 짧은 컨텍스트의 입력·출력이 각각 8달러·40달러, 긴 컨텍스트는 16달러·60달러. 기존 모델과 비교할 때는 토큰 단가뿐 아니라 같은 업무를 끝내는 데 든 토큰 수, 응답 시간, 성공률을 함께 확인.
- **공개 반응 (12/12, Azure 외 재현 보고):** gbrain에서 OpenAI API의 Astra를 예산 제한과 함께 호출할 때 도구 자체 가격표에 모델이 없어 호출이 차단됨. Azure 장애나 Astra 모델 결함이 아니라 외부 도구의 가격표 갱신 문제. 자체 예산 제한이 있다면 새 모델 인식 여부 확인. [gbrain 공개 이슈](https://github.com/garrytan/gbrain/issues/11470)

### 12/14–15 · Foundry 에이전트 개발과 배포

- **12/15 공식 가이드:** 프롬프트 에이전트 정의를 Git에서 검토하고, GitHub Actions와 OpenID Connect(OIDC), Azure Developer CLI(`azd`)로 배포. `azd`의 프롬프트 에이전트 지원은 미리 보기. 기본 엔드포인트는 최신 버전을 따라가며, 예제 배포가 성공해도 응답 품질이나 후보 버전 호출 여부는 확인되지 않음. [프롬프트 에이전트 지속적 통합·배포(CI/CD) 가이드](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/)
- **12/14 공식 발표:** GitHub Copilot 앱의 Foundry 플러그인은 정식 출시. 프롬프트 에이전트용 Copilot 실행 환경(harness)은 공개 미리 보기이며, 로컬 Agent Inspector는 호스팅 에이전트 전용. [Foundry 플러그인 발표](https://devblogs.microsoft.com/foundry/plugin-for-microsoft-foundry-is-now-generally-available-in-the-github-copilot-app/)
- **공개 반응 (12/16·17, 호스팅 에이전트 사용자 보고):** 별도 구독의 `azd` 환경에서 프로젝트 연결에 실패한 사례와, Agent Framework(Python)·`gpt-5-nano` 조합에서 Responses API 스트림이 응답 도중 끊긴 사례. 프롬프트 에이전트 배포 가이드나 Astra의 결함을 보여 주는 사례는 아님. 해당 구성이라면 구독별 프로젝트 연결과 실제 스트리밍 응답을 각각 검증. [구독·프로젝트 연결 보고](https://github.com/Azure/azure-dev/issues/11178) · [스트리밍 사용 보고](https://github.com/microsoft/agent-framework/issues/10796)

### 12/17 · Azure Databricks Unity Ontology를 외부 에이전트에서 사용

- **공식 릴리스:** Model Context Protocol(MCP)로 업무 용어와 지표 정의를 조회하거나 사람이 검토할 지식 페이지 초안을 생성. 호출자 권한으로 실행되며 초안 생성에는 대상 도메인 권한이 필요. 12/16 정식 출시 표기는 Ontology Manager에 해당. MCP 제공 여부는 대상 워크스페이스에서 확인. [12/17 Azure Databricks 릴리스 노트](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december#use-unity-ontology-from-any-agent-with-mcp-tools) · [기능·권한 문서](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/unity-ontology)
- **공개 반응 (12/17, 평가·연동 제안):** Open Navigator는 공개 테이블 5개에서 업무 정의를 추가한 효과를 비교할 계획을 공개. Apache Airflow에서는 Unity Ontology 연동 문서와 워크스페이스 연결 조건 확인을 제안. 두 글에 정확도 개선이나 연동 검증 결과는 없음. [Open Navigator 평가 계획](https://github.com/getcommunityone/open-navigator/issues/4304) · [Airflow 문서 제안](https://github.com/apache/airflow/issues/79263)
- **운영 판단:** 자체 업무 질문 중 집계 기간, 제외 조건, 지표 분모를 알아야 맞힐 수 있는 문항으로 비교. 조회 권한이 다른 호출자의 답변도 따로 확인.

## 이전 공지 추적

- **2027/01/14 · `gpt-4o` `2024-05-13` 종료:** Global Standard와 Data Zone Standard는 종료 시 `gpt-5.1` `2025-11-13`으로 자동 전환. Provisioned는 수동 전환. Global Batch도 종료 대상이지만 자동 전환 대상이라고 명시되어 있지 않음. [Foundry 모델 종료 일정 — 12/19 확인](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule#azure-openai)
- **12/15 · DeepSeek 프리뷰 종료, Mistral 신규 사용 중단:** `DeepSeek-V4-Pro-0813` 프리뷰의 종료일은 12/15. `mistral-document-ai-2512`는 12/15부터 해당 버전을 배포한 적 없는 구독에서 사용 불가. 기존 사용 구독에는 2027/02/15 종료 전 `mistral-ocr-4-0`으로 문서 추출 품질 비교 권장. [모델 종료 일정 — 12/19 확인](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule) · [모델 지원 정책](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements#lifecycle-stages)
- **12/14 · Foundry Local·ONNX Runtime 저장소 복구 공지:** 저장소 4개는 12/10 공개 복구. 공지에 명시된 비인가 ONNX Runtime nightly 빌드 4개를 받았거나 설치한 경우 공식 릴리스로 교체. 공식 릴리스나 기본 브랜치 빌드만 사용했다면 별도 조치 없음. 12/17에 별도로 올라온 Mac에서의 Foundry Local 0.14.0 실행 실패 보고를 이 공지와 연결할 근거는 없음. [공식 공지와 해당 버전](https://devblogs.microsoft.com/foundry/foundry-local-repository-update/) · [Mac 실행 실패 보고](https://github.com/microsoft/foundry-local/issues/1398)

## 운영 이력

- **12/14 10:55–16:00 UTC · Azure DNS:** 서유럽(West Europe) 중심으로 Azure Private DNS를 포함한 DNS 조회에서 간헐 오류와 시간 초과 발생. 해당 시간대 앱 연결 오류가 있었다면 DNS 조회와 종속 서비스 연결을 구분해 확인.
- **12/13 17:20 UTC–12/14 11:55 UTC · Azure Storage:** 퍼블릭 클라우드 여러 리전의 일부 Storage 리소스와 Azure AI Search 등 종속 서비스에 영향. 12/14 04:30 UTC에 영향받은 데이터 접근의 99.9% 이상 복구, 11:55 UTC에 나머지 복구. [Azure 상태 이력 — 12/19 확인, 위 두 건의 공식 기록](https://azure.status.microsoft/en-us/status/history/)

공식 발표와 릴리스는 원문 표시일, 공개 이슈는 최초 게시일(한국 표준시) 기준. 재현 보고와 도입·평가 계획은 서비스 전체의 장애 범위나 성능을 입증하지 않음.
