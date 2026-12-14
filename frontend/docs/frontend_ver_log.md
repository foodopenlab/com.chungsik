## [v0.8.2] - 2026-12-14

### Changed
- 07 연락처 운영 채널: YouTube @TodayKoreaFood 대상 표기 "미국 대상" → "라틴아메리카 대상, 멕시코 중심" — 채널이 2026-11-07부터 대상을 바꿈

### Fixed
- 본문 서브셋 폰트(Scan Sans)에 v0.8.0부터 빠져 있던 '널·톱·링'(운영 채널 등)과 새 글자 '틴·멕'을 넣어 다시 만듦 — 빠진 글자는 다른 글꼴로 대신 그려지고 있었음

## [v0.8.1] - 2026-11-04

### Changed
- 07 연락처: "운영 채널" 아래 "운영 서비스" 줄 — FoodRM(식품 실무자 도구, foodrm.co.kr). 두 줄의 라벨 칸 너비를 맞춰 데스크톱에서 링크 시작점이 같게. 04 BUILT 카드는 나중에

## [v0.8.0] - 2026-11-03

### Added
- 07 연락처: 이메일 아래 "운영 채널" 링크 — YouTube @foodopenlab, YouTube @TodayKoreaFood(미국 대상), Instagram @foodopenlab. 새 탭 열기, DOCS 링크와 같은 스타일. 위 "대본 검수 9편"(한국식품정보원)과 헷갈리지 않게 이름을 "운영 채널"로

## [v0.7.2] - 2026-10-29

### Changed
- 07 강의 mock 픽스처를 백엔드 0012와 같게: 만족도 4.3–5.0(한국임업진흥원 AI 강의 2과목 5.0), 유튜브 대본 검수 9편(EP23~EP50)

## [v0.7.1] - 2026-10-29

### Changed
- 02 TRANSLATE 04번 말풍선이 비어 있고 커서 어두운 배경에서 혼자 튀던 것
  - 앞면에 손글씨 대사 "AI가 다 / 해줬으면"(Gaegu — 01 GAP 현장 말투와 같은 글꼴). 텍스처 `blender/textures/bubble.png`(`blender/scripts/bubble_texture.py`), 말풍선 모델에 앞면 평면 UV → `obj-bubble.glb` 291KB → 349KB. 점구름 파일은 그대로
  - 말풍선만 화면 크기 1.25 → 0.95(`TranslateCase.fit`, 없으면 기본값)

## [v0.7.0] - 2026-10-27

### Added
- 금색 토큰 `--award`(#d9b45a) — 수상만 쓰는 색. 스캔 주황·데이터 하늘색과 섞이지 않게 노란 쪽
- 수상 태그 `AwardTag`(금색 테두리): 교육 카드 "우수훈련생", Metabole "최우수상 · 과정 최종 프로젝트 1위", Life Tutorial "해커톤 우수상" — 회색 상태 태그 옆에 따로
- Life Tutorial "해커톤 우수상" 지표 값(고용노동부장관상)을 금색으로(지표 `side: "award"`)

### Changed
- 타입: `Project.award`·`Education.award`(string | null), `Metric.side`에 `"award"` — mock 픽스처도 같은 내용(백엔드 0011)

## [v0.6.3] - 2026-10-27

### Fixed
- HERO를 세로(모바일 크기)로 연 뒤 가로(데스크톱)로 넓히면 세로 영상이 그대로 남아 크게 확대·흐릿하게 보이던 것: `<source media>`는 처음 불러올 때만 고르므로, 화면 방향이 바뀌면 영상을 다시 불러와 맞는 파일(가로 `hero` / 세로 `hero-portrait`)로 바꿈. v0.6.2 이전부터 있던 문제

## [v0.6.2] - 2026-10-27

### Fixed
- 모바일(390px) HERO 첫 화면에서 제목·버튼이 화면 아래에 붙어 브라우저 바 높이에 따라 버튼이 잘리던 것: 모바일은 글 묶음을 세로 가운데로(데스크톱은 그대로 아래 정렬)

## [v0.6.1] - 2026-10-27

### Fixed
- 07 클로징이 "그냥 멈춘 화면"으로 보이던 것: 영상 첫 장면이 포스터와 같아 스캔 라인이 지나가도 바뀌는 게 안 보였고, 판 윗변이 화면 85%에 닿자마자 시작해 내려왔을 땐 이미 끝나 있었으며, 영상(8초)이 한 번 재생 후 마지막 장면에 멈춤
  - 스캔 전 상태를 "스캔된 데이터"(포스터 흑백·어둡게 + 점 격자)로 — 라인이 지나간 곳만 컬러 실사로 돌아옴
  - 판 전체가 화면에 들어왔을 때 시작(아랫변 1px 감지). 07이 페이지 끝이라 윗변 기준은 모바일에서 끝까지 내려도 닿지 않음
  - 스캔 1.8초 → 2.4초, 영상 반복 재생

## [v0.6.0] - 2026-10-27

### Added
- 상단 내비게이션(`features/nav/SiteNav`): HERO에서는 숨고 01부터 나타나 현재 섹션을 주황으로 강조(화면 45% 선 기준, `activeSection` + 테스트). 모바일은 가로로 밀리고 현재 항목이 바 안에 보이게 목록만 이동. 섹션 링크 이동 시 바에 가리지 않게 `section[id]` scroll-margin 3rem
- 07 클로징 연출(`ClosingPlate`): 화면에 들어오면 스캔 라인이 1.8초 동안 내려가며 정지 화면이 CLOSING 실사 영상(카메라가 뒤로 빠짐)으로 바뀌고, 끝나면 캡션 "영상은 연출, 숫자는 실측."이 나타남. reduced-motion은 포스터 정지

### Changed
- 섹션 id 추가: `translate`·`built`·`dict`·`deploy`(내비게이션 링크용)
- 클로징 포스터·영상은 화면 한 장 거리 안에 들어올 때만 받음(첫 화면 용량에서 제외)
- `useInViewOnce`에 감지 범위(rootMargin) 옵션 — 기본값은 그대로

## [v0.5.9] - 2026-10-27

### Changed
- Scan Sans 미리 받기(preload) 끔: 운영 10회 측정에서 미리 받은 글꼴이 첫 페인트 전에 항상 끝나 Lighthouse가 매번 LCP 의존으로 계산 → 중앙값 98 → 94.5. 끄면 CSS 다음에 받아 보통은 첫 페인트 뒤에 끝나고, 계산에 들어가도 110KB(전에는 분할 파일 약 400KB). 제목은 swap으로 먼저 그려짐

## [v0.5.8] - 2026-10-27

### Fixed
- 모바일 Lighthouse 점수가 75~99로 오르내리던 것: 첫 화면에서 Pretendard 분할 폰트 26개(574KB)를 받다가, 그 파일들이 첫 페인트 전에 끝난 회차마다 Lighthouse가 LCP 의존으로 계산해 점수가 떨어짐(실제 브라우저 LCP는 느린 휴대폰 조건에서도 1.4초로 일정). 사이트에 쓰인 글자만 담은 서브셋 1개(110KB)로 바꿈 — 같은 조건 로컬 측정 70 → 87

### Added
- 본문 글꼴 `Scan Sans`(`src/styles/fonts/ScanSans.woff2`, `next/font/local`): Pretendard 가변 폰트 서브셋. Pretendard는 OFL 1.1 + 예약 글꼴 이름이라 수정본은 다른 이름, 저작권 표기·라이선스는 `OFL.txt`로 함께 둠
- `scripts/subset-font.sh`: src의 .ts/.tsx(픽스처 = 실 DB 데이터 포함)에서 글자를 모아 서브셋 생성(fonttools)
- `scanSans.test.ts`: 사이트에 쓰인 글자가 서브셋에 모두 있는지 고정 — 새 글자가 생기면 실패하므로 스크립트를 다시 실행

### Removed
- `pretendard` 분할 CSS import(패키지는 서브셋 원본으로 유지)

## [v0.5.7] - 2026-10-26

### Fixed
- Vercel 중계가 쿼리 붙은 요청(`?아무거나`)마다 CDN 캐시를 우회해 집 서버까지 가던 것: 쿼리가 있으면 404 `RESOURCE_NOT_FOUND`로 막음 + 테스트(사이트는 쿼리를 쓰지 않음)

### Changed
- 운영 전환 완료: Vercel env `NEXT_PUBLIC_API_BASE=/api/v1` + `API_ORIGIN`·`CF_ACCESS_*`, api.chungsik.com은 Cloudflare Access(서비스 토큰)로 잠금 — 직접 호출 403, 사이트 중계 200 확인

## [v0.5.6] - 2026-10-26

### Added
- Vercel 중계 `/api/v1/[resource]`: 공개 데이터 8종의 GET만 집 서버로 넘김(그 외 404 `RESOURCE_NOT_FOUND`, 집 서버 장애 502 `UPSTREAM_UNAVAILABLE`), Vercel CDN 캐시 `s-maxage=60` + 테스트. api.chungsik.com을 Cloudflare Access로 잠그기 위한 준비
- `shared/api/upstream.ts`: 서버 전용 집 서버 호출 — env `API_ORIGIN` + Cloudflare Access 서비스 토큰 헤더(`CF_ACCESS_CLIENT_ID/SECRET`, 브라우저 번들에 안 들어감)

### Changed
- HERO 서버 미리 불러오기는 중계를 거치지 않고 `upstreamFetch`로 집 서버를 직접 부름(LCP 유지). `API_ORIGIN`이 없으면(로컬 mock) 이전처럼 브라우저에서 불러옴
- 운영 전환은 Vercel env로만: `NEXT_PUBLIC_API_BASE=/api/v1` + `API_ORIGIN`·`CF_ACCESS_*` (코드 기본값 `/api/mock`은 그대로)

## [v0.5.5] - 2026-10-26

### Added
- 04 BUILT 제목 아래 교육 블록(`EducationBlock`): 기간·과정명·기관·설명 + "아래 프로젝트 N개는 모두 이 과정에서 팀으로 만들었습니다"(N은 프로젝트 수). `/educations` API·`useEducations` 훅
- mock `/api/mock/educations` + 계약 테스트, `Education` 타입·픽스처

### Changed
- HERO 부제를 두 줄로 표시(`whitespace-pre-line`) — 1줄 식품 경력, 2줄 개발 이력. mock 픽스처도 백엔드 `0010`과 같게
- OG·메타 설명을 같은 내용으로("식품 현장 10년 5개월", "개발: IBM × RedHat AX 아카데미 7기")

## [v0.5.4] - 2026-10-26

### Fixed
- 모바일 HERO 첫 화면에서 오른쪽 게이지가 잘리던 것: 세로 영상(9:16)을 가운데 대신 오른쪽 80% 기준으로 자름(`portrait:object-[80%_50%]`, 게이지 묶음이 1080px 중 340~1020). 점구름이 실사와 어긋나지 않게 3D 카메라도 같은 px만큼 옮김(`setViewOffset`)

## [v0.5.3] - 2026-10-26

### Fixed
- HERO 막대 차트 밀도: glb의 막대 배정이 원래 점구름 x 분포를 따라 가운데에 몰려 있던 것(양 끝 338개 vs 가운데 11,654개)을 `evenBarTargets`로 막대 면적 비례 재배정. 모바일이 그리는 앞쪽 1/3도 따로 고르게 나눔 + 테스트
- 모바일 HERO 차트가 카운터를 덮고 막대 간격이 들쭉날쭉하던 것: 차트를 3D 공간 대신 화면 좌표의 틀(카운터 목록 바로 아래 ~ 화면 92%, 카운터 글자 폭)에 모으도록 셰이더 변경. 틀은 HeroSection이 카운터 목록을 재서 넘김
- 모바일 HERO 라벨이 화면 밖으로 넘쳐 두 줄로 접히던 것: 한 줄 고정 + 모바일만 지정 위치 가운데 정렬
- 모바일 카운터 간격 약간 줄임(top 4%, 항목 아래 여백 24px) — 차트 높이 확보

### Changed
- 시드 고정 난수 `rng`를 `shared/random/rng.ts`로 승격(HERO·TRANSLATE 공용)

## [v0.5.2] - 2026-10-26

### Changed
- 07 제목 "가르치고, 연락받습니다" → "가르친 5년, 그리고 연락처"(다른 섹션처럼 명사로 끝나게). 연수는 `teach-ncs-years` metric 값을 그대로 씀

## [v0.5.1] - 2026-10-26

### Changed
- mock 픽스처 `life-tutorial-award`를 백엔드 `0009`와 같게: 라벨 `해커톤 우수상`, 값 `고용노동부장관상`, 조건에 대회명·날짜

## [v0.5.0] - 2026-10-26

### Added
- `HeroPrefetch`(서버 컴포넌트): HERO profile을 서버에서 미리 받아 첫 HTML에 제목·부제를 넣음(`"use cache"` + `cacheLife("minutes")`, 1분 안팎으로 DB 변경 반영). 백엔드가 꺼져 있거나 apiBase가 상대 주소면 기존처럼 브라우저에서 불러옴
  - 근거: 운영 모바일 Lighthouse 성능 72, LCP 8.1s — LCP 요소가 h1인데 클라이언트 fetch 뒤에야 채워짐(서버 HTML의 h1이 비어 있음), CLS 0.084도 같은 원인

### Changed
- `HeroSection`이 `serverProfile` prop을 받음. 있으면 `useProfile`을 끔(`useProfile(enabled)`)
- React Query 캐시(HydrationBoundary)로 넘기지 않음 — 데이터가 있으면 useQuery가 프리렌더 중 현재 시각을 읽어 Suspense 섹션 전체가 빈자리가 되는 것을 실측으로 확인

## [v0.4.3] - 2026-10-26

### Added
- 공유 미리보기(OG·트위터 카드): `app/opengraph-image.jpg`(1200×630, HERO 첫 화면 캡처) + alt 텍스트, `metadataBase` https://www.chungsik.com, `og:title/description/url/site_name/locale`, `twitter:card=summary_large_image`

## [v0.4.2] - 2026-10-26

### Changed
- 탭 제목·메타데이터 title을 HERO 제목에 맞춤: "김충식 — 현장의 말을 개발의 말로"
- 운영 배포: Vercel(Root Directory `frontend`) + 도메인 www.chungsik.com(가비아 DNS, chungsik.com → www 308, Let's Encrypt)

## [v0.4.1] - 2026-10-26

### Added
- 04 BUILT TownPulse 동작 녹화(공개 데모 townpulse.site, 로그인 없는 메인·대시보드·마을 TVI 목록, 19s, WebM 1.9MB) — 다섯 프로젝트 모두 영상

### Changed
- 02 TRANSLATE ④ 계산/해석: 같은 사각형 두 개 → 계산(코드)은 칸이 맞는 격자, 해석(AI)은 길이가 제각각인 글 줄 + 가운데 경계선 + "계산 · 코드"/"해석 · AI" 라벨(`chartLabels`·`divider`)
- 점↔차트 짝짓기를 x 순서로(`pairByX`) — 말풍선이 좌우로 갈라지고, 다른 차트도 점이 덜 엉키며 모임. 테스트 2개 추가

## [v0.4.0] - 2026-10-26

### Added
- 02 TRANSLATE 3D 스크럽(지시서 §2 "사이트의 심장"): 번역 1건 = 200svh 고정, 진행률에 따라 실물 오브젝트(Blender glb) → 스캔 라인(아래는 메쉬 클리핑, 위는 점구름) → 라벨 → 점구름이 차트로 모임 → 숫자·결론
  - 차트 4종 `chartTargets`: ① 파레토 ② 일정표 4트랙 ③ 차수별 막대 10개 ④ 계산/해석 두 색 분리 — 시드 고정, 면적 비례 배치 + 테스트 4개
  - `translateFrame` 진행률 매핑 + 테스트 2개, 캔버스는 화면 근처에서만 생성(동시 1~2개), 세로 화면은 카메라를 물려 차트 전체 표시
  - reduced-motion·WebGL 미지원은 기존 정지 카드(`CaseText` 공용)

### Changed
- `useScanEnabled`·`useSectionProgress`를 `shared/motion`으로 승격(HERO·TRANSLATE 공용)

## [v0.3.7] - 2026-10-26

### Changed
- HERO "스캔 시작": 차트 고정 지점(82%)까지 4.2초 동안 천천히 자동 스크롤(스캔→점구름→라벨→차트가 차례로 보임). 휠·터치·키 입력 시 즉시 중단, 애니메이션 동안만 scroll-snap 해제

## [v0.3.6] - 2026-10-26

### Added
- 04 BUILT 동작 녹화 4종 `public/video/projects/` — Metabole 20s · Life Tutorial 21s · localhost:daegu 28s · REMAKE DAY 28s(1280×720, WebM·MP4 각 1~2MB, 포스터 WebP). TownPulse는 녹화 없음 표시

### Changed
- 05 DICT 사전 20쌍(mock 픽스처를 0008과 같게), 자동 재생 버튼 3개 교체(현장→개발 2, 개발→현장 1)

### Fixed
- 05 DICT: 개발 용어로 검색하면 현장/개발 색이 뒤집히던 문제 — `translate`가 입력 쪽(`fromField`)을 돌려주고, 현장 `--scan`·개발 `--data`로 고정

## [v0.3.5] - 2026-10-26

### Changed
- HERO 차트 고정 구간: 막대 정렬 60→72%, 완성된 차트·카운터 4개를 72~92%(스크롤 구간의 20%) 동안 유지 — `CHART_HOLD` + 테스트 1개
- 차트 고정 구간 자석 정지: `html { scroll-snap-type: y proximity }` + HERO 내부 snap 지점(82%). 근처에서 멈출 때만 붙고 계속 스크롤하면 지나감
- 04 BUILT 프로젝트 블록마다 snap 지점(`snap-start`) — 블록 시작에 붙어 우측 그리드가 그 프로젝트 스택으로 바뀜, 블록 안은 자유 스크롤
- HERO 카운터 4개: subgrid로 라벨·숫자·조건 줄을 좌우 칸에서 맞춤, 위아래 간격 확대, 조건 문장 단어 단위 줄바꿈
- 04 BUILT 숫자 3칸: 같은 subgrid 정렬(라벨 줄 하단 정렬·숫자 줄·조건 줄), 배지를 라벨 뒤에 인라인, 숫자 24px로 한 줄 유지, 간격 통일
- 04 BUILT 동작 녹화 플레이어(`ProjectDemo`) — 뷰포트 진입 시만 재생, reduced-motion은 포스터. Metabole·localhost:daegu 영상(1280×720)

### Removed
- 07 Docs 인덱스에서 The Horn 링크

## [v0.3.4] - 2026-10-26

### Changed
- HERO 제목 변경, 프로젝트 설명 6문장 다듬기 — mock 픽스처를 0006·0007과 같게 갱신
- 02 TRANSLATE 결론 2건: "접수에서 멈추지 않고 분류 체계를 만들었다", "“누가 맞나”를 “어떤 조건이 필요한가”로 바꿨다"

## [v0.3.3] - 2026-10-26

### Removed
- 07 CONTACT 이력서 다운로드 버튼 2개, HERO의 "이력서 2종" CTA

## [v0.3.2] - 2026-10-26

### Added
- 01 GAP 마무리 문장 "현장 10년 5개월. 개발 과정에서 서비스 5종 배포. 양쪽에 다 있었습니다." — 숫자는 metric에서만, 현장 `--scan`·개발 `--data`

### Changed
- mock 픽스처를 0005와 같게 갱신(회사 표기·강의 기간)

## [v0.3.1] - 2026-10-26

### Changed
- HERO 카운터 4개(클레임·투입 인원·일 생산능력·RPS), 지시서 §2 HERO 65% 구성대로. mock 픽스처를 0004와 같게 갱신
- `.gitignore`에 `docs/private/`(이력서 원본) 추가

## [v0.3.0] - 2026-10-26

### Added
- HERO 3D 스캔(지시서 §3-3): 300svh sticky, 진행률 → 실사 루프 → 정지·스캔 라인(위쪽만 점구름) → 데이터 라벨 → 막대 차트 정렬·카운터 → 흩어짐·제목. R3F + 커스텀 셰이더(`features/hero/lib/shaders.ts`), 카메라는 `public/models/hero-cameras.json`(가로·세로)
- `heroFrame` 진행률 매핑 + 테스트 3개, 모바일 점 1/3·DPR 1.5 제한, reduced-motion·WebGL 미지원 시 정지 HERO
- three, @react-three/fiber 의존성(3D 코드는 동적 import로 분리)

### Fixed
- 프로덕션 하이드레이션 불일치(React #418) — Suspense 경계가 순서대로 하이드레이션되는 사이 공용 쿼리 캐시를 읽어 생기던 문제. `shared/api/useApiQuery`로 하이드레이션 전에는 데이터를 감춤
- 섹션 스캔 라인이 긴 섹션(04 BUILT)에서 시작되지 않던 문제 — 진입 판정을 화면 아래 15% 선 기준으로 변경

## [v0.2.0] - 2026-10-26

### Added
- 섹션 정적 버전 전부: HERO(루프 영상·세로 영상·CTA), 01 GAP(손글씨 Gaegu), 02 TRANSLATE(번역 4건), 04 BUILT(프로젝트 5 + 우측 고정 스택 그리드 필터·모바일 칩), 05 DICT(양방향 사전 터미널·자동 재생 3), 06 DEPLOY, 07 TEACH+CONTACT(이메일·이력서·Docs 인덱스·클로징)
- mock API `/profiles`, `/projects`, `/project-stacks`, `/metrics`, `/terms` — 실 API와 7개 경로 응답 동일 확인
- 숫자 팀/개인 배지(`AttributionBadge`), 숫자 카운터(`CountUpText`, 1.2s 1회), 상단 스캔 진행 바, 섹션 스캔 라인(`ScanReveal`, 0.9s 1회) — reduced-motion 시 최종 상태
- 포스터 WebP 7종(PNG 대비 약 1/10)

### Changed
- 스택 그리드·데이터 훅을 `shared/`로 승격(`StackGrid` full/compact, 타일 idle/active/dim), `fetchTerms`·`fetchMetrics`·`useMetricsById` 공용화
- 테스트 15개(로직 4, mock 계약 8, 설정 1, 카운터 2)

## [v0.1.0] - 2026-10-26

### Added
- Next.js 16.4.3 + Tailwind v4 + TanStack Query + Vitest 셋업, dev/start 포트 3700
- `styles/tokens.css` — 지시서 §1-1 색 토큰(다크 전용), Pretendard·JetBrains Mono 폰트
- `shared/` — `config.ts`(apiBase), `api/client.ts`(ApiError 톨게이트), `api/types.ts`, `api/providers.tsx`, `ui/RouteFallback.tsx`
- mock API `/api/mock/stack-categories`, `/api/mock/stacks` + `fixtures.ts` (실 API와 응답 동일 확인)
- `features/stack` — 03 STACK 정적 그리드(카테고리 6, 타일 41, 아이콘/모노그램, 포트·어댑터 콜아웃)
- 테스트 4개(config 계약, mock 라우트 계약 2, groupStacks)
