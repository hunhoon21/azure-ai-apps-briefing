# Azure AI Apps 브리핑

일간에는 Azure·AI 앱·개발 도구 소식과 공개 반응을, 주간에는 Azure AI 앱 운영에 영향을 주는 변경과 대응 기한을 정리한다.

## 일간 발행

1. 한국 표준시 전날 09:00부터 당일 09:00 직전까지의 Azure·AI 앱·개발 도구 소식을 확인한다. 아침 실행이 늦어져도 집계 구간은 그대로 유지한다.
2. 사실은 공식 발표·릴리스에서, 의견은 X(트위터)·Reddit의 공개 원글이나 댓글에서 확인한다. 항목에 원문과 한국 표준시를 적고, 사용 경험과 의견·제안을 분리한다. 한 플랫폼의 반응을 싣지 못하면 그 이유를 한 줄로 남긴다. 공개 원문에서 관련 의견을 하나도 확인하지 못하면 초안만 보관한다.
3. [`templates/daily.md`](templates/daily.md)로 `_drafts/`에 작성하고, 발행할 때 `_posts/YYYY-MM-DD-daily-tech-brief.md`에 둔다. `series: daily`를 유지한다. `main`에 같은 날짜의 글이 있으면 덮어쓰지 않는다.

## 주간 발행

1. [`templates/weekly.md`](templates/weekly.md)를 복사해 `_drafts/`에서 초안을 작성한다. 발행할 글은 `_posts/YYYY-MM-DD-azure-ai-apps-weekly.md`에 둔다. 파일명과 `date`는 발행일, `period`는 한국 표준시 기준 직전 7일, `description`은 홈 요약이다.
2. 한 주 새 변경과 이전 공지의 후속 기한을 나눈다. 배포·리전·버전·지원 단계와 운영에서 확인할 조건을 적고 아래 출처 기준으로 검토한다. `series`를 생략하면 주간으로 표시된다.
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
