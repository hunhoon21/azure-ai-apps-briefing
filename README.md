# Azure AI Apps 주간 브리핑

매주 운영에 영향을 주는 Azure AI 변경을 골라 조치와 기한, 공식 발표, 공개 사용자 경험을 정리한다.

## 주간 발행

1. [`templates/weekly.md`](templates/weekly.md)를 복사해 `_drafts/`에서 초안을 작성한다. 발행할 글은 `_posts/YYYY-MM-DD-azure-ai-apps-weekly.md`에 둔다. 파일명과 `date`는 발행일, `period`는 한국 표준시 기준 직전 7일, `description`은 홈 요약이다.
2. 한 주 새 변경과 이전 공지의 후속 기한을 나눈다. 배포·리전·버전·지원 단계와 운영에서 확인할 조건을 적고 아래 출처 기준으로 검토한다.
3. 로컬에서 최신 글과 아카이브 링크를 확인한다. 공개 범위 승인을 받은 글만 리뷰 후 게시 브랜치에 병합한다. `_drafts/`는 커밋하거나 게시하지 않는다.

## 로컬 확인

Ruby 3.3과 Bundler가 필요하다. GitHub Pages와 같은 Jekyll 3.10.0으로 빌드하며 별도 플러그인은 쓰지 않는다.

```sh
bundle install
bundle exec jekyll build --strict_front_matter
bundle exec jekyll serve --host 127.0.0.1
```

`http://127.0.0.1:4000/azure-ai-apps-briefing/`에서 홈 → 아카이브 → 개별 글을 확인한다.

## GitHub Pages 게시

공개 범위와 저장소를 승인받은 뒤, GitHub의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch → `main` → `/(root)`**를 선택한다. Pages가 표시한 주소에서 홈, 아카이브, 최신 글을 확인한다. 저장소가 비공개여도 Pages 사이트는 외부에 공개될 수 있으므로 게시 범위를 따로 확인한다. 생성된 `_site/`는 커밋하지 않는다. [GitHub Pages 게시 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 출처와 편집 기준

- **공식 근거:** [Azure Updates](https://www.microsoft.com/releasecommunications/api/v2/azure/rss), [Foundry 제품 블로그](https://devblogs.microsoft.com/foundry/), Microsoft Learn 릴리스 노트·수명 주기 문서, [Azure 상태 이력](https://azure.status.microsoft/en-us/status/history/)을 우선한다. 고정 발표는 게시일, 계속 갱신되는 문서는 확인일, 장애는 영향 시간과 시간대를 적는다.
- **공개 반응:** 실제 사용 보고, 제3자 재현, 도입·평가 계획, 공급사 설명을 구분한다. 관찰된 버전·환경과 원문을 붙인다. 한 건의 오류를 전체 서비스 장애로, 평가 계획을 성능 개선 결과로 쓰지 않는다. 공개가 승인되지 않은 자료나 식별 정보는 넣지 않는다.
- **편집 참고:** [Daily Tech Brief](https://github.com/hellices/daily-tech-brief)의 핵심 요약과 날짜순 아카이브, [AWS 한국 블로그의 출시 선별](https://aws.amazon.com/ko/blogs/korea/author/channy-yun/)과 [Last Week in AWS](https://www.lastweekinaws.com/)의 운영자 관점, [토큰 사용량 분석](https://blog.besharp.it/author/damiano-giorgi/)과 [서버리스 적용 조건 분석](https://www.andmore.dev/blog/)을 참고한다. 제품별 사실은 Azure 원문과 실제 공개 사용 보고로 확인한다.
