# Changelog

이 프로젝트의 주요 변경 사항을 기록한다.
형식은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/)를 따르고,
버전은 [Semantic Versioning](https://semver.org/lang/ko/)을 따른다.

## [2.1.0] - 2026-12-31

### Changed

- **전체 의존성 최신화** (기준 런타임 Node 26 — 화면은 v3 기준 1:1 유지).
  - SPA: Vite 7.3 → **8.4** (rolldown), Vuetify 3.12 → **4.4**, Pinia 3 → **4.1**
    (+ 피어 `@vue/devtools-api` 8), vue-router 4.6 → **5.7**, vue 3.5.48,
    vue-i18n 11.7, chart.js 4.6, vue-chartjs 5.3.7, dayjs 1.11.23,
    @vitejs/plugin-vue 6.1, vite-plugin-vuetify 2.1.3, eslint-plugin-vue 10.14,
    sass-embedded 1.109 (Vite 8 peer `^1.70` — 2.x 제외)
  - 서버/도구: Express 4 → **5.3**, ESLint 9 → **10**, @eslint/js 10,
    globals 17, cross-env 7 → 10, Prettier 2 → 3, nodemon 3.1.15
  - 전이 의존성 취약점 정리 (cross-spawn·semver — `npm audit` 0건)
- **Vite 8 대응**: `build.rollupOptions`·`manualChunks`(deprecated) →
  `build.rolldownOptions` + `codeSplitting.groups` (vendor-vue·vendor-chart·
  vendor). vue 코어를 최우선 그룹으로 분리해 vendor-chart가 의존성 재귀
  수집으로 vue를 끌어가지 않게 함.
- **Vuetify 4 외형 복원** (v3 빌드 대비 4페이지 × 4폭 computed style·박스 기계
  대조 — 텍스트·박스 차이 0):
  - 캐스케이드 레이어 순서를 `index.html` 인라인으로 선 선언 (번들 청크 순서로
    컴포넌트 레이어가 코어보다 먼저 등장해 순서가 뒤집히던 문제 방지)
  - `vuetify2-compat.css`를 레이어 구조로 재배치 + v3 리셋·MD2 타이포 클래스
    (`text-h5`·`text-subtitle-1`·`text-overline` — v4에 없음)·legacy 그리드
    (v-row 음수 마진/v-col 패딩)·v3 그림자·`fill-height` 중앙 정렬·버튼
    오버레이 모서리 복원
  - `styles/settings.scss`(vite-plugin-vuetify configFile): v3 브레이크포인트
    (md 960·lg 1280·xl 1920·xxl 2560, JS display.thresholds 동일)·버튼 대문자·
    카드/리스트/테이블 MD2 타이포
  - `v-rating`: v4가 `size`로 아이콘까지 축소 → `icon-size="21"`로 v3 크기 유지
- Prettier 3 포맷 반영 (MainParallax·NotFound — 동작 무변경).

## [2.0.2] - 2026-08-03

### Fixed

- **로케일 전환의 query/hash 유실·전환 불능** (Codex 교차 리뷰 R1 #4):
  `AppToolbar.switchLocalePath()`가 fullPath 문자열 치환이라 `/en?x=1`·`/en#foo`
  처럼 프리픽스 바로 뒤에 `?`·`#`이 오면 미치환되어 kr 전환이 되지 않던 문제 —
  `$route.path` 기반 치환 + `{ path, query, hash }` location 객체 반환으로 수정.
- **누락 정적 자산이 index.html 200으로 은폐** (R1 #6): SPA 폴백이 확장자 있는
  요청까지 index.html로 응답하던 것을 404로 수정 (구 Nuxt 서버 동작 보존,
  자산 누락이 모니터링에 드러나도록).
- **404 등 description 없는 라우트로 이동 시 이전 페이지 meta 잔존** (R1 #7):
  라우터 `afterEach`가 기본 description으로 복원하도록 수정.

## [2.0.1] - 2026-07-26

### Changed

- 배포 계정 변경: `jpark` → `debugrammer` (`ecosystem.config.js`의
  스크립트·로그·pid 경로 — 서버 Rocky 8 재설치에 맞춘 계정 정비).

## [2.0.0] - 2026-07-26

### Changed

- **Nuxt 2 SSR → Vue 3 + Vite SPA 전면 마이그레이션** (구조는 admin-web-interface
  마이그레이션과 동일: `spa/` + Express standalone 서버).
  - Vue 2.7(Nuxt 2.15) → Vue 3.5 + Vite 7.3
  - Vuetify 1.x 모듈(@nuxtjs/vuetify) → Vuetify 3 (다크 테마 색상 보존)
  - Vuex → Pinia 3 (스토어 5종, getter 이름 유지)
  - nuxt-i18n → vue-i18n 11 (URL 구조 보존: `/`·`/portfolio`·`/en`·`/en/portfolio`)
  - chart.js 2 + vue-chartjs 3 → chart.js 4 + vue-chartjs 5
  - @nuxtjs/moment → dayjs
  - @nuxtjs/google-analytics → GA4 gtag.js 직접 로드 (G- ID일 때만 주입)
- 서버 엔트리: Nuxt SSR(`server/index.js`) → SPA 정적 서빙(`server/standalone.js`)
  — history 폴백·`/status` 헬스체크·해시 자산 불변 캐시 헤더·디렉토리 리다이렉트
  비활성(`redirect: false` — dist 이미지 폴더와 `/portfolio` 라우트 충돌 방지).
- **Vuetify 2 외형 보존**: `spa/src/styles/vuetify2-compat.css` — vuetify@2.7.2
  vs v3 dist CSS 기계 대조 실측 기반으로 격차 복원 (카드 타이틀/텍스트·컨테이너·
  툴바 패딩, 다크 표면 색 #1E1E1E·푸터 #272727·구분선, outlined 카드 배경,
  타임라인 중앙선 50/50 기하, 테이블 행 높이 48px, p 마진). v-rating 기본색
  (채움 primary·빈별 accent)은 컴포넌트에 명시 복원.
- 배포: `npm run deploy` = npm install + SPA 프로덕션 빌드 + pm2 start
  (PM2 엔트리 `server/standalone.js`로 변경).

### Added

- `CLAUDE.md` — AI 작업 가이드 (아키텍처·패턴·마이그레이션 규칙).
- `docs/` — 작업 일지(WORKLOG.md)·체인지로그(CHANGELOG.md) 관리 시작.
- 404 페이지 라우트 (`NotFound.vue` — 구 error 레이아웃 등가).
- ESLint 9 flat config (루트 서버용·SPA용 분리).

### Removed

- Nuxt 2 코드 전체: `pages/`·`components/`·`layouts/`·`store/`·`locales/`·
  `static/`·`middleware/`·`plugins/`·`nuxt.config.js`·`server/index.js`·
  `.eslintrc.js` (복구: git history, 2.0.0 이전 커밋).

## [1.1.10 이하]

- Nuxt 2 기반 (git history 참조).
