# 작업 일지 (WORKLOG)

> AI 작업 세션 단위 기록. 최신 항목을 맨 위에 추가한다.
> 형식: 날짜 · 작업 내용 · 결정 사항(배경 포함) · 후속 작업(TODO).

---

## 2026-12-31 — 전체 의존성 최신화 (2.1.0)

### 작업 내용

- 소유자 요청: 전체 라이브러리를 현재 기준 최신으로 + 필요 시 마이그레이션.
  서버도 Node 26으로 올릴 예정이라 **Node 26 기준**으로 작업 (로컬 v26.13.1).
- nuxt-data-visualizer 세션과 병행 진행 — breaking change 조사 결과와 실측
  함정을 양방향 공유 (아래 결정 사항의 2건은 visualizer 측 실측에서 받음).
- 루트·spa 모든 의존성 latest (sass-embedded만 1.x 최신 — 아래). 메이저:
  Vite 8·Vuetify 4·Pinia 4·vue-router 5·Express 5·ESLint 10·Prettier 3·
  cross-env 10·globals 17. `npm audit fix`로 전이 취약점 0건.
- 검증: v3 빌드(업그레이드 전)를 보관해 기준선 서버로 띄우고, 같은 출처 iframe
  으로 4페이지(/·/portfolio·/en·/nope) × 4폭(1440·1100·800·400)의 전체 요소
  computed style·박스 좌표를 덤프 → 기계 비교를 반복하며 복원. 최종 텍스트·
  박스 차이 0 (잔여는 0px 그림자 표기·박스 동일한 grid→flex 등 비가시 항목과
  파랄랙스 애니메이션 시점뿐). 모바일 툴바 메뉴 팝업도 기준선과 동일 확인.
  런타임: 직접 진입·클라이언트 내비게이션(레이더 차트)·로케일 전환 콘솔 에러 0.
  Express 5 서버: /status·SPA 폴백·자산 404·`/foo.bar` 폴백 curl 실측 정상.

### 결정 사항 (배경)

- **sass-embedded는 1.x 유지**: Vite 8.4.6 peer가 `^1.70.0`이라 2.x는 범위 밖
  (visualizer 세션도 동일 판단).
- **Express 5는 코드 변경 없음**: 문자열 경로 문법만 바뀌었고(`/*`→`/*splat`)
  우리 폴백은 RegExp 객체 라우트라 영향 없음 — curl로 전 케이스 재확인.
- **Vite 8 청크 분할**: `manualChunks`(deprecated)를 `codeSplitting.groups`로
  이전. 그룹은 기본적으로 의존성을 재귀 수집해 vendor-chart가 vue까지
  끌어감(초기 로드에 끼어듦) → 처음엔 `includeDependenciesRecursively: false`로
  해결했으나, visualizer 세션에서 이 옵션이 **청크 실행 순서를 깨 런타임 백지**
  를 낸 실측이 있어 vue 코어(vue·@vue/*)를 최우선 그룹으로 분리하는 방식으로
  교체. (레이더 차트가 홈에 있어 vendor-chart preload는 기존과 동일 — 의도.)
- **Vuetify 4 레이어 순서 역전 결함**: Sass configFile을 쓰면 vuetify/styles는
  index.css, 컴포넌트 CSS는 vendor.css로 갈리는데 vendor.css가 먼저 로드돼
  `@layer vuetify-components`가 코어보다 먼저 등장 → 리셋이 컴포넌트를 이기는
  순서가 됨. 공식 권장대로 index.html 인라인(번들 밖)에서 순서 선 선언.
- **compat.css를 레이어 안으로**: v4는 유틸리티 !important를 레이어로 대체 →
  레이어 밖 compat 규칙이 pa-0 같은 유틸리티까지 이기게 됨. v3 우선순위
  (컴포넌트 < compat < 유틸리티)를 `vuetify-overrides`로 재현.
- **MD2 타이포 클래스는 CSS로**: 공식 typography-migration의 Sass `$utilities`
  방식은 클래스를 유틸리티 레이어에 생성 → v3에서 컴포넌트에 지던 행간까지
  이김(v-list-item-title.text-h5 36px→32px 실측). v3 dist 원문 값을
  `vuetify-core.base`에 두어 크기·자간(!important)만 이기게 함 (visualizer와 동일
  결론). 컴포넌트 타이포 Sass 변수(버튼·카드 등)는 공식 블록대로 settings.scss.
- **v3 브레이크포인트 복원**: v4 기본(md 840·lg 1145)이면 1100~1280px 구간에서
  홈 2단 레이아웃 등이 달라짐 → Sass `$grid-breakpoints` + JS thresholds 동일 값.
  컨테이너 max-width는 v4 공식(브레이크포인트 × 0.9375 내림)이 v3 값과 같아짐.
- **그림자는 사용 컴포넌트만 v3 원문으로**: v4는 2겹 MD3 그림자 + 컴포넌트 기본
  단계도 변경(버튼 2→1)이라 Sass 맵으로 재현 불가. 버튼(평상/hover/active)·
  app-bar·메뉴·`elevation-0/5`만 복원 (다른 단계 사용 시 공식 문서 값 추가).
- **Prettier 3 포맷**: 기존 2파일이 v3 규칙상 재포맷 대상(긴 속성 줄바꿈·
  다중 text-shadow) → 동작 무변경 포맷만 적용해 `prettier --check` 통과 유지.

### 릴리즈·배포 (v2.1.0)

- 커밋 `082ce9d` → master 푸시 → `v2.1.0` 태그 푸시.
- 서버 런타임을 Node 26으로 올린 뒤(절차·기록은 비공개 서버 문서) 태그 기준
  배포 — lockfile·node_modules를 지우고 새로 설치, npm audit 0. 서버 빌드
  산출물(청크 이름·크기)이 로컬 빌드와 동일.
- 운영 검증: `/status` ALIVE, 외부 접속 시 새 번들 서빙 확인, 홈 레이더 차트·
  별점 60개, `/en/portfolio`(lang en·이미지 7개 정상), 404 가운데 정렬,
  콘솔 에러 0.

### 후속 작업 (TODO)

- [x] 소유자 승인 후 커밋·푸시·`v2.1.0` 태그
- [x] 서버 Node 26 업그레이드 후 배포 (2026-12-31 완료)
- [x] 1100~1280px 폭 홈 단 구성 운영 화면 육안 확인 (소유자 확인 완료)
- [ ] (선택) `v-row` align/justify props → 클래스 이전 — v4.4에서도 props 동작
  확인돼 이번엔 유지 (6곳)

## 2026-08-03 — Codex 교차검증 Round 1 (마이그레이션 완성도)

### 작업 내용

- 사용자 지시로 Nuxt 2 → Vue 3 마이그레이션 완성도를 Codex CLI(0.146.0)
  적대적 교차 리뷰로 검증. 방식은 harness-framework-jspark03의
  `prompts/review.md`·`codex-review-runner.md` 패턴 + ai-trend-intelligence
  세션(2026-08-02)의 Windows 노하우(샌드박스 장애 우회 — 현재 코드와 0fa0d0f
  원본을 `===== FILE: =====` 번들로 stdin 첨부, 명령 실행 금지 지시) 재적용.
- **리뷰 문서는 저장소 밖 관리** (소유자 결정 — 공개 저장소에 리뷰 문서 미포함):
  `D:\workspace\docs\joonsang-web-interface\reviews\review-2026-08-03-codex-1.md`
  (Claude 교차 검증 부록 포함).

### 결과 (Codex 원판정 BLOCKING 6 / WARNING 2 → Claude 검증 후 조정)

- **오검 반박 3건**: RadarController 미등록(vue-chartjs 5가 자동 등록),
  Skills `xs="12"` 누락(Vuetify 2 VCol에 xs prop 자체가 없음 — 원본도 무동작),
  v-img `contain` 제거(Vuetify 3 기본값이 contain) — 전부 설치 패키지 소스 실측.
- **실질 BLOCKING 2건**: ① `/en?query`·`/en#hash`에서 switchLocalePath 미치환
  (AppToolbar.vue:116 정규식 lookahead가 `?`·`#` 미처리) ② 누락 정적 자산
  요청이 404 대신 index.html 200 (standalone.js catch-all).
- **WARNING**: 403/500 화면 부재(의도 문서화됨 — 심각도 조정), 404 이동 시
  이전 description 잔존, 1:1 검증 테스트 부재.
- 콘텐츠 1:1은 별도 실측 — 로케일 2종·스토어 5종 데이터 원본과 전량 동일.

### Round 1 수정 (2.0.2) → Round 2 재리뷰 → Round 3

- [x] switchLocalePath query/hash 처리 수정 — `$route.path` 기반 치환 +
  `{ path, query, hash }` location 객체 반환
- [x] 정적 자산 404 처리 후 SPA 폴백
- [x] afterEach 기본 description 복원
- [x] Codex Round 2 재리뷰 (`review-2026-08-03-codex-2.md`)

**Round 2 결과**: R1 #4·#7 해소 판정, #6 부분 해소 — 신규 BLOCKING 1건:
확장자 단독 판정이 `/foo.bar` 같은 dot 포함 내비게이션 URL까지 서버 평문
404로 처리해 브랜드 404(NotFound 라우트) 화면을 잃음.

**Round 2 수정**: 404 조건을 (a) 자산 네임스페이스(dist 최상위 디렉토리를
부팅 시 실측) 안의 확장자 있는 경로 (b) HTML 미수용 서브리소스 요청으로
한정 — 그 외 내비게이션은 dot 여부와 무관하게 SPA 폴백. 스모크 실측:
SPA 라우트(trailing slash 포함)·실존 자산 200, 네임스페이스 누락 자산 4종
404, `/foo.bar`(Accept: html)는 index.html 200 → NotFound 렌더.

- [x] Codex Round 3 재리뷰 (`review-2026-08-03-codex-3.md`) —
  **BLOCKING 0 / WARNING 2 — PASS.** 라운드 경과: R1 B6(3건 오검 반박) →
  R2 B1 → R3 PASS. 상세는 CHANGELOG 2.0.2 항목.

### 잔존 WARNING (후속 후보, 대응 불요 합의)

- 403/500 브랜드 오류 화면 부재 — SPA 전환에 따른 의도된 차이로 문서화됨
  (NotFound.vue 주석). 필요해지면 Express 오류 미들웨어로 구현.
- URL·자산 응답·로케일 전환 자동 회귀 테스트 부재 — 테스트 도입 시
  `/portfolio` 디렉토리 충돌·dot 내비게이션·누락 자산 케이스부터 고정.

### 릴리즈·배포 (v2.0.2)

- 커밋 `66cac4c` → master 푸시 → `v2.0.2` 태그 푸시. v2.0.1 태그는 누락되어
  있었는데 소유자가 소급 생성 (d8f13ad — 태그 이력 v2.0.0~v2.0.2 정렬 확인).
- 소유자가 서버 배포 후 운영 검증(HTTP — HTTPS는 의도적 미구성): `/status`
  ALIVE, SPA 라우트 5종 200, 실존 자산 200, **누락 자산 404**(이번 릴리즈
  신규 서버 동작 = 배포 반영의 결정적 증거), `/foo.bar` SPA 폴백 200,
  index.html `no-cache` 헤더 정상.
- 관찰: `BUILD_VERSION`은 주입되지만 소비 코드가 없어 번들에서 트리셰이킹됨 —
  원격 배포 버전 확인 용도가 필요해지면 소비처(예: /status 응답) 추가 검토.

## 2026-07-26 (3차) — 배포 계정 변경 (2.0.1)

- 서버 Rocky 8 재설치를 계기로 배포 계정을 `jpark` → `debugrammer`로 정비
  (소유자 결정). `ecosystem.config.js`의 `/home/jpark/*` 경로 전부 교체.
- v2.0.0은 이미 릴리즈(태그)됐으므로 규칙대로 패치 버전 2.0.1.
- 서버 쪽 절차(계정 생성·재설치 지침)는 비공개 문서에서 관리 — 공개 저장소에는
  서버 구성 정보를 두지 않는다.

## 2026-07-26 (2차) — Vuetify 2 외형 호환 복원 (2.0.0에 포함, 버전 미변경)

### 작업 내용

- 소유자 피드백: "거의 흡사한데 패딩 등 세세한 부분이 다르다" →
  레퍼런스(admin-web-interface)의 `vuetify2-compat.css` 접근을 그대로 적용.
- **실측 대조**: vuetify@2.7.2 dist CSS를 받아 설치된 v3 dist CSS와 기계 대조,
  이 프로젝트가 쓰는 컴포넌트의 격차만 발췌해 `spa/src/styles/vuetify2-compat.css`
  작성 (카드 타이틀/텍스트·컨테이너·툴바 패딩, 다크 표면 색, 타임라인 기하,
  테이블 행 높이 — 상세는 CHANGELOG 2.0.0의 "Vuetify 2 외형 보존" 항목).
- 테마 surface를 v2 값(#1E1E1E)으로 고정, v-rating 기본색(채움 primary·빈별
  accent) 명시 복원, 툴바 로고의 임시 ml-2 보정 제거(툴바 패딩 복원으로 불필요).
- **이식 오류 수정 (소유자 지적 2건)**: MainParallax 루트를 `v-row no-gutters`로
  잘못 이식해 인용구 영역의 컬럼 패딩 12px이 사라지고 위아래가 붙었던 문제 —
  원본(v-layout row wrap = 거터 있음)대로 `v-row`로 정정, `mx-3`도 원복
  (px-3으로 바꿨던 것 되돌림). 추가로 아래쪽 간격만 안 살아나는 문제는
  v2 `.layout`에 세로 음수 마진이 없던 것(grid-list-xl은 가로 -12px만) 대비
  v3 `v-row`는 -12px 전방향이라 발생 — `mb-0`으로 v2 마진 기하(top -12·bottom 0)
  를 정확히 복원. **v-layout → v-row 이식 시 세로 음수 마진 차이 주의.**
- **버그 수정**: `/portfolio` → `/portfolio/` 301 리다이렉트 (dist 이미지 폴더와
  라우트 경로 충돌) — `express.static`에 `redirect: false`.
- **브라우저 실기동 검증** (Claude in Chrome): 홈(로고·스킬 카드·레이팅·차트·
  About/SkillSet·타임라인)·포트폴리오(커버 이미지·칩)·404 페이지·로케일 전환
  (`/portfolio` ↔ `/en/portfolio`, lang 속성 동기화) 확인.

### 결정 사항

- **버전은 2.0.0 유지** — 아직 릴리즈(푸시 배포) 전이므로 후속 수정도 2.0.0에
  포함한다 (소유자 결정). 릴리즈 후 수정부터 패치 버전을 올린다.
- **격차는 전역 CSS 1곳에서 복원** (페이지 개별 수정 금지) — 레퍼런스와 동일한
  원칙. 근거 없는 추정값 대신 v2 dist CSS 실측값만 사용한다.
- 타임라인은 v2 기하(중앙선 50/50, 구분자 96px)를 grid-template-columns로 재현 —
  v3 justify-auto의 콘텐츠 기반 컬럼 계산은 선 위치가 불안정.

### 후속 작업 (TODO)

- [ ] 배포 후 소유자 육안 확인 (특히 모바일 폭 — xs 뷰는 실기동 미검증).
- (이전 세션 TODO 유지: GA4 ID 교체 등 — 아래 참조)

## 2026-07-26 — Nuxt 2 → Vue 3 + Vite SPA 마이그레이션 (2.0.0)

### 작업 내용

- **레퍼런스 분석**: admin-web-interface(AUTH-4906 마이그레이션 완료본)의 구조를
  분석해 동일한 형태(`spa/` SPA + `server/standalone.js` Express)로 재작성.
- **SPA 스캐폴딩**: Vue 3.5 + Vite 7.3 + Vuetify 3 + Pinia 3 + vue-router 4 +
  vue-i18n 11. `spa/` 독립 package.json (ESM).
- **1:1 이식**:
  - 페이지 2종: `pages/index.vue` → `Home.vue`, `pages/portfolio.vue` → `Portfolio.vue`
  - 레이아웃: `layouts/default.vue` → `DefaultLayout.vue` (중첩 라우트 부모),
    `layouts/error.vue` → `NotFound.vue` (catch-all, 404 전용)
  - 컴포넌트 8종: AppToolbar · AppFab · PageHeader · MainParallax · Skills ·
    About · SkillSet · WorkExperience (Vuetify 2 → 3 문법 변환)
  - Vuex 스토어 5종 → Pinia (동일 getter 이름 유지)
  - 레이더 차트: chart.js 2 mixins → chart.js 4 + vue-chartjs 5 `<Radar>` 컴포넌트
    (옵션 키 변환: `scale`→`scales.r`, `fontColor`→`color`, `legend`→`plugins.legend`)
  - i18n: nuxt-i18n → vue-i18n + `/:locale(en)?` 라우트 (URL 구조 보존:
    `/`·`/portfolio`·`/en`·`/en/portfolio`)
  - 정적 자산: `static/` → `spa/public/`, 로케일: `locales/` → `spa/src/locales/`
- **서버 교체**: Nuxt SSR 엔트리(`server/index.js`) → `server/standalone.js`
  (spa/dist 정적 서빙 + history 폴백 + `/status` 헬스체크 + 캐시 헤더 규칙).
- **Nuxt 2 제거**: pages/ · components/ · layouts/ · store/ · locales/ · static/ ·
  middleware/ · plugins/ · nuxt.config.js · server/index.js · .eslintrc.js.
  복구는 git history (2.0.0 이전).
- **문서**: CLAUDE.md(AI 작업 가이드) 신규 작성, docs/(WORKLOG·CHANGELOG) 신설,
  README.md 갱신.
- **검증**: 루트·SPA ESLint 통과, vite 빌드 성공, standalone 서버 스모크 테스트
  통과 (`/status` ALIVE, `/`·`/portfolio`·`/en/portfolio` 200, 정적 자산 서빙).

### 결정 사항

- **SSR 포기, SPA 채택**: 레퍼런스(admin-web-interface)와 동일한 구조 통일이
  우선 — 개인 포트폴리오라 SSR SEO 이점보다 유지보수 단순함을 택했다.
  meta description·타이틀은 라우터 afterEach로 관리.
- **dayjs 채택** (구 @nuxtjs/moment 대체): 이 프로젝트의 날짜 사용처는
  WorkExperience의 포맷·월 차이 계산뿐이라 moment 대신 경량 dayjs로 충분.
  푸터 연도는 `new Date().getFullYear()`.
- **GA4 gtag 직접 로드**: @nuxtjs/google-analytics(Universal Analytics 기반)는
  UA 종료(2023-07)로 대체 불가. `plugins/gtag.js`가 G- ID일 때만 주입하도록 구현.
- **로케일 코드 'kr' 유지**: BCP 47 표준은 'ko'지만 URL(`/en`)·로케일 파일 키가
  'kr' 기준이라 원본 보존 (변경 시 URL 하위 호환 깨짐).
- **Options API 유지**: 원본 코드와 1:1 대응해 diff 추적이 쉽도록 — 레퍼런스
  프로젝트와 동일한 결정.
- **spa/dist 미커밋**: 레퍼런스는 배포 서버 Node 16 제약으로 dist를 커밋했지만,
  이 프로젝트는 배포 서버에서 직접 빌드(`npm run deploy`)하므로 gitignore 유지.
- **v-text → 보간 전환**: eslint-plugin-vue 10의
  `vue/no-v-text-v-html-on-component` 위반 — 레퍼런스와 동일하게 컴포넌트의
  v-text를 모두 `{{ }}`로 전환.

### 후속 작업 (TODO)

- [x] **GA4 속성 생성 후 app.env의 `googleAnalytics.id`를 `G-...`로 교체** —
  완료 (2026-07-26, production만 교체·development는 UA 유지로 로컬 트래픽 제외).
  배포 후 GA4 실시간 보고서 수집 확인 필요.
- [x] 배포 서버 Node 버전 확인 — dev 배포 성공으로 확인 완료 (2026-07-26).
- [ ] 포트폴리오 데이터에 이 프로젝트 항목 갱신 검토 (현재 'Nuxt.js, Vuetify.js'
  표기 — 콘텐츠는 소유자 결정 사항이라 보존해 둠).
- [ ] 스킬 데이터 현행화 검토 (Nuxt.js 스킬 항목 등 — 소유자 결정 사항).
- [ ] 다음 프로젝트: **nuxt-data-visualizer** 동일 형태 마이그레이션 예정.
