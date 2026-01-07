# inblog-admin (PoC)

LLM 프롬프트로 글 초안을 생성하고(예: “타입스크립트 변수 선언 베스트 프랙티스 글 써줘”), 작업자가 **템플릿/블록 기반으로 편집**한 뒤 **공개/비공개 상태를 관리**하는 Admin 앱 PoC.

> 목표: “LLM → 초안 생성 → 편집 → 프리뷰 → 발행(상태 변경)” 흐름이 제품으로 성립하는지 빠르게 검증한다.

---

## 핵심 기능 (PoC 범위)

### 1) 글 생성/편집
- 프롬프트 입력 → LLM이 “템플릿 스키마에 맞는 블록 JSON” 형태로 초안 생성
- 에디터에서 블록 단위 편집
  - 텍스트(마크다운/리치텍스트), 이미지, 코드블록, 표(간단), 구분선 등
- 블록 reorder(드래그) / 삭제 / 추가

### 2) 상태 관리
- `DRAFT` / `PUBLISHED` / `PRIVATE`
- 발행/비공개 전환
- 공유(최소): **공개 글 URL 복사** 버튼

### 3) 프리뷰
- Admin 내부 프리뷰: “실제 블로그 렌더 결과와 유사한 형태”로 즉시 확인
- (추후) Blog 프리뷰 토큰 방식은 Roadmap 참고

---

## 아키텍처 개요

Admin은 **DB에 직접 접근하지 않고**, API를 통해서만 데이터/권한을 다룬다.

```
[Admin]  <->  [API]  <->  [DB]
                                   -> [Queue/Worker (LLM generation)]
                  -> [Storage/CDN (images)]
```

- Admin: 작성/편집/상태변경/LLM 요청
- API: 인증/인가, CRUD, 프리뷰 데이터 제공, LLM 작업 큐잉, 파일 업로드 서명 등
- Worker: LLM 생성 작업(장시간 작업/재시도/비용 추적)

---

## 기술 스택 (권장 / PoC 기준)

> 필요에 따라 교체 가능. PoC의 목적은 “흐름 검증”이다.

- **Next.js (App Router) + TypeScript**
- UI: shadcn/ui (선택), Tailwind (선택)
- 상태/데이터: React Query(or SWR)
- 폼: React Hook Form
- Drag & Drop: dnd-kit
- 에디터:
  - PoC 추천: “블록 폼 + 마크다운 입력 + 프리뷰” (가장 단순)
  - 확장: TipTap/Lexical로 리치텍스트 블록 강화

---

## 로컬 실행

### 요구사항
- Node.js: 20.x 권장
- 패키지 매니저: pnpm

### 설치
```bash
pnpm install
```

### 환경변수 설정
루트에 `.env.local` 생성:

```bash
# API
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000

# Auth (PoC)
# - 단순 세션/JWT 방식이면 NEXTAUTH_SECRET 같은 값
AUTH_SECRET=replace_me

# LLM (PoC에서 Admin이 직접 호출하지 않는 것을 권장)
# - 보통 API/Worker에서 사용
# OPENAI_API_KEY=replace_me

# Upload (선택)
# S3_ENDPOINT=
# S3_BUCKET=
# S3_ACCESS_KEY_ID=
# S3_SECRET_ACCESS_KEY=
```

### 실행
```bash
pnpm dev
```

---

## 스크립트

```bash
pnpm dev       # local dev
pnpm build     # production build
pnpm start     # production start
pnpm lint
pnpm typecheck
```

---

## 폴더 구조 예시

```
src/
  app/
    (auth)/
      login/
    posts/
      page.tsx              # 목록
      new/
      [postId]/
        edit/
        preview/
  components/
    editor/
      BlockEditor.tsx
      blocks/
        HeroBlock.tsx
        MarkdownBlock.tsx
        ImageBlock.tsx
        CodeBlock.tsx
        TableBlock.tsx
      schema.ts             # 템플릿/블록 스키마(zod 등)
  lib/
    api/
      client.ts             # fetch wrapper
      posts.ts              # API functions
    auth/
    utils/
```

---

## 콘텐츠 모델 (PoC)

### Post
- id, title, slug, status(DRAFT/PUBLISHED/PRIVATE)
- templateType (예: `howto`, `release-note`, `basic`)
- blocks (JSON)
- createdAt/updatedAt/publishedAt

### Block 예시(JSON)
```json
{
  "templateType": "howto",
  "blocks": [
    { "type": "hero", "title": "TS 변수 선언 베스트 프랙티스", "subtitle": "let/const 기준", "coverImageUrl": "" },
    { "type": "markdown", "content": "## 결론\n- 기본은 const...\n" },
    { "type": "code", "language": "ts", "content": "const a = 1" }
  ]
}
```

> PoC에서는 “템플릿 강제형”을 위해 `templateType`별로 허용 블록/순서를 제한할 수 있다.

---

## LLM 글 생성 플로우 (권장)

### 왜 큐/Worker가 필요한가?
- 생성 시간이 길어질 수 있음
- 재시도/중복 방지/비용 추적이 필요

### 플로우
1. Admin: 프롬프트 입력 → `POST /llm/generate` 요청
2. API: jobId 반환 + 큐에 등록
3. Worker: LLM 호출 → 결과를 “블록 JSON 스키마”로 맞춰 생성/검증
4. API/DB: 생성 결과를 `DRAFT` 리비전으로 저장
5. Admin: job 상태 polling(또는 SSE) → 완료 시 편집 화면에 반영

---

## API 계약(초안)

- `GET /posts?status=&q=&page=`
- `POST /posts` (빈 draft 생성)
- `GET /posts/:id`
- `PUT /posts/:id` (blocks 포함)
- `POST /posts/:id/publish`
- `POST /posts/:id/private`
- `POST /posts/:id/unpublish` (선택)
- `POST /llm/generate` (prompt, templateType)
- `GET /llm/jobs/:jobId`

---

## 보안/운영 메모 (PoC라도 최소)

- Admin은 외부에 공개하지 않는 것을 권장 (기본 인증 필수)
- HTML 렌더링 시 XSS 방지(허용 태그 whitelist / sanitize)
- 이미지 업로드는 서버 서명 방식 권장(직접 업로드)
- LLM 결과는 “그대로 발행 금지” → 항상 편집/검수 후 PUBLISHED

---

## Roadmap (다음 단계)

- 예약 발행(`SCHEDULED`)
- 프리뷰 토큰(draft를 Blog에서 실제 레이아웃으로 확인)
- 버전 관리(revision/rollback)
- 템플릿 2~3종 고도화(예: How-to / Release note / Case study)
- 권한(RBAC): admin/editor
- 비용 대시보드: LLM 호출 횟수/토큰/월 비용

---

## PoC의 “성공 기준” 체크리스트

- [ ] 프롬프트로 글이 “템플릿 구조를 유지”하며 생성되는가?
- [ ] 사람이 편집하기 편한가? (블록 추가/삭제/순서 변경)
- [ ] 프리뷰가 실제 게시물과 충분히 유사한가?
- [ ] 공개/비공개 전환이 문제 없이 동작하는가?
- [ ] 생성 실패/재시도/중복 생성 방지 플로우가 있는가?

---

## License
TBD
