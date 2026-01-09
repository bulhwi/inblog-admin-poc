# 연오재 SI 프로젝트 PRD (POC)
> 문서 버전: v0.1 (초안)  
> 기준일: 2026-01-09 (Asia/Seoul)  
> 목표: 소수 사용자(≤5명) 환경에서 **어드민 기반 글 작성/관리 + LLM 초안 생성**을 빠르게 검증(POC)하고, 추후 큐/워커 분리로 확장 가능한 구조를 확보한다.

---

## 0. 한 줄 요약
- **단일 NestJS Admin API**에서 로그인/권한/글 관리 + **LLMJob 기반 비동기 처리(인메모리 실행 큐)**를 제공한다.  
- LLM은 **OpenAI로 POC**를 진행하되, NestJS 레벨에서 **`LLMProvider` 추상화**를 미리 도입한다.  
- Redis/BullMQ 큐/별도 워커는 **우선순위를 낮추고 차기**로 미룬다.

---

## 1. 배경과 문제 정의
- 초기 사용자 수는 당분간 **최대 5명 수준**으로 예상된다.
- 그럼에도 LLM 호출은 상대적으로 오래 걸리거나(수 초~수십 초), 외부 장애/레이트리밋(429) 등으로 실패할 수 있다.
- 따라서 POC에서도 아래는 반드시 필요하다.
  - 작업(LLM) **요청/진행/완료/실패 상태 추적**
  - 결과/에러/시도 횟수/프롬프트 버전 기록(재현성)
  - 제공자(OpenAI→다른 API) 교체 가능성 확보

---

## 2. 목표 / 비목표

### 2.1 목표 (POC)
1) **인증/계정**
- 로그인 아이디는 이메일이 아닌 `userId`
- 가입 시 이메일 인증(verify) 수행
- 비밀번호 분실 시 이메일 기반 재설정(Reset)

2) **권한/소유권**
- `ADMIN`, `EDITOR` 역할
- 콘텐츠(글)는 `authorId`로 소유권 관리  
  - ADMIN: 전체 접근  
  - EDITOR: 본인 글만 수정/삭제(Ownership)

3) **콘텐츠(글) CRUD**
- 글 생성/목록/상세/수정/삭제
- 상태: `DRAFT`, `PUBLISHED`

4) **LLM 기능(POC)**
- P0 작업 타입: `DRAFT` (글 초안 생성)
- LLMJob 생성 → **jobId 즉시 반환** → 백그라운드 처리 → 상태/결과 조회(폴링)
- `LLMProvider` 추상화 + `OpenAIProvider` 구현

5) **운영 최소**
- `promptVersion`, `traceId`, `attempts`, `error` 기록
- 기본 로그 상관관계(traceId) 확보

### 2.2 비목표 (차기)
- Redis/BullMQ 기반 큐, 별도 `llm-worker` 분리
- SSE/WebSocket 실시간 푸시
- 조직(Org) 단위 멀티테넌시, 사용자 초대/2FA
- 웹 검색/리트리벌 고도화(검색 API, 벡터DB)
- 정교한 비용/토큰 사용량 분석 대시보드

---

## 3. 사용자/권한 모델

### 3.1 사용자 유형
- **ADMIN**: 시스템 전반 설정/관리, 모든 콘텐츠 및 작업 조회/관리
- **EDITOR**: 본인 콘텐츠 작성/관리, 본인 요청 LLMJob 조회

### 3.2 인증 정책
- 로그인 입력: `userId + password`
- 이메일은:
  - 가입 인증(verify)
  - 비밀번호 재설정(분실 복구) 채널

### 3.3 기본 정책
- `isEmailVerified=false`인 계정은 로그인 차단(어드민 보안/운영상 권장)
- `isActive=false`는 로그인 차단

---

## 4. 시스템 아키텍처(POC)

### 4.1 구성 요소
- Admin UI (별도 FE)
- Admin API (NestJS) — 단일 프로세스/서비스
- PostgreSQL
- OpenAI API

### 4.2 Mermaid — 아키텍처
```mermaid
flowchart LR
  UI["Admin UI"] -->|HTTPS| API["Admin API (NestJS)"]
  API --> DB[("PostgreSQL")]
  API -->|LLM Call| OAI["OpenAI API"]

  subgraph API["Admin API 내부 모듈"]
    AUTH["AuthModule<br/>- userId 로그인<br/>- 이메일 인증<br/>- 비번 재설정"]
    CONTENT["ContentModule<br/>- 글 CRUD<br/>- authorId 소유권"]
    JOB["LLMJobModule<br/>- 작업 생성/조회<br/>- promptVersion 저장"]
    RUNNER["JobRunner (In-memory 실행 큐)<br/>- 상태전이<br/>- 에러/시도 기록"]
    PROVIDER["LLMProvider (추상화)<br/>OpenAIProvider(POC)"]
  end

  AUTH --> DB
  CONTENT --> DB
  JOB --> DB
  RUNNER --> DB
  RUNNER --> PROVIDER
  PROVIDER --> OAI
```

### 4.3 Mermaid — LLMJob 처리 시퀀스(폴링)
```mermaid
sequenceDiagram
  participant UI as Admin UI
  participant API as Admin API
  participant DB as PostgreSQL
  participant OAI as OpenAI

  UI->>API: POST /llm/jobs (type=DRAFT, contentId, promptVersion)
  API->>DB: INSERT LLMJob(status=PENDING, requestedById, traceId)
  API-->>UI: 200 { jobId }

  Note over API: In-memory JobRunner enqueue(jobId)

  API->>DB: UPDATE LLMJob(PENDING->PROCESSING, attempts++)
  API->>DB: SELECT Content by contentId
  API->>OAI: generateText via LLMProvider(OpenAIProvider)
  OAI-->>API: response text
  API->>DB: UPDATE LLMJob(status=SUCCEEDED, result)

  UI->>API: GET /llm/jobs/:id (polling)
  API-->>UI: status/result
```

---

## 5. 데이터베이스 스키마(POC 최소)

> 저장소: PostgreSQL (Prisma 등 ORM 사용 가정)  
> 원칙: POC에서 필요한 최소를 먼저 만들되, 차기(큐/워커/추가 LLM 타입) 확장 시 큰 변경이 없도록 컬럼/인덱스를 잡는다.

### 5.1 ERD (Mermaid)
```mermaid
erDiagram
  users ||--o{ contents : writes
  users ||--o{ llm_jobs : requests
  contents ||--o{ llm_jobs : generates_for

  users ||--o{ email_verification_tokens : verifies
  users ||--o{ password_reset_tokens : resets

  users {
    uuid id PK
    varchar user_id UK
    varchar email UK
    text password_hash
    user_role role
    boolean is_email_verified
    boolean is_active
    timestamptz last_login_at
    timestamptz created_at
    timestamptz updated_at
  }

  contents {
    uuid id PK
    varchar title
    text body
    content_status status
    uuid author_id FK
    timestamptz created_at
    timestamptz updated_at
  }

  llm_jobs {
    uuid id PK
    llm_job_type type
    llm_job_status status
    uuid content_id FK
    uuid requested_by_id FK
    varchar prompt_version
    jsonb payload
    text result_text
    jsonb error
    int attempts
    varchar trace_id
    timestamptz created_at
    timestamptz updated_at
  }

  email_verification_tokens {
    uuid id PK
    uuid user_id FK
    char token_hash
    timestamptz expires_at
    timestamptz used_at
    timestamptz created_at
  }

  password_reset_tokens {
    uuid id PK
    uuid user_id FK
    char token_hash
    timestamptz expires_at
    timestamptz used_at
    timestamptz created_at
  }
```

### 5.2 테이블/컬럼 정의 (요약)

#### 5.2.1 `users`
- 로그인 아이디: `user_id` (unique)  
- 이메일: `email` (unique 권장; 인증/복구 채널)  
- 상태: `is_email_verified`, `is_active`  
- 권한: `role` (`ADMIN` | `EDITOR`)

#### 5.2.2 `contents`
- 글 본문/상태: `title`, `body`, `status(DRAFT/PUBLISHED)`  
- 작성자: `author_id` (FK → users.id)  
- 인덱스: `(author_id, updated_at)` 권장(내 글 목록)

#### 5.2.3 `llm_jobs`
- POC 타입: `type=DRAFT`  
- 상태: `PENDING/PROCESSING/SUCCEEDED/FAILED`  
- 연관: `content_id`(nullable), `requested_by_id`(FK)  
- 재현성: `prompt_version`(컬럼으로 고정) + `payload`(옵션/모델 힌트 JSON)  
- 결과/에러: `result_text`, `error(jsonb)`  
- 운영: `attempts`, `trace_id`

#### 5.2.4 `email_verification_tokens`, `password_reset_tokens`
- 원문 토큰 저장 금지 → `token_hash`만 저장(예: sha256 hex 64자)  
- 1회성 토큰: `used_at`로 사용 여부 체크  
- 만료: `expires_at`로 TTL 관리

### 5.3 Prisma 스키마 예시 (`schema.prisma`)
> 아래 스키마는 “개념+권장 인덱스”를 포함한 예시다. 실제 프로젝트 컨벤션에 맞게 `@map`, `@@map`은 조정 가능.

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  ADMIN
  EDITOR
}

enum ContentStatus {
  DRAFT
  PUBLISHED
}

enum LlmJobType {
  DRAFT
  // SUMMARY
  // EXTRACT
}

enum LlmJobStatus {
  PENDING
  PROCESSING
  SUCCEEDED
  FAILED
}

model User {
  id              String   @id @default(uuid()) @db.Uuid
  userId          String   @unique @map("user_id") @db.VarChar(32)
  email           String   @unique @db.VarChar(255)
  passwordHash    String   @map("password_hash")
  role            UserRole @default(EDITOR)
  isEmailVerified Boolean  @default(false) @map("is_email_verified")
  isActive        Boolean  @default(true)  @map("is_active")
  lastLoginAt     DateTime? @map("last_login_at") @db.Timestamptz(6)

  createdAt       DateTime @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt       DateTime @updatedAt      @map("updated_at") @db.Timestamptz(6)

  contents        Content[]
  llmJobs         LlmJob[] @relation("RequestedJobs")

  emailTokens     EmailVerificationToken[]
  resetTokens     PasswordResetToken[]

  @@map("users")
  @@index([role])
  @@index([isActive])
}

model Content {
  id        String        @id @default(uuid()) @db.Uuid
  title     String        @db.VarChar(200)
  body      String        @db.Text
  status    ContentStatus @default(DRAFT)

  authorId  String        @map("author_id") @db.Uuid
  author    User          @relation(fields: [authorId], references: [id], onDelete: Restrict)

  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt DateTime @updatedAt      @map("updated_at") @db.Timestamptz(6)

  llmJobs   LlmJob[]

  @@map("contents")
  @@index([authorId, updatedAt])
  @@index([status, updatedAt])
}

model LlmJob {
  id            String       @id @default(uuid()) @db.Uuid
  type          LlmJobType
  status        LlmJobStatus @default(PENDING)

  contentId     String?      @map("content_id") @db.Uuid
  content       Content?     @relation(fields: [contentId], references: [id], onDelete: SetNull)

  requestedById String       @map("requested_by_id") @db.Uuid
  requestedBy   User         @relation("RequestedJobs", fields: [requestedById], references: [id], onDelete: Restrict)

  promptVersion String       @map("prompt_version") @db.VarChar(64)
  payload       Json         @default("{}") @db.JsonB

  resultText    String?      @map("result_text") @db.Text
  error         Json?        @db.JsonB

  attempts      Int          @default(0)
  traceId       String       @map("trace_id") @db.VarChar(64)

  createdAt     DateTime     @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt     DateTime     @updatedAt      @map("updated_at") @db.Timestamptz(6)

  @@map("llm_jobs")
  @@index([requestedById, createdAt])
  @@index([status, createdAt])
  @@index([contentId])
  @@index([type, promptVersion])
}

model EmailVerificationToken {
  id        String   @id @default(uuid()) @db.Uuid
  userId    String   @map("user_id") @db.Uuid
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  tokenHash String   @map("token_hash") @db.Char(64)
  expiresAt DateTime @map("expires_at") @db.Timestamptz(6)
  usedAt    DateTime? @map("used_at") @db.Timestamptz(6)

  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(6)

  @@map("email_verification_tokens")
  @@index([userId, expiresAt])
  @@index([tokenHash])
}

model PasswordResetToken {
  id        String   @id @default(uuid()) @db.Uuid
  userId    String   @map("user_id") @db.Uuid
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  tokenHash String   @map("token_hash") @db.Char(64)
  expiresAt DateTime @map("expires_at") @db.Timestamptz(6)
  usedAt    DateTime? @map("used_at") @db.Timestamptz(6)

  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(6)

  @@map("password_reset_tokens")
  @@index([userId, expiresAt])
  @@index([tokenHash])
}
```

### 5.4 PostgreSQL DDL 예시 (부록)
> Prisma를 쓰면 직접 DDL을 자주 만지지 않지만, 운영/검증을 위해 참고용으로 포함한다.

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

DO $$ BEGIN
  CREATE TYPE user_role AS ENUM ('ADMIN', 'EDITOR');
EXCEPTION WHEN duplicate_object THEN null; END $$;

DO $$ BEGIN
  CREATE TYPE content_status AS ENUM ('DRAFT', 'PUBLISHED');
EXCEPTION WHEN duplicate_object THEN null; END $$;

DO $$ BEGIN
  CREATE TYPE llm_job_type AS ENUM ('DRAFT');
EXCEPTION WHEN duplicate_object THEN null; END $$;

DO $$ BEGIN
  CREATE TYPE llm_job_status AS ENUM ('PENDING', 'PROCESSING', 'SUCCEEDED', 'FAILED');
EXCEPTION WHEN duplicate_object THEN null; END $$;

CREATE TABLE IF NOT EXISTS users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id varchar(32) NOT NULL UNIQUE,
  email varchar(255) NOT NULL UNIQUE,
  password_hash text NOT NULL,
  role user_role NOT NULL DEFAULT 'EDITOR',
  is_email_verified boolean NOT NULL DEFAULT false,
  is_active boolean NOT NULL DEFAULT true,
  last_login_at timestamptz NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS contents (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  title varchar(200) NOT NULL,
  body text NOT NULL,
  status content_status NOT NULL DEFAULT 'DRAFT',
  author_id uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS llm_jobs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  type llm_job_type NOT NULL,
  status llm_job_status NOT NULL DEFAULT 'PENDING',
  content_id uuid NULL REFERENCES contents(id) ON DELETE SET NULL,
  requested_by_id uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  prompt_version varchar(64) NOT NULL,
  payload jsonb NOT NULL DEFAULT '{}'::jsonb,
  result_text text NULL,
  error jsonb NULL,
  attempts int NOT NULL DEFAULT 0 CHECK (attempts >= 0),
  trace_id varchar(64) NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS email_verification_tokens (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash char(64) NOT NULL,
  expires_at timestamptz NOT NULL,
  used_at timestamptz NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS password_reset_tokens (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash char(64) NOT NULL,
  expires_at timestamptz NOT NULL,
  used_at timestamptz NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_contents_author_updated ON contents(author_id, updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_llm_jobs_status_created ON llm_jobs(status, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_llm_jobs_requested_created ON llm_jobs(requested_by_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_evt_user_expires ON email_verification_tokens(user_id, expires_at);
CREATE INDEX IF NOT EXISTS idx_prt_user_expires ON password_reset_tokens(user_id, expires_at);
```


---

# 6. API 설계(요약)

### 6.1 Auth
- `POST /auth/register` : userId/email/password 가입 + verify 메일 발송
- `GET  /auth/verify-email?token=...` : 이메일 인증 완료
- `POST /auth/login` : userId/password 로그인 (email 미인증이면 차단)
- `GET  /auth/me` : 내 정보 조회
- `POST /auth/password/forgot` : email 입력 → 리셋 링크 발송(존재 여부 숨김)
- `POST /auth/password/reset` : token + newPassword

### 6.2 Content
- `POST /contents` : 글 생성( authorId = me )
- `GET  /contents?mine=true` : 내 글 목록(권장)
- `GET  /contents/:id` : 글 조회(권장: EDITOR는 본인 것만)
- `PATCH /contents/:id` : 글 수정(Ownership)
- `DELETE /contents/:id` : 글 삭제(Ownership)

### 6.3 LLM Jobs
- `POST /llm/jobs` : LLMJob 생성(PENDING) 후 jobId 반환 + 백그라운드 실행 enqueue
- `GET  /llm/jobs/:id` : 상태/결과 조회(ADMIN 전체, EDITOR 본인 요청만)

---

## 7. 핵심 구현 원칙(POC)

### 7.1 `LLMProvider` 추상화(필수)
- 목적: OpenAI로 시작하되, 추후 Gemini/Claude/Bedrock 등 교체·확장 대비
- 최소 계약: `generateText(request) -> response`
- 에러 표준화: `RATE_LIMIT`, `TIMEOUT`, `UPSTREAM_5XX`, `BAD_REQUEST`, `UNKNOWN` 등

### 7.2 `JobRunnerService.run(jobId)` 단일 진입점(필수)
- 목적: 지금은 in-memory 실행, 나중에 큐/워커로 넘어가도 실행 로직 유지
- 중복 실행 방지: DB 상태 전이(PENDING→PROCESSING)를 조건부 업데이트로 처리

### 7.3 In-memory 실행 큐(POC)
- 동시성 `1~2` 제한
- 서버 재시작 시 `PROCESSING` 정체 job recovery(간단 규칙) 고려

### 7.4 보안 최소
- 비밀번호 평문 저장 금지(해시)
- `/auth/password/forgot`는 존재 여부를 응답으로 노출하지 않기
- 토큰(verify/reset)은 원문 저장 금지(해시 저장)

---

## 8. 오픈 이슈 / 남은 설계사항(TO DO List)

> 아래 항목은 **문서화/결정/구현이 남아있는 설계사항**이며, 구현 순서(우선순위)를 함께 제안한다.

### P0 (즉시 결정/구현 필요)
- [ ] **`userId` 정책 확정**: 길이/허용문자/대소문자/금칙어 목록(예: admin, root, system)
- [ ] **JWT 정책 확정**: 만료시간, 서명키 관리, (POC) Bearer vs (MVP) HttpOnly Cookie 전환 계획
- [ ] **콘텐츠 접근 정책 확정**: EDITOR의 `GET /contents/:id`도 “본인만”으로 제한할지 여부
- [ ] **LLMJob 타입 P0 확정**: 현재는 `DRAFT`로 합의(추가 타입 SUMMARY/EXTRACT는 차기)
- [ ] **Prompt 설계(draft_v1)**: 입력(제목/본문/옵션) → 출력 구조(섹션/톤/길이) 확정
- [ ] **에러 코드 체계 확정**: 프론트 처리 가능한 공통 에러 코드 목록 정의

### P1 (POC 완성도/운영 안정)
- [ ] **메일 발송 방식 결정**: SMTP/SendGrid 등 vs POC 콘솔 출력/샌드박스
- [ ] **토큰 만료/재발급 규칙**: verify/reset token TTL, 재발급 제한(스팸 방지)
- [ ] **로그/트레이싱 포맷 확정**: traceId, jobId, userId 포함 구조화 로그(JSON 로그 여부)
- [ ] **JobRunner recovery 규칙**: 오래된 PROCESSING job을 PENDING으로 되돌릴지 FAILED 처리할지
- [ ] **간단 rate limit**: 로그인/비번찾기 엔드포인트에 대한 최소 제한(DoS/브루트포스 방지)

### P2 (차기 확장 대비)
- [ ] **QueuePort 인터페이스 정의**: BullMQ로 갈아끼울 포트/어댑터 구조 확정
- [ ] **Worker 분리 전환 계획**: llm-worker 앱 분리 시 변경 파일/배포 전략 문서화
- [ ] **LLM 비용/사용량 기록**: usage(토큰) 저장 스키마/정책(개인정보/로그 정책 포함)
- [ ] **검색/리트리벌 전략**: “웹에서 확인 후 글 생성” 요구가 생길 때 Search 단계 분리 여부 결정

---

## 9. 마일스톤(권장)

### M0: 스키마/인증 기반
- User/Token/Content/LLMJob 스키마 + 마이그레이션
- Auth: register/verify/login/me/forgot/reset

### M1: 콘텐츠 CRUD + 소유권
- Content CRUD + Ownership Guard
- 기본 목록/상세/수정/삭제 정상 동작

### M2: LLM POC(초안 생성)
- LLMProvider(OpenAI) + PromptRegistry(draft_v1)
- LLMJob 생성/폴링 + In-memory JobRunner 처리
- 결과를 글 편집 화면에서 붙여넣기 가능

### M3: 운영 최소 강화
- traceId/attempts/error 기록
- recovery(정체 job 처리) 1차 적용
- 간단 rate limit/로그 포맷 확정

---

## 10. 리스크 및 대응

- **LLM 호출 지연/실패**: Job 기반 상태 관리 + 재시도(POC 최소) + 실패 로그
- **서버 재시작 시 진행중 작업 유실**: recovery 규칙 도입(정체 job 재처리)
- **보안 리스크(비번/토큰/계정)**: 해시 저장, forgot 응답 은닉, tokenHash 저장, 최소 rate limit
- **벤더 락인**: `LLMProvider` 추상화로 완화

---

## 11. 부록: 환경 변수(예시)
- `DATABASE_URL`
- `JWT_SECRET`
- `JWT_EXPIRES_IN` (예: `1h`)
- `APP_BASE_URL` (이메일 링크 생성용)
- `OPENAI_API_KEY`
- `OPENAI_MODEL_DEFAULT`
- `MAIL_PROVIDER` / `SMTP_URL` (POC는 콘솔 출력 가능)

---
