# CLAUDE.md — Academic Track Engine (ATE)

> **Read this entire file before writing a single line of production code.**
> Every architectural decision here was made deliberately. Deviations require
> explicit justification and must be documented before implementation.

---

## 0. Before You Start — Ask First

If any of the following are unclear at the start of a session, **ask before building**:

1. Which **phase** of the build sequence are we working on today? (See Section 11)
2. Which **specific feature or route** is in scope for this session?
3. Is there an existing file or component I should modify, or is this net-new?
4. Is this for **local dev** or being pushed to production on Vercel?
5. Has the Supabase migration for the relevant tables already been applied?
6. Are we streaming a Claude response, returning JSON, or doing a background task?
7. For any AI agent route — which Claude model should this use? (Sonnet vs Haiku — see Section 6.2)
8. If adding a new table or column — has the RLS policy been written for it?
9. For anything touching WhatsApp — is the webhook already registered with Meta?
10. Is offline support required for this feature? (Check Section 7 offline scope)

**Never assume. If the task is ambiguous, stop and ask.**

---

## 1. What ATE Is

**Academic Track Engine (ATE)** is a mobile-first Progressive Web App built for
Ugandan secondary school teachers, students, and school heads. It is grounded in
the NCDC O-Level curriculum for Biology, Physics, and Chemistry (Senior 1–4) and
aligned to Uganda's Competency-Based Curriculum (CBC) and UNEB assessment framework.

### Three User Roles

| Role | What they do in ATE |
|------|---------------------|
| **Teacher** | Plans lessons, tracks syllabus pace, generates assessments, runs check-ins |
| **Student** | Uses Socratic guide, exam coach, accesses shared resources |
| **School Head** | Monitors curriculum coverage, teacher activity, and cross-stream alerts |

### Core Concepts You Must Understand

- **Curriculum Graph**: A directed graph stored in PostgreSQL where nodes are NCDC topics and edges are prerequisite dependencies. This is the data backbone of the entire product.
- **Gateway Topic**: A topic with `gateway_score >= 3` — many future topics depend on it. Always flag these in UI with an orange badge.
- **Class Curriculum State**: The live record of where a class is in the syllabus. Powers pace calculations, next-topic resolution, and push notifications.
- **Check-in**: A 3-second post-lesson sentiment input: `smooth | mixed | struggled | skipped`. Drives the Pedagogical Advisor and Syllabus Accelerator.
- **Pace Status**: Calculated by `pg_cron` daily. Can be `on_track | behind | ahead`. Drives alerts and the Syllabus Accelerator.
- **AoI (Activity of Integration)**: A CBC-mandated end-of-topic scenario-based assessment. Auto-triggered when a teacher marks a topic complete.
- **Student Signal**: Triggered when 5+ students from the same class search for the same topic within 48 hours. Fires as an alert to the teacher.
- **Achievement Level**: CBC grading scale — A (Exceptional), B (Proficient), C (Satisfactory), D (Basic), E (Below Expectations). Used throughout the grade book and assessment generator.

---

## 2. Architecture

### Pattern
ATE is a **monolithic full-stack Next.js 15 app** using the App Router. This is a
deliberate solo-developer choice. Do not propose microservices, separate Express
servers, or alternative backend frameworks. The monolith is the architecture.

### Three-Tier Structure
```
Presentation  → Next.js 15 App Router + React Server Components (PWA via Vercel)
Application   → Next.js API Routes (Edge Runtime for lightweight; Node.js for AI)
Data          → Supabase PostgreSQL with RLS + Realtime + Storage + Edge Functions
```

### Request Flow (reference for every feature you build)
1. Teacher opens ATE PWA → Service Worker serves cached assets
2. Auth hit → Supabase Auth → JWT stored in `httpOnly` cookie via Next.js middleware
3. Teacher action → hits `/api/*` route
4. API Route validates session via `supabase.auth.getUser()` → fetches curriculum context from DB → constructs Claude prompt with injected NCDC data → calls Anthropic API
5. Claude response streamed back via Vercel AI SDK
6. Generated content saved to PostgreSQL
7. WhatsApp notification triggered via Supabase Edge Function

### Deployment
| Component | Platform | Notes |
|-----------|----------|-------|
| Frontend (PWA) | Vercel Edge Network | Auto-region |
| Backend (API Routes) | Vercel | Edge Runtime (stateless); Node.js (AI routes) |
| Database | Supabase | AWS `ap-southeast-1` (Singapore) |
| Auth | Supabase Auth | JWT 6hr access / 7-day refresh |
| File Storage | Supabase Storage | PDFs, DOCXs, uploaded resources |
| Edge Functions | Supabase (Deno) | WhatsApp dispatch, pg_cron triggers |
| Scheduled Jobs | pg_cron | Analytics, pace recalc, morning briefs |

---

## 3. Technology Stack

### Frontend
| Package | Version | Role |
|---------|---------|------|
| Next.js | 15 (App Router) | Full-stack framework |
| TypeScript | 5.x strict | Type safety — strict mode, no exceptions |
| Tailwind CSS | 3.x | Styling |
| shadcn/ui | Latest | Component library (owned code, not a dependency) |
| Framer Motion | 11.x | Check-in micro-interactions, onboarding transitions |
| Vercel AI SDK | 3.x | Claude streaming in Next.js |
| Serwist | Latest | Service Worker / PWA / offline caching |
| Zustand | 4.x | Client state (UI state, offline queue, draft plans) |
| React Hook Form + Zod | Latest | Forms and validation |

### Backend
| Package | Version | Role |
|---------|---------|------|
| Supabase JS Client | 2.x | DB + auth, type-safe queries |
| Anthropic SDK | Latest | `@anthropic-ai/sdk` — handles retries and streaming |
| docx (npm) | 9.x | DOCX generation for lesson plans, RoW, grade book |
| pdf-lib | 1.x | PDF generation for lesson plans, assessments |
| Zod | 3.x | API route input validation — every route, no exceptions |

### Database
- **PostgreSQL 15** via Supabase
- **RLS enabled on every table** — non-negotiable
- **Supabase Realtime** — head teacher dashboard live updates
- **Supabase Storage** — all file exports

### AI & External APIs
| Service | Endpoint/Model | Role |
|---------|---------------|------|
| Anthropic | `claude-sonnet-4-5` | Lesson plans, AoI, assessments, pedagogical advisor, syllabus accelerator |
| Anthropic | `claude-haiku-4-5` | Copilot chat, resource ranking |
| YouTube Data API v3 | Search + Videos | Resource Curator — real video links only |
| Google Custom Search API | JSON API | Resource Curator — real web links only |
| WhatsApp Cloud API | v18.0 Messages | Push notifications, check-in Quick Reply |

### DevOps
- **Vercel** — hosting, CI/CD, preview deploys on every push
- **GitHub** — version control, main branch protected, feature branches per epic
- **Supabase CLI** — local DB dev, migrations, type generation
- **Prettier + ESLint** — enforced pre-commit via Husky
- **Vitest** — unit tests for API logic, curriculum calculations, prompt builders
- **Sentry** — production error monitoring

---

## 4. File Structure

```
src/
  app/                          # Next.js App Router
    (auth)/                     # Auth route group
    (dashboard)/                # Teacher dashboard
    (student)/                  # Student interface
    (head)/                     # Head teacher interface
    api/
      agents/                   # All Claude agent routes
        lesson-plan/
        assessment/
        aoi/
        pedagogical-advisor/
        syllabus-accelerator/
        chat/
        rank-resources/
        socratic/
      auth/                     # signup, verify-school-code, onboarding
      checkin/                  # submit, whatsapp-webhook, pending
      curriculum/               # topics, topic/:id, complete-topic, compass
      export/                   # lesson-plan, assessment, record-of-work, grade-book
      gradebook/                # record, summary
      head/                     # curriculum-coverage, teacher-activity, lesson-log, cross-stream-alerts, aoi-summary
      resources/                # search, save, share, school-hub
  components/
    ui/                         # shadcn/ui components
    ate/                        # ATE-specific components
  lib/
    supabase/                   # Supabase client instances (server + client)
    claude/
      prompts/                  # All prompt builders as typed functions
    exports/                    # PDF and DOCX builder functions
    whatsapp/                   # WhatsApp API helpers
    curriculum/                 # Curriculum Graph utilities
  types/
    database.ts                 # Auto-generated from Supabase schema
    ate.ts                      # Application-level types
supabase/
  migrations/                   # All schema migrations
  functions/                    # Edge Functions (WhatsApp dispatch, cron triggers)
  config.toml
```

---

## 5. Database Schema

All tables use RLS. Every `school_id` is enforced at the database level — not just the application layer. Do not bypass this with service role keys except in admin-only seeding scripts.

### Identity & Access Domain
- **`schools`** — `id, name, code (UNIQUE), location, term_start_date, term_end_date, created_at`
- **`users`** — `id (FK→auth.users), school_id, full_name, role (teacher|student|head), whatsapp_number, created_at`
- **`classes`** — `id, school_id, name, year_group (1-4), academic_year`
- **`teacher_classes`** — `id, teacher_id, class_id, subject_id` — UNIQUE on `(teacher_id, class_id, subject_id)`
- **`student_classes`** — PK on `(student_id, class_id)`

### Curriculum Graph Domain
- **`subjects`** — `id, name (Biology/Physics/Chemistry), code (BIO/PHY/CHE)`
- **`topics`** — `id, subject_id, ncdc_id (UNIQUE), name, year_group, term, parent_topic_id, periods, competency, learning_outcomes (text[]), gateway_score (0-5), created_at`
- **`topic_dependencies`** — `topic_id, requires_topic_id, confidence (explicit|inferred)` — PK on `(topic_id, requires_topic_id)`

### Classroom State Domain
- **`class_curriculum_state`** — `id, class_id, subject_id, current_topic_id, term_end_date, periods_per_week (default 4), pace_status (on_track|behind|ahead), periods_behind, updated_at` — UNIQUE on `(class_id, subject_id)`
- **`topic_completions`** — `id, class_id, topic_id, teacher_id, completed_at` — UNIQUE on `(class_id, topic_id)`
- **`lesson_checkins`** — `id, class_id, topic_id, teacher_id, sentiment (smooth|mixed|struggled|skipped), notes, source (app|whatsapp), created_at`

### Generated Content Domain
- **`lesson_plans`** — `id, teacher_id, topic_id, class_id, content (jsonb), duration_periods, focus_area (introduction|deep_dive|revision|assessment), context_note, is_shared (bool), pdf_url, docx_url, created_at`
- **`assessments`** — `id, teacher_id, topic_id, class_id, title, questions (jsonb array: {question, level, marks, model_answer, question_type}), is_shared, pdf_url, created_at`
- **`aoi_tasks`** — `id, teacher_id, topic_id, class_id, scenario, competency_assessed, achievement_level_target (A|B|C|D|E), mark_scheme (jsonb), sent_to_students (bool), created_at`
- **`resources`** — `id, teacher_id, topic_id, title, url, resource_type (video|website|document|flashcard|image), rating (1-5), is_shared, created_at`

### Assessment Records Domain
- **`grade_book_entries`** — `id, teacher_id, class_id, aoi_task_id, student_name (text, no student_id linkage — privacy), score, max_score, achievement_level (auto-computed), term, recorded_at`
- **`student_queries`** — `id, class_id (no student_id — anonymous), query_text, detected_topic_id, created_at`
- **`push_notifications`** — `id, user_id, channel (whatsapp|app), type (morning_brief|student_signal|pace_alert|pedagogical_tip|aoi_reminder), message, whatsapp_message_id, sent_at, delivered, created_at`

### pg_cron Scheduled Functions
| Function | Schedule | Purpose |
|----------|----------|---------|
| `recalculate_pace()` | Daily 5:00 AM EAT | Updates `pace_status` + `periods_behind` per class |
| `aggregate_student_signals()` | Every 6 hours | Groups `student_queries` by class+topic in 48h window; inserts notification if count ≥ 5 |
| `dispatch_morning_briefs()` | Daily 6:30 AM EAT | Generates per-teacher morning brief; inserts `push_notifications` for WhatsApp dispatch |
| `compute_gateway_alerts()` | Daily 5:05 AM EAT | Checks upcoming gateway topics within 5 periods; inserts gateway alerts |

---

## 6. API Routes Reference

Every API route must:
1. Validate the session using `supabase.auth.getUser()` (except the WhatsApp webhook)
2. Validate the request body with a Zod schema
3. Return `{ data, error }` shaped responses
4. Never log or expose API keys

### Auth Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/auth/signup` | POST | Create Supabase Auth user + insert `users` record |
| `/api/auth/verify-school-code` | POST | Validate school code, return `school_id` |
| `/api/auth/onboarding` | POST | Save subject, class, topic pin, term end date. Seed `class_curriculum_state` |

### Curriculum Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/curriculum/topics` | GET | Topic list by `subject_id` + `year_group` |
| `/api/curriculum/topic/:id` | GET | Full topic detail with outcomes, competency, `gateway_score`, prerequisites |
| `/api/curriculum/complete-topic` | POST | Mark topic done. Write `topic_completions`. Trigger pace recalc + AoI reminder |
| `/api/curriculum/compass` | GET | Full term view: completed, current (with "NOW"), upcoming with estimated dates |

### AI Agent Routes
| Route | Method | Model | Description |
|-------|--------|-------|-------------|
| `/api/agents/lesson-plan` | POST | `claude-sonnet-4-5` | Streaming. Saves to `lesson_plans` on completion |
| `/api/agents/assessment` | POST | `claude-sonnet-4-5` | Structured JSON with Achievement Level tags |
| `/api/agents/aoi` | POST | `claude-sonnet-4-5` | AoI scenario + mark scheme |
| `/api/agents/pedagogical-advisor` | POST | `claude-sonnet-4-5` | 3 alternative teaching approaches |
| `/api/agents/syllabus-accelerator` | POST | `claude-sonnet-4-5` | Catch-up plan for behind-pace classes |
| `/api/agents/chat` | POST | `claude-haiku-4-5` | Streaming. Context-injected copilot chat |
| `/api/agents/rank-resources` | POST | `claude-haiku-4-5` | Rank YouTube + Google results by NCDC alignment |
| `/api/agents/socratic` | POST | `claude-sonnet-4-5` | Knowledge Map for student queries |

### Resource Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/resources/search` | POST | YouTube Data API + Google CSE → pass to rank-resources |
| `/api/resources/save` | POST | Save resource to `resources` table |
| `/api/resources/share` | POST | Set `is_shared = true` |
| `/api/resources/school-hub` | GET | All shared resources for a school by subject + year_group |

### Check-in Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/checkin/submit` | POST | Write `lesson_checkins`. If struggled → Pedagogical Advisor. If skipped → Syllabus Accelerator |
| `/api/checkin/whatsapp-webhook` | POST | No Supabase auth — validated by `X-Hub-Signature-256`. Parse Quick Reply → call `/submit` |
| `/api/checkin/pending` | GET | Uncompleted check-ins for the previous teaching day |

### Export Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/export/lesson-plan/:id` | GET | Generate PDF or DOCX from saved plan |
| `/api/export/assessment/:id` | GET | Generate PDF — question paper + mark scheme |
| `/api/export/record-of-work` | GET | Full term RoW as DOCX |
| `/api/export/grade-book` | GET | Grade book as DOCX for UNEB records |

### Grade Book Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/gradebook/record` | POST | Record student AoI score. Auto-compute Achievement Level |
| `/api/gradebook/summary` | GET | Class-subject-term summary |

### Head Teacher Routes
| Route | Method | Description |
|-------|--------|-------------|
| `/api/head/curriculum-coverage` | GET | All teachers + classes + `pace_status` + % coverage |
| `/api/head/teacher-activity` | GET | Plans, check-ins, AoIs per teacher for current term |
| `/api/head/lesson-log` | GET | Chronological topic completion log across all teachers |
| `/api/head/cross-stream-alerts` | GET | Topics where 2+ streams reported `struggled` in 72h |
| `/api/head/aoi-summary` | GET | Class-level achievement averages per topic |

---

## 7. AI Architecture

### 7.1 Four-Layer Prompt Structure

Every Claude call follows this structure. Never skip a layer. Never put prompt strings inline in API routes — build them in `/lib/claude/prompts/` as typed functions.

```
1. System Prompt
   → Claude's role + NCDC curriculum context + output format requirements
   → Hard constraint: no content outside Ugandan O-Level curriculum

2. Curriculum Injection (fetched fresh from PostgreSQL, never from Claude training data)
   → topic.learning_outcomes
   → topic.competency
   → NCDC suggested activities
   → Achievement Level descriptors for A–E

3. Classroom Context Injection
   → Teacher's class level
   → Recent check-in sentiments
   → Teacher's optional context_note

4. User Instruction
   → Specific task with output format spec (JSON schema or markdown structure)
```

### 7.2 Model Selection — Non-Negotiable

| Feature | Model | Reason |
|---------|-------|--------|
| Lesson Plan Generator | `claude-sonnet-4-5` | Complex structured output, quality critical |
| Assessment Generator | `claude-sonnet-4-5` | Achievement Level tagging needs deep reasoning |
| AoI Generator | `claude-sonnet-4-5` | Graded UNEB artefact — quality must be high |
| Pedagogical Advisor | `claude-sonnet-4-5` | Nuanced teaching methodology reasoning |
| Syllabus Accelerator | `claude-sonnet-4-5` | Curriculum dependency reasoning across topics |
| Copilot Chat | `claude-haiku-4-5` | Real-time streaming — latency critical |
| Resource Ranking | `claude-haiku-4-5` | Simple classification, speed matters |

### 7.3 Resource Curator — Critical Rule

The Resource Curator uses a two-step pipeline. **Claude never generates URLs.**

```
Step 1 — Retrieve (parallel):
  YouTube Data API: search endpoint, educationLevel filter, maxResults=10
  Google Custom Search API: education domains only, num=5

Step 2 — Rank:
  Pass results (titles, descriptions, URLs, view counts) + topic NCDC outcomes
  to claude-haiku-4-5
  Returns ranked JSON array with curriculum_alignment_score (0-100) + reason per resource

Step 3 — Return:
  Top 5 results to client
  Every URL traces back to a documented API response — not Claude
```

### 7.4 WhatsApp Check-in Flow

```
4:00 PM → Supabase Edge Function → dispatch interactive WhatsApp message to teacher
  Message: 4 Quick Reply buttons: Smooth | Mixed | Struggled | Skipped

Teacher taps once →
  WhatsApp Cloud API → POST /api/checkin/whatsapp-webhook
  Validate X-Hub-Signature-256
  Parse button response
  Identify teacher by whatsapp_number
  Resolve current topic from class_curriculum_state
  Call /api/checkin/submit internally

If 'struggled':
  Pedagogical Advisor fires
  Second WhatsApp message with 3 teaching alternatives → within 30 seconds
```

---

## 8. PWA & Offline

### Caching Strategy (Serwist/Workbox)
| Resource Type | Strategy | Duration |
|--------------|----------|----------|
| App shell (HTML/CSS/JS) | Cache First | 30 days |
| Curriculum Graph data | Cache First + network fallback | 7 days |
| Saved lesson plans | Cache First | Indefinite |
| Formula reference | Cache First | 30 days |
| API responses (dynamic) | Network First | 5 min (stale-while-revalidate) |
| Images/thumbnails | Cache First | 7 days |
| Check-in submissions (offline) | Background Sync | Until sync |

### Offline Read Access (Available)
- Saved lesson plans
- Curriculum compass
- Saved resources
- Formula reference
- Grade book view

### Offline Write Access (Queued via IndexedDB)
- Check-ins
- Topic completions

### NOT Available Offline (Communicate Clearly in UI)
- Lesson plan generation
- Assessment generation
- Copilot chat
- Resource Curator

### Background Sync Queue
```
Check-in without internet →
  Serialise to IndexedDB via idb-keyval
  Register Background Sync tag: 'checkin-sync'
  On reconnect → Service Worker fires 'sync' event
  Send queued check-ins to /api/checkin/submit in timestamp order
  On success → remove from IndexedDB
```

### PWA Config
- `manifest.json`: `display: standalone`, `theme_color: #1B4332` (ATE green), icons at 192×192 and 512×512
- Install prompt shown during onboarding for first-time users

---

## 9. WhatsApp Integration

### Message Types
| Type | Used For | API Payload |
|------|----------|-------------|
| Text | Morning brief, pace alerts, pedagogical tips | `text` object |
| Interactive (button) | 3-second check-in | `interactive` type: `button` (max 3 buttons; Skipped sent as 4th via list) |
| Interactive (list) | Onboarding topic selection (non-app fallback) | `interactive` type: `list` |
| Template | First contact with new teacher (opt-in required) | `template` with approved WABA template |

### Webhook Security
```typescript
const signature = req.headers['x-hub-signature-256'];
const hash = 'sha256=' + crypto.createHmac('sha256', process.env.WHATSAPP_APP_SECRET)
  .update(rawBody).digest('hex');
if (signature !== hash) return res.status(403).json({ error: 'Invalid signature' });
```

### Rate Limits
- Free tier: 1,000 unique users/day — fine for pilot (~10 teachers at Mount of Olives)
- Scale to Standard Access tier beyond 80 schools
- Opt-out: set `whatsapp_number = null` on `users` record

---

## 10. Security Rules — Never Violate

1. **RLS on every table, always.** School data isolation is enforced at the database layer, not just the application.
2. **No client-side AI keys.** `ANTHROPIC_API_KEY`, `WHATSAPP_ACCESS_TOKEN`, `YOUTUBE_API_KEY`, `GOOGLE_CSE_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY` — server-side only. Never `NEXT_PUBLIC_` prefix these.
3. **Every API route validates the session** with `supabase.auth.getUser()` before processing. Only exception: WhatsApp webhook (validated by `X-Hub-Signature-256`).
4. **`SUPABASE_SERVICE_ROLE_KEY` is used only in admin/seeding scripts.** Never in user-facing API routes.
5. **Claude never generates URLs.** All URLs come from YouTube Data API or Google Custom Search API responses.
6. **Student queries are anonymous.** `student_queries` table stores `class_id` only — no `student_id`. Never change this.
7. **Grade book privacy.** Head teachers see class-level averages only, not individual student scores.
8. **Tokens in httpOnly cookies.** JWT access tokens are never exposed to client-side JavaScript.

---

## 11. Build Sequence

Follow this phase order strictly. Do not build UI before the API it depends on exists.

| Phase | Timeline | Scope |
|-------|----------|-------|
| **Phase 0 — Project Setup** | Week 1 | Next.js 15 init, TypeScript strict, Tailwind, shadcn/ui, Supabase CLI, full schema migrations, type generation, Serwist PWA config, Vercel setup, seed Biology S1 Curriculum Graph |
| **Phase 1 — Foundation** | Weeks 2–3 | Auth + school code, onboarding (3-screen UI + `class_curriculum_state`), Curriculum Compass, topic completion (swipe-to-done), 3-second check-in, dashboard home screen |
| **Phase 2 — Core Teacher Tools** | Weeks 4–6 | Lesson Plan Generator (streaming), PDF + DOCX export, Assessment Generator, AoI Generator, Pedagogical Advisor, Syllabus Accelerator |
| **Phase 3 — WhatsApp Integration** | Week 7 | Webhook + signature verification, morning brief Edge Function, check-in interactive button dispatch, `pg_cron` Student Signal + gateway alerts |
| **Phase 4 — Resource Curator & Reference** | Week 8 | YouTube + Google CSE integration, resource ranking (haiku), resource library UI, Formula Reference (offline), Copilot Chat (streaming haiku) |
| **Phase 5 — Student Side** | Week 9 | Student auth, Socratic Research Guide (anonymous logging), Exam Technique Coach, School Resource Hub (student view) |
| **Phase 6 — Head Teacher Dashboard & Records** | Week 10 | Grade Book UI + scoring, Record of Work (DOCX), Grade Book export (DOCX), all `/api/head/*` routes, multi-stream sharing |
| **Phase 7 — Offline & Polish** | Week 11 | Background Sync for check-ins, offline UI states, seed Physics + Chemistry S1–S4, E2E testing, Sentry, pilot launch at Mount of Olives College |

---

## 12. Code Standards

### Naming
- Database columns + TypeScript types → `snake_case`
- React components → `PascalCase`
- Files → `kebab-case`

### API Routes
- All responses shaped as `{ data, error }`
- Streaming routes use Vercel AI SDK `StreamingTextResponse`
- Request bodies validated with Zod before any business logic runs
- Every route validates auth before processing anything

### Database Queries
- **All queries go through the Supabase typed client.** No raw SQL strings in API routes.
- Complex logic (pace calculations, dependency traversal) → Postgres functions, not application-layer loops.
- `WITH RECURSIVE` handles Curriculum Graph dependency traversal.

### Claude Prompts
- **All prompt builders live in `/lib/claude/prompts/`** as typed TypeScript functions.
- No prompt strings inline in API route files.
- Every prompt must include all four layers: system → curriculum injection → classroom context → user instruction.

### TypeScript
- Strict mode. No `any`. No `@ts-ignore` without an explanatory comment.
- Types auto-generated from Supabase schema live in `types/database.ts` — do not hand-write these.
- Application-level types live in `types/ate.ts`.

### Testing
- Unit tests (Vitest) for all API route logic, Curriculum Graph calculations, and prompt builders.
- Test before marking any phase complete.

---

## 13. Environment Variables

| Variable | Required | Used In |
|----------|----------|---------|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Client + Server |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Client-side only (safe) |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-side admin only |
| `ANTHROPIC_API_KEY` | Yes | All `/api/agents/*` routes |
| `YOUTUBE_API_KEY` | Yes | `/api/resources/search` |
| `GOOGLE_CSE_API_KEY` | Yes | `/api/resources/search` |
| `GOOGLE_CSE_CX` | Yes | Custom Search Engine ID |
| `WHATSAPP_ACCESS_TOKEN` | Yes | All WhatsApp Edge Functions |
| `WHATSAPP_PHONE_NUMBER_ID` | Yes | WhatsApp message sending |
| `WHATSAPP_APP_SECRET` | Yes | Webhook signature verification |
| `WHATSAPP_WEBHOOK_VERIFY_TOKEN` | Yes | Initial webhook registration |
| `NEXT_PUBLIC_APP_URL` | Yes | PWA manifest, redirect URLs |
| `SENTRY_DSN` | Production | Error monitoring |

---

## 14. File Export Storage Paths

| File Type | Supabase Storage Path | Access |
|-----------|----------------------|--------|
| Lesson plan PDF | `exports/{school_id}/{teacher_id}/lesson_plans/{id}.pdf` | Private — signed URL |
| Lesson plan DOCX | `exports/{school_id}/{teacher_id}/lesson_plans/{id}.docx` | Private — signed URL |
| Assessment PDF | `exports/{school_id}/{teacher_id}/assessments/{id}.pdf` | Private |
| Record of Work DOCX | `exports/{school_id}/{teacher_id}/record_of_work/{term}.docx` | Private |
| Grade Book DOCX | `exports/{school_id}/{teacher_id}/grade_book/{term}.docx` | Private |
| Shared resources | `school_hub/{school_id}/{resource_id}` | Public within school via RLS |

---

## 15. Glossary

| Term | Definition |
|------|-----------|
| ATE | Academic Track Engine |
| CBC | Competency-Based Curriculum — Uganda's O-Level curriculum framework |
| NCDC | National Curriculum Development Centre — source of all syllabus content |
| UNEB | Uganda National Examinations Board |
| Achievement Level | A (Exceptional), B (Proficient), C (Satisfactory), D (Basic), E (Below Expectations) |
| AoI | Activity of Integration — CBC-mandated end-of-topic scenario-based assessment |
| Curriculum Graph | PostgreSQL representation of NCDC syllabus as a directed graph |
| Gateway Topic | `gateway_score >= 3` — many future topics depend on this topic |
| Class Curriculum State | Live record of where a class is in the syllabus |
| Check-in | 3-second post-lesson sentiment: Smooth / Mixed / Struggled / Skipped |
| Pace Status | `on_track / behind / ahead` — recalculated daily by pg_cron |
| Student Signal | Alert when 5+ students from one class search the same topic in 48h |
| PWA | Progressive Web App — web app with offline capability and install |
| RLS | Row Level Security — Supabase/PostgreSQL per-school data isolation |
| Edge Function | Supabase serverless function (Deno) for async tasks |
| pg_cron | Supabase extension for scheduled Postgres jobs |
| EAT | East Africa Time (UTC+3) — all scheduled jobs use this timezone |

---

## 16. Pilot Context

- **Pilot school**: Mount of Olives College, Kakiiri
- **Pilot subjects**: Biology, Physics, Chemistry — Senior 1 through Senior 4
- **Pilot scale**: ~10 teachers
- **This is a pre-seed solo-developer project.** Simplicity beats elegance. When two solutions solve the same problem, build the simpler one.