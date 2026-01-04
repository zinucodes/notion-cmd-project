# ROADMAP: Notion 기반 연구노트 사이트 개발 로드맵

## 개발 원칙

본 로드맵은 의존성을 고려한 단계별 개발 순서를 따릅니다:
1. 프로젝트 초기 설정 → 2. 공통 모듈/컴포넌트 → 3. 핵심 기능 → 4. 추가 기능 → 5. 최적화 및 배포

각 단계는 다음 단계의 기반이 되므로, **순서를 지키는 것이 중요**합니다.

---

## Stage 1: 프로젝트 초기 설정 (골격 구축)

### 목표
프로젝트의 기반 환경을 구축하고, 개발에 필요한 모든 설정을 완료합니다.

### 왜 먼저 해야 하는가?
- 견고한 기반 없이는 기능 개발이 불가능함
- 환경 설정이 잘못되면 전체 프로젝트에 영향을 미침
- Notion API 연결 확인 후 본격적인 개발이 가능함

### 작업 내역

#### 1.1 Next.js 프로젝트 설정
- [x] Next.js 15.x 프로젝트 초기화
- [x] TypeScript, Tailwind CSS 설정 완료
- [x] shadcn/ui 설치 및 설정
- [x] ESLint, Prettier 설정

#### 1.2 Notion API 연동 준비
- [ ] Notion API 패키지 설치 (`@notionhq/client`, `react-notion-x` 등)
- [ ] `.env.local` 환경 변수 파일 생성
  ```env
  NOTION_API_KEY=secret_xxxxx
  NOTION_DATABASE_ID=xxxxx
  NEXT_PUBLIC_SITE_URL=http://localhost:3000
  NEXT_PUBLIC_SITE_NAME=Research Note Hub
  ```
- [ ] Notion Workspace에서 Integration 생성 및 API 키 발급
- [ ] Notion에 Research Notes 데이터베이스 생성
  - Title (title)
  - Category (select)
  - Tags (multi-select)
  - Author (rich_text)
  - Status (select)
  - Summary (rich_text)
  - Created (created_time)
  - Updated (last_edited_time)
  - Published (checkbox)
- [ ] Database를 Integration에 연결
- [ ] API 연결 테스트 (간단한 데이터 조회 확인)

#### 1.3 기본 레이아웃 구조 설정
- [ ] `/app/layout.tsx` 수정 (공통 메타데이터, 폰트 설정)
- [ ] 기본 라우팅 구조 생성
  ```
  /app
    ├── page.tsx (홈)
    ├── posts/
    │   ├── page.tsx (전체 글 목록)
    │   └── [slug]/page.tsx (글 상세)
    ├── categories/
    │   ├── page.tsx (카테고리 목록)
    │   └── [category]/page.tsx (카테고리별 글 목록)
    ├── tags/
    │   ├── page.tsx (태그 목록)
    │   └── [tag]/page.tsx (태그별 글 목록)
    └── search/
        └── page.tsx (검색 결과)
  ```

### 예상 소요 시간
**2-3일** (Notion 데이터베이스 설계 및 API 연결 테스트 포함)

### 완료 기준
- ✅ Next.js 프로젝트가 정상적으로 실행됨 (`npm run dev`)
- ✅ Notion API로 데이터베이스 목록을 조회할 수 있음
- ✅ 환경 변수가 올바르게 로드됨
- ✅ 기본 페이지 라우팅이 작동함 (404 페이지라도 경로가 인식됨)

---

## Stage 2: 공통 모듈/컴포넌트 개발

### 목표
모든 페이지에서 재사용되는 핵심 유틸리티와 UI 컴포넌트를 먼저 구축합니다.

### 왜 먼저 해야 하는가?
- 중복 코드를 방지하고 일관된 코드베이스 유지
- 핵심 기능 개발 시 공통 컴포넌트를 바로 활용 가능
- Notion 데이터 변환 로직을 한 곳에서 관리하여 유지보수 용이

### 작업 내역

#### 2.1 Notion API 유틸리티 (`/lib/notion`)
- [ ] `/lib/notion/client.ts`: Notion 클라이언트 초기화 및 싱글톤 패턴
- [ ] `/lib/notion/database.ts`: 데이터베이스 쿼리 함수
  - `getAllPosts()`: 전체 글 목록 조회
  - `getPostBySlug(slug)`: 특정 글 조회
  - `getPostsByCategory(category)`: 카테고리별 글 조회
  - `getPostsByTag(tag)`: 태그별 글 조회
  - `getAllCategories()`: 전체 카테고리 목록
  - `getAllTags()`: 전체 태그 목록
- [ ] `/lib/notion/blocks.ts`: Notion 페이지 블록 조회 함수
- [ ] `/lib/notion/types.ts`: TypeScript 타입 정의
  - `Post`, `Category`, `Tag`, `NotionBlock` 등

#### 2.2 Notion 블록 → React 컴포넌트 렌더러
- [ ] `/components/notion/NotionRenderer.tsx`: 메인 렌더러 컴포넌트
- [ ] `/components/notion/blocks/`: 블록 타입별 컴포넌트
  - `Paragraph.tsx`: 일반 텍스트
  - `Heading.tsx`: H1, H2, H3
  - `BulletedList.tsx`, `NumberedList.tsx`: 목록
  - `Code.tsx`: 코드 블록 (syntax highlighting 포함)
  - `Image.tsx`: 이미지 (Next.js Image 최적화)
  - `Quote.tsx`: 인용
  - `Divider.tsx`: 구분선
  - `Table.tsx`: 표
  - `Callout.tsx`: 콜아웃
  - `Toggle.tsx`: 토글 블록
- [ ] `/lib/notion/render-utils.ts`: 렌더링 헬퍼 함수

#### 2.3 공통 UI 컴포넌트
- [ ] shadcn/ui 컴포넌트 추가
  ```bash
  npx shadcn@latest add button card badge input
  npx shadcn@latest add separator avatar skeleton
  ```
- [ ] `/components/layout/Header.tsx`: 헤더 (로고, 네비게이션, 검색 아이콘)
- [ ] `/components/layout/Footer.tsx`: 푸터 (저작권, 링크)
- [ ] `/components/layout/Container.tsx`: 반응형 컨테이너
- [ ] `/components/ui/CategoryBadge.tsx`: 카테고리 배지
- [ ] `/components/ui/TagBadge.tsx`: 태그 배지
- [ ] `/components/ui/LoadingSpinner.tsx`: 로딩 스피너
- [ ] `/components/ui/ErrorMessage.tsx`: 에러 메시지

#### 2.4 유틸리티 함수
- [ ] `/lib/utils/date.ts`: 날짜 포맷팅 함수
- [ ] `/lib/utils/slug.ts`: URL slug 생성 함수
- [ ] `/lib/utils/truncate.ts`: 텍스트 요약 함수
- [ ] `/lib/utils/search.ts`: 검색 로직 (향후 사용)

### 예상 소요 시간
**5-7일** (Notion 블록 렌더러 구현이 가장 시간 소요)

### 완료 기준
- ✅ Notion API를 통해 데이터베이스의 모든 글을 조회할 수 있음
- ✅ Notion 페이지의 모든 블록을 조회하고 JSON으로 파싱할 수 있음
- ✅ 주요 Notion 블록 타입(텍스트, 제목, 목록, 코드, 이미지)이 React 컴포넌트로 렌더링됨
- ✅ Header, Footer가 모든 페이지에 표시됨
- ✅ TypeScript 타입 에러가 없음

---

## Stage 3: 핵심 기능 개발 (글 목록 & 상세)

### 목표
사이트의 핵심인 "글 읽기" 기능을 완성합니다.

### 왜 이 순서인가?
- 글 목록과 상세 페이지는 사이트의 가장 기본적인 기능
- 이 기능이 작동해야 다른 기능(카테고리, 태그, 검색)을 추가할 수 있음
- 사용자에게 최소 기능 제품(MVP)을 빠르게 제공 가능

### 작업 내역

#### 3.1 홈 페이지 (`/app/page.tsx`)
- [ ] Hero Section: 사이트 소개 및 타이틀
- [ ] 최신 글 섹션: 최근 6개 글 카드 표시
- [ ] 카테고리별 최신 글: 주요 카테고리 3개와 각각의 최신 글
- [ ] 반응형 그리드 레이아웃 적용

#### 3.2 전체 글 목록 페이지 (`/app/posts/page.tsx`)
- [ ] 글 목록 조회 및 표시 (최신순 정렬)
- [ ] 글 카드 컴포넌트 (`/components/posts/PostCard.tsx`)
  - 제목, 요약, 작성일, 카테고리, 태그 표시
  - 썸네일 이미지 (있을 경우)
  - 호버 효과
- [ ] 페이지네이션 컴포넌트 (`/components/ui/Pagination.tsx`)
  - 페이지당 12개 글 표시
  - 이전/다음 버튼 및 페이지 번호
- [ ] 로딩 상태 (`loading.tsx`)
- [ ] 빈 상태 처리 (글이 없을 때)

#### 3.3 글 상세 페이지 (`/app/posts/[slug]/page.tsx`)
- [ ] 동적 라우팅 설정 (`generateStaticParams` 사용)
- [ ] 글 메타 정보 표시
  - 제목 (큰 제목 스타일)
  - 작성자, 작성일, 수정일
  - 카테고리, 태그
  - 상태 (연구 진행 상태)
- [ ] Notion 본문 렌더링 (`NotionRenderer` 컴포넌트 사용)
- [ ] 목차(TOC) 컴포넌트 (`/components/posts/TableOfContents.tsx`)
  - H1, H2, H3 헤딩 자동 추출
  - 스크롤 시 현재 위치 하이라이트
  - Sticky 위치 고정 (데스크톱)
- [ ] 관련 글 추천 섹션
  - 같은 카테고리의 다른 글 3개 표시
- [ ] 반응형 레이아웃 (본문 + 사이드바 TOC)

#### 3.4 SEO 메타데이터
- [ ] 동적 메타태그 생성 (`generateMetadata`)
  - 제목, 설명, OG 이미지, 트위터 카드
- [ ] JSON-LD 구조화 데이터 (Article schema)

### 예상 소요 시간
**6-8일**

### 완료 기준
- ✅ 홈 페이지에서 최신 글을 확인할 수 있음
- ✅ `/posts` 페이지에서 전체 글 목록을 볼 수 있음
- ✅ 글 카드를 클릭하면 상세 페이지로 이동함
- ✅ 상세 페이지에서 Notion 글의 모든 내용이 올바르게 렌더링됨
- ✅ 목차가 자동 생성되고 클릭 시 해당 섹션으로 스크롤됨
- ✅ 페이지네이션이 작동함 (12개 이상의 글이 있을 때)
- ✅ Open Graph 메타태그가 올바르게 생성됨 (소셜 미디어 공유 시 미리보기 확인)

---

## Stage 4: 추가 기능 개발 (카테고리, 태그, 검색)

### 목표
콘텐츠 탐색 및 발견 기능을 추가하여 사용자 경험을 향상시킵니다.

### 왜 이 순서인가?
- 기본 글 읽기 기능이 완성된 후에야 분류/검색 기능이 의미 있음
- 카테고리/태그는 기존 데이터 구조를 활용하므로 추가 개발이 상대적으로 빠름

### 작업 내역

#### 4.1 카테고리 기능
- [ ] 카테고리 목록 페이지 (`/app/categories/page.tsx`)
  - 모든 카테고리와 각각의 글 개수 표시
  - 그리드 레이아웃으로 카테고리 카드 배치
- [ ] 카테고리별 글 목록 페이지 (`/app/categories/[category]/page.tsx`)
  - 선택한 카테고리의 글만 필터링
  - 페이지네이션 적용
  - 카테고리 설명/아이콘 표시
- [ ] 카테고리 네비게이션 (Header에 드롭다운 메뉴)

#### 4.2 태그 기능
- [ ] 태그 목록 페이지 (`/app/tags/page.tsx`)
  - 태그 클라우드: 사용 빈도에 따라 크기 차등
  - 알파벳/가나다순 정렬 옵션
- [ ] 태그별 글 목록 페이지 (`/app/tags/[tag]/page.tsx`)
  - 선택한 태그가 있는 글만 필터링
  - 페이지네이션 적용
- [ ] 태그 배지 클릭 시 태그 페이지로 이동

#### 4.3 검색 기능
- [ ] 검색 UI (`/components/search/SearchBar.tsx`)
  - Header에 검색 아이콘 추가
  - 클릭 시 모달 또는 오버레이 검색창 표시
  - 실시간 검색 제안 (debounce 적용)
- [ ] 검색 결과 페이지 (`/app/search/page.tsx`)
  - URL 쿼리 파라미터로 검색어 전달 (`/search?q=keyword`)
  - 제목, 요약, 본문 내용에서 검색
  - 검색어 하이라이팅
  - 검색 결과 개수 표시
- [ ] 검색 알고리즘
  - 클라이언트 측 검색 (초기 버전)
  - Fuse.js 또는 유사 라이브러리 활용 (퍼지 검색)

#### 4.4 필터링 UI 개선
- [ ] `/posts` 페이지에 필터 사이드바 추가
  - 카테고리별 필터
  - 태그별 필터
  - 정렬 옵션 (최신순, 오래된 순, 제목순)

### 예상 소요 시간
**5-6일**

### 완료 기준
- ✅ `/categories` 페이지에서 모든 카테고리를 볼 수 있음
- ✅ 특정 카테고리를 클릭하면 해당 카테고리의 글만 표시됨
- ✅ `/tags` 페이지에서 태그 클라우드를 볼 수 있음
- ✅ 특정 태그를 클릭하면 해당 태그의 글만 표시됨
- ✅ 검색창에서 키워드를 입력하면 관련 글이 표시됨
- ✅ 검색 결과에서 검색어가 하이라이트됨

---

## Stage 5: 최적화 및 배포

### 목표
성능, SEO, 접근성을 개선하고 프로덕션 배포를 완료합니다.

### 왜 마지막인가?
- 기능이 완성된 후에 최적화를 해야 정확한 측정 가능
- 프로덕션 배포 전에 모든 기능이 작동하는지 검증 필요

### 작업 내역

#### 5.1 성능 최적화
- [ ] ISR(Incremental Static Regeneration) 설정
  - 글 목록: `revalidate: 300` (5분)
  - 글 상세: `revalidate: 300` + 온디맨드 revalidation
  - 카테고리/태그: `revalidate: 3600` (1시간)
- [ ] 이미지 최적화
  - Next.js `<Image>` 컴포넌트로 전환 (미처리된 이미지)
  - 적절한 `sizes` 속성 설정
  - Lazy loading 적용
- [ ] 코드 스플리팅 확인
  - 동적 import 활용 (`next/dynamic`)
  - 번들 사이즈 분석 (`@next/bundle-analyzer`)
- [ ] 캐싱 전략 검토
  - Notion API 응답 캐싱 (메모리 또는 Redis)
  - stale-while-revalidate 패턴 적용

#### 5.2 SEO 최적화
- [ ] `sitemap.xml` 자동 생성 (`/app/sitemap.ts`)
- [ ] `robots.txt` 설정 (`/app/robots.ts`)
- [ ] 구조화 데이터 검증 (Google Rich Results Test)
- [ ] 메타태그 검증 (각 페이지별)
- [ ] 시맨틱 HTML 검토 (h1, main, article, nav 등)

#### 5.3 접근성 (a11y) 개선
- [ ] ARIA 레이블 추가 (버튼, 링크, 네비게이션)
- [ ] 키보드 네비게이션 테스트
  - Tab 순서 확인
  - Enter/Space 키로 버튼 동작 확인
- [ ] 색상 대비 검증 (WCAG AA 기준)
- [ ] 스크린 리더 테스트 (VoiceOver/NVDA)
- [ ] Focus indicator 스타일 추가

#### 5.4 에러 처리 및 로딩 상태
- [ ] 전역 에러 페이지 (`/app/error.tsx`)
- [ ] 404 페이지 커스터마이징 (`/app/not-found.tsx`)
- [ ] Notion API 에러 핸들링
  - Rate limit 초과 시 폴백 메시지
  - 네트워크 오류 시 재시도 로직
- [ ] 로딩 스켈레톤 UI (`loading.tsx` 추가)

#### 5.5 반응형 디자인 검증
- [ ] 모바일 (375px, 414px)
- [ ] 태블릿 (768px, 1024px)
- [ ] 데스크톱 (1280px, 1920px)
- [ ] 터치 디바이스 인터랙션 확인

#### 5.6 크로스 브라우저 테스트
- [ ] Chrome, Firefox, Safari, Edge
- [ ] iOS Safari, Android Chrome

#### 5.7 성능 측정 및 개선
- [ ] Lighthouse 테스트 (Desktop & Mobile)
  - Performance: 90점 이상 목표
  - Accessibility: 90점 이상 목표
  - Best Practices: 90점 이상 목표
  - SEO: 90점 이상 목표
- [ ] Core Web Vitals 측정
  - LCP (Largest Contentful Paint): 2.5초 이내
  - FID (First Input Delay): 100ms 이내
  - CLS (Cumulative Layout Shift): 0.1 이하

#### 5.8 배포 설정 (Vercel)
- [ ] Vercel 프로젝트 생성 및 GitHub 연동
- [ ] 환경 변수 설정 (Production)
  - `NOTION_API_KEY`
  - `NOTION_DATABASE_ID`
  - `NEXT_PUBLIC_SITE_URL`
- [ ] 도메인 연결 (선택 사항)
- [ ] 프리뷰 배포 테스트
- [ ] 프로덕션 배포
- [ ] 배포 후 smoke test
  - 홈 페이지 로딩 확인
  - 글 목록 조회 확인
  - 글 상세 페이지 확인
  - 검색 기능 확인

#### 5.9 모니터링 및 분석 (선택 사항)
- [ ] Vercel Analytics 활성화
- [ ] Google Analytics 또는 Plausible 연동
- [ ] Error tracking (Sentry 등)

### 예상 소요 시간
**4-5일**

### 완료 기준
- ✅ Lighthouse 모든 항목 90점 이상
- ✅ LCP 2.5초 이내 (모바일 기준)
- ✅ 모든 주요 브라우저에서 정상 작동
- ✅ Vercel에 성공적으로 배포됨
- ✅ 프로덕션 환경에서 Notion API 연동 정상 작동
- ✅ sitemap.xml이 자동 생성됨 (`/sitemap.xml` 접속 시 확인)
- ✅ 모바일, 태블릿, 데스크톱에서 레이아웃이 깨지지 않음

---

## 총 예상 개발 기간

| Stage | 소요 시간 | 누적 시간 |
|-------|----------|----------|
| Stage 1: 프로젝트 초기 설정 | 2-3일 | 2-3일 |
| Stage 2: 공통 모듈/컴포넌트 | 5-7일 | 7-10일 |
| Stage 3: 핵심 기능 개발 | 6-8일 | 13-18일 |
| Stage 4: 추가 기능 개발 | 5-6일 | 18-24일 |
| Stage 5: 최적화 및 배포 | 4-5일 | 22-29일 |

**총 예상 기간: 약 3-4주** (1인 개발 기준, 하루 6-8시간 작업 가정)

---

## 마일스톤

### 🎯 Milestone 1: Alpha (Stage 1-2 완료)
- Notion API 연동 완료
- 기본 레이아웃 및 공통 컴포넌트 완성
- **목표**: 개발 환경 완전히 구축

### 🎯 Milestone 2: Beta (Stage 3 완료)
- 글 목록 및 상세 페이지 작동
- **목표**: 최소 기능 제품(MVP) 완성, 내부 테스트 가능

### 🎯 Milestone 3: RC (Stage 4 완료)
- 카테고리, 태그, 검색 기능 추가
- **목표**: 모든 주요 기능 완성, 사용자 피드백 수집

### 🎯 Milestone 4: Production (Stage 5 완료)
- 성능 최적화 및 배포
- **목표**: 프로덕션 릴리스, 실사용자 서비스 제공

---

## 위험 요소 및 대응 전략

| 위험 요소 | 발생 가능성 | 영향도 | 대응 방안 |
|----------|------------|--------|----------|
| Notion API Rate Limit 초과 | 높음 | 높음 | ISR 캐싱으로 API 호출 최소화, 에러 핸들링 강화 |
| Notion 블록 타입 미지원 | 중간 | 중간 | 단계적 지원, 폴백 UI 제공 |
| 이미지 URL 만료 (Notion 서명된 URL) | 중간 | 중간 | 이미지 프록시 또는 주기적 재조회 고려 |
| 성능 목표 미달성 | 낮음 | 높음 | Stage 5에서 집중 최적화, 필요 시 CDN 활용 |

---

## 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|------|------|--------|----------|
| 1.0 | 2026-01-04 | - | 최초 작성 |

---

## 참고 사항

- 이 로드맵은 **가이드라인**이며, 실제 개발 중 발견되는 이슈에 따라 유연하게 조정 가능합니다.
- 각 Stage 완료 후 간단한 **회고(Retrospective)**를 진행하여 다음 단계에 반영하는 것을 권장합니다.
- Notion 데이터베이스 구조가 변경될 경우, Stage 2의 타입 정의 및 API 함수를 먼저 업데이트해야 합니다.
