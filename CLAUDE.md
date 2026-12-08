# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **레포지토리**: `/Users/comseong/dev/projects_uz` (`https://github.com/roboticsware/projects_uz.git`)
- **총 대화 수 / 스텝 수**: 1건 / 1,649 스텝 (대화 ID: `e0e67576-fb22-435c-ad63-c41346ef94e9`, *Website Cloning Request*)
- **최근 작업일**: 2026-05-08

---

## 1. 프로젝트 개요

### 목적
`https://projects.raspberrypi.org/`를 벤치마킹한 우즈베키스탄 학생·교사용 **자기주도 인터랙티브 코딩/로보틱스 학습 플랫폼** (`projects_uz`).
학생들은 난이도·기술 스택·하드웨어 조건으로 프로젝트를 필터링하고, 단계별(`<h2>` 기준 스텝 분할) Markdown + Vue(MDC) 인터랙티브 콘텐츠와 퀴즈를 따라 학습한 뒤 완료 배지를 획득한다. 교사/관리자는 에디터에서 직접 다국어 프로젝트 콘텐츠를 작성·이미지 업로드·심사 제출하고, 관리자 대시보드에서 승인/반려 및 사용자 역할을 관리한다.

### 기술 스택
- **프레임워크 / UI**: Nuxt 3 (`^3.15.0`), Vue 3 (`^3.5.34`), Tailwind CSS (`@nuxtjs/tailwindcss`)
- **콘텐츠 엔진**: `@nuxt/content` (`^2.13.4`, `github-dark` 코드 하이라이트), MDC 커스텀 컴포넌트 (`ProjectTask`, `ProjectAlert`, `ProjectExpand`, `QuizBox`, `ProsePre`)
- **다국어(i18n)**: `@nuxtjs/i18n` (`^9.0.0`) — `uz`(기본), `ko`, `en` 3개 언어, `strategy: 'prefix'`
- **DB / ORM**: Turso (`@libsql/client`) + Drizzle ORM (`drizzle-orm`, `drizzle-kit`) — `TURSO_DATABASE_URL` 미설정 시 로컬 `./local.db` 폴백(`server/utils/db.ts`)
- **인증 / 세션**: `nuxt-auth-utils` (`^0.5.29`) — Google OAuth + 이메일/비밀번호 회원가입·로그인, 암호화 쿠키 세션, 역할 기반 접근 제어(`student` | `teacher` | `sub_admin` | `admin`)
- **이미지 스토리지**: Cloudflare R2 (`@aws-sdk/client-s3`) + `sharp` (업로드 시 최대 폭 1200px 리사이즈 및 WebP 변환)
- **테스트**: Vitest (`^1.4.0`), `@nuxt/test-utils`, `@vue/test-utils`, `happy-dom`

### 연관 레포지토리 / 워크스페이스
- 이 레포는 단독 Nuxt 3 풀스택 레포로 운영되며 멀티 레포 워크스페이스 종속성은 없다.
- 참고로 기획 초기 대화에서 사용자의 기존 프로젝트(`pico-editor`, Ionic + Vue.js 기반)가 언급되었으나 코드베이스 간 직접 연결은 없다.

---

## 2. 디렉토리 구조 및 핵심 파일

```text
projects_uz/
├── nuxt.config.ts                # 모듈(@nuxt/content, tailwindcss, i18n, nuxt-auth-utils) 및 i18n/하이라이트 설정
├── drizzle.config.ts             # Turso용 Drizzle Kit 설정 (schema: ./server/database/schema.ts)
├── vitest.config.ts              # Nuxt 환경 Vitest 설정 (happy-dom)
├── .env.example                  # 필요한 환경변수 템플릿 (실제 비밀값은 .env에 별도 보관)
├── app.vue
├── layouts/
│   └── default.vue               # 전역 헤더, 언어 전환, 모바일 드로어, 로그인/프로필/관리자 드롭다운
├── i18n/
│   └── i18n.config.ts            # uz / ko / en UI 문자열 및 필터 옵션 정의
├── middleware/
│   ├── auth.ts                   # 로그인 필수 라우트 가드
│   ├── teacher.ts                # teacher | sub_admin | admin 접근 허용 (/write)
│   └── admin.ts                  # sub_admin | admin 접근 허용 (/admin)
├── components/
│   ├── ProjectCompletion.vue     # 프로젝트 완료 버튼, confetti 효과, 추천 로직
│   └── content/                  # Nuxt Content MDC 컴포넌트 (QuizBox, ProjectTask, ProjectAlert, ProjectExpand, ProsePre)
├── content/
│   ├── uz/projects/first-project.md
│   ├── ko/projects/{first-project.md, second-project.md}
│   └── en/projects/first-project.md
├── pages/
│   ├── index.vue                 # 메인 랜딩 페이지
│   ├── projects/index.vue        # 프로젝트 목록 및 다중 필터(난이도/기술/하드웨어/검색)
│   ├── projects/[...slug].vue    # 프로젝트 상세 (<h2> 기준 단계별 네비게이션, 완료 처리)
│   ├── auth/{login.vue, signup.vue} # 로그인 및 회원가입(역할 선택 포함)
│   ├── profile.vue               # 사용자 프로필(역할 표기), 수료 배지, 계정 삭제
│   ├── write.vue                 # 교사/관리자용 UGC 프로젝트 작성·이미지 업로드·심사 제출 에디터
│   └── admin/index.vue           # 관리자 대시보드 (콘텐츠 심사 탭 + 사용자 역할 관리 탭)
├── server/
│   ├── database/schema.ts        # users, project_progress, user_projects, user_project_translations, content_reviews
│   ├── utils/db.ts               # useDb() Drizzle + LibSQL 클라이언트 초기화
│   ├── routes/auth/google.get.ts # Google OAuth 콜백
│   └── api/
│       ├── auth/{login.post.ts, register.post.ts}
│       ├── projects/{complete.post.ts, save.post.ts, submit.post.ts, delete.post.ts, my.get.ts}
│       ├── admin/{projects.get.ts, review.post.ts, users.get.ts, user-role.post.ts}
│       ├── user/{badges.get.ts, delete.delete.ts}
│       └── upload-image.post.ts  # R2 이미지 업로드 (WebP 변환, 10MB 제한)
└── tests/
    ├── vitest.unit.config.ts     # 순수 Vue 단위 테스트용 Vitest 설정
    ├── QuizBox.spec.ts
    └── i18n.spec.ts
```

---

## 3. Antigravity 주요 작업 이력

### Git 커밋 흐름 (최신순 요약)
1. **초기 데모 사이트 구축 (`dcd4d32` ~ `4ad13f1`, 2026-05-07)**
   - Nuxt 3 + `@nuxt/content` + Tailwind CSS 기반으로 `projects.raspberrypi.org` 스타일의 프로젝트 목록/필터, 단계별 상세 페이지(`<h2>` 분할), MDC 컴포넌트(`QuizBox`, `ProjectTask`, `ProjectAlert`, `ProjectExpand`) 구현.
2. **백엔드·인증·수료 추적 통합 (`48bf592`, 2026-05-07)**
   - Drizzle ORM + Turso(`users`, `project_progress`), `nuxt-auth-utils` 기반 Google OAuth 및 이메일 로그인/회원가입, 프로젝트 완료(`canvas-confetti`), 프로필 배지 조회 및 회원 탈퇴 API 구현.
   - Node v22.12.0 환경 세팅 및 `.gitignore` 정리(`9f19937`).
3. **국제화(i18n)·모바일 UI·콘텐츠 메타 보강 (`24654bf` ~ `49981fe`, 2026-05-07 ~ 05-08)**
   - `uz`/`ko`/`en` 다국어 라우팅(`strategy: 'prefix'`), 인증 리다이렉트 지원, 하드웨어 카테고리 분리 및 한국어 프로젝트 번역 추가.
   - 모바일 드로어 네비게이션 추가(`ccdcaa4`), Vitest 단위 테스트 추가(`7b6ef86`), 프로젝트 작성자(`author`) 메타데이터 표시(`49981fe`).
4. **UGC 프로젝트 작성 및 관리자 심사/권한 관리 시스템 (`b1865c2`, 2026-05-08, `admin_page` 브랜치)**
   - `schema.ts`에 `users.role`, `user_projects`, `user_project_translations`, `content_reviews` 테이블 추가.
   - Cloudflare R2 + `sharp` WebP 이미지 업로드(`server/api/upload-image.post.ts`) 구현.
   - 교사 이상 전용 작성 페이지(`pages/write.vue`, `middleware/teacher.ts`) 및 저장/제출/삭제/내 글 조회 API 구축.
   - 관리자 대시보드(`pages/admin/index.vue`, `middleware/admin.ts`) 구축: 콘텐츠 심사(승인/반려/수정요청), 사용자 목록 및 `admin` 전용 역할 변경 API(`server/api/admin/*`), 프로필 내 `role` 표기 추가.

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 Git 브랜치**: `admin_page` (`origin/admin_page`와 동기화, 최신 커밋 `b1865c2`)
  - 참고: `main` 브랜치는 `49981fe`에 머물러 있으며, UGC/관리자 대시보드 기능은 `admin_page` 브랜치에만 반영되어 있다.
- **Uncommitted 변경사항**: 없음 (`git status -sb` 클린 상태).

### 확인된 미완료 항목 / 알려진 이슈 / 다음 단계
1. **UGC 승인 콘텐츠와 공개 프로젝트 목록/상세 페이지 연동**:
   - 현재 `pages/projects/index.vue`와 `pages/projects/[...slug].vue`는 정적 Markdown(`queryContent`)만 조회하고 있다.
   - `admin_page`에서 구현된 DB 기반 UGC(`user_projects` 중 `status = 'published'` 및 `user_project_translations`)가 실제 `/projects` 목록 및 상세 페이지에 노출·렌더링되도록 API 조회 및 Markdown 렌더링 연동을 구현해야 한다.
2. **`admin_page` 브랜치 검증 및 `main` 머지**:
   - `drizzle-kit` 스키마 푸시/마이그레이션이 실제 Turso DB에 반영되었는지 확인 후, `pages/write.vue` · `server/api/upload-image.post.ts` · `pages/admin/index.vue` 동작을 E2E 점검하고 `main`으로 머지한다.
3. **패키지 매니저 락파일 정리**:
   - 루트에 `yarn.lock`과 `package-lock.json`이 공존하므로(최근 `b1865c2`에서 `package-lock.json` 추가됨) 팀 표준 패키지 매니저(`npm` 또는 `yarn`)를 하나로 통일하는 것이 좋다.
4. **관리자 계정 초기 부트스트랩**:
   - 신규 가입 계정의 기본 `role`은 `student`이다(회원가입 화면에서 선택 가능한 범위 외에 `admin`/`sub_admin` 승격 필요 시 Turso DB에서 직접 `UPDATE users SET role = 'admin' WHERE email = '...';` 실행 필요).

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

### 주요 명령어 (`package.json` 기준)
```bash
# 개발 서버 실행
npm run dev          # 또는 yarn dev

# 프로덕션 빌드 및 프리뷰 (포트 3001)
npm run build        # 또는 yarn build
npm run preview      # NITRO_PORT=3001 nuxt preview

# 단위 테스트 실행
npx vitest run --config tests/vitest.unit.config.ts
# 또는 Nuxt 전체 테스트 환경: npm test (vitest)

# Drizzle DB 스키마 동기화
npx drizzle-kit push
```

### 필요한 환경변수 (`.env.example` 기준 — 실제 값은 `.env`에 설정)
- **Turso DB**: `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`
- **Google OAuth & 세션**: `NUXT_OAUTH_GOOGLE_CLIENT_ID`, `NUXT_OAUTH_GOOGLE_CLIENT_SECRET`, `NUXT_SESSION_PASSWORD` (32자 이상)
- **Cloudflare R2 이미지 업로드**: `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL`

### 작업 시 주의사항 및 컨벤션
- **Node 버전**: 프로젝트 설정 당시 Node `22.12.0` 기준으로 동작 확인됨.
- **i18n URL 전략**: `nuxt.config.ts`에서 `strategy: 'prefix'`(`uz` 기본, `ko`, `en`)를 사용하므로 페이지 이동 시 `localePath(...)`를 사용하고, 신규 UI 텍스트 추가 시 `i18n/i18n.config.ts`의 3개 언어 키를 모두 맞춘다.
- **권한 모델**: `student` < `teacher` (`middleware/teacher.ts`) < `sub_admin` < `admin` (`middleware/admin.ts`). 역할 변경 API(`server/api/admin/user-role.post.ts`)는 `admin` 전용으로 유지한다.
- **Markdown 프로젝트 구조**: `pages/projects/[...slug].vue`는 본문의 `<h2>` 태그를 기준으로 자동 스텝을 분할하므로 콘텐츠 및 UGC 가이드 작성 시 각 스텝 제목을 `##`로 구분해야 한다.
