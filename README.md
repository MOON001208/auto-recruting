# Job Scout Dashboard (채용공고 자동 스크래핑)

매일 자동으로 채용공고를 수집하고 AI 요약·전략을 정리하는 서버리스 자동화 대시보드입니다.

- **Live Dashboard:** https://moon001208.github.io/auto-recruting/
- **블로그 회고:** [채용공고 스크래핑 자동화 만들기 (with Vibe Coding)](https://m.blog.naver.com/xoosl0331/224193120072)

## 주요 구성

- `.github/workflows/` — GitHub Actions 자동 실행
- `src/scraper/` — 주요 채용 플랫폼 수집기
- `src/logic/` — Gemini 기반 요약·중복 제거·마감일 관리
- `docs/` — 정적 웹 대시보드 (`index.html`, `jobs.json`)
