# AppointEase — Appointment Scheduling Platform

> A production-ready, enterprise-level appointment scheduling platform inspired by Cal.com. Built with React (TypeScript) frontend and FastAPI (Python) backend.

---

## Table of Contents

1. [What This App Does](#1-what-this-app-does)
2. [Tech Stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [Project Structure](#4-project-structure)
5. [Getting Started](#5-getting-started)
6. [External Integrations](#6-external-integrations)
7. [MCP Server](#7-mcp-server)
8. [AI Chatbot](#8-ai-chatbot)
9. [Demo Credentials](#9-demo-credentials)
10. [Bug Fixes & Known Issues](#10-bug-fixes--known-issues)
11. [Platform Enhancements (V2 Roadmap)](#11-platform-enhancements-v2-roadmap)
12. [Usability Fixes](#12-usability-fixes)
13. [Features Overview](#13-features-overview)
14. [Business Rules](#14-business-rules)
15. [API Reference](#15-api-reference)
16. [Database Design](#16-database-design)
17. [Team Division Guide](#17-team-division-guide)
18. [Future Scope](#18-future-scope)
19. [AI Features Roadmap](#19-ai-features-roadmap)
20. [Detailed Bugs & Improvements Backlog](#20-detailed-bugs--improvements-backlog)
21. [Cal.com-Inspired Feature Backlog](#21-calcom-inspired-feature-backlog)
22. [License](#22-license)

---

## 1. What This App Does

AppointEase is a full booking ecosystem — not just a calendar app. It connects customers, service providers, and admins in one platform:

- **Customers** search for providers, book appointments, pay online, track history, earn rewards, and use an AI chatbot.
- **Providers** manage their profile, availability, appointments, reviews, and earnings after admin approval.
- **Admins** approve providers, manage users, monitor the platform, view analytics, and run reports.

---

## 2. Tech Stack

### Frontend
| Tool | Purpose |
|------|---------|
| React 18 + TypeScript | UI and type safety |
| React Router v6 | Client-side routing |
| Zustand | Auth, theme, notification state |
| Tailwind CSS | Responsive utility-first styling |
| Axios | HTTP API calls |
| React Hook Form + Zod | Forms and validation |
| Framer Motion | Animations |
| Lucide React | Icons |
| date-fns / Day.js | Date formatting |
| React Hot Toast | Notifications |

### Backend
| Tool | Purpose |
|------|---------|
| FastAPI (Python 3.11+) | API framework |
| SQLAlchemy ORM | Database layer |
| PostgreSQL | Primary database |
| Alembic | Schema migrations |
| Pydantic v2 | Request/response validation |
| JWT (access + refresh) | Authentication |
| bcrypt | Password hashing |
| Uvicorn | ASGI server |
| Redis | Rate limiting + caching |

### Infrastructure
| Tool | Purpose |
|------|---------|
| Docker + Docker Compose | Containerization |
| Nginx | Reverse proxy |

### External Integrations
| Service | Purpose |
|---------|---------|
| Razorpay | Payments |
| Google OAuth | Social login |
| Google Calendar | Calendar links |
| Gemini 2.5 Flash | Primary AI model |
| Grok (xAI) | Fallback AI model |
| Cloudinary | File uploads |

---

## 3. Architecture

```
Browser / Frontend (React + TypeScript)
        |
        |  Axios API calls
        v
FastAPI Backend
  - authentication
  - booking logic
  - provider logic
  - admin logic
  - AI chatbot
        |
        v
PostgreSQL Database
        |
        +--> Redis (rate limiting, caching)
        +--> Razorpay
        +--> Google OAuth / Google Calendar
        +--> Gemini or Grok AI
        +--> Cloudinary
```

The backend is the source of truth for payment amounts, appointment status, provider approval, cancellation rules, refund logic, and chatbot account data. This prevents the UI from showing incorrect results.

---

## 4. Project Structure

```
appointment-scheduling-platform/
├── frontend/                 # React TypeScript App
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   │   ├── appointments/
│   │   │   ├── auth/
│   │   │   ├── calendar/
│   │   │   ├── chat/
│   │   │   ├── layout/
│   │   │   ├── mcp/
│   │   │   ├── notifications/
│   │   │   ├── onboarding/
│   │   │   ├── providers/
│   │   │   ├── reviews/
│   │   │   ├── schedule/
│   │   │   ├── search/
│   │   │   └── ui/
│   │   ├── pages/            # Route-level pages
│   │   ├── hooks/            # Custom React hooks
│   │   ├── services/         # API service layer
│   │   ├── store/            # Zustand state management
│   │   ├── types/            # TypeScript interfaces
│   │   ├── utils/            # Helper utilities
│   │   └── layouts/          # Layout components
│   ├── Dockerfile
│   └── package.json
├── backend/                  # FastAPI Python App
│   ├── app/
│   │   ├── routers/          # API route handlers
│   │   ├── models/           # SQLAlchemy models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Business logic
│   │   ├── core/             # Config, security, database
│   │   ├── middleware/       # Rate limiter, error handler
│   │   └── utils/            # Shared utilities
│   ├── alembic/              # Database migrations
│   ├── Dockerfile
│   └── requirements.txt
├── .kiro/agents/             # Kiro subagents (token-optimized)
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
└── README.md
```

---

## 5. Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (for local development)
- Python 3.11+ (for local development)

### Quick Start (Docker)

```bash
# Start all services
docker-compose up -d --build

# Seed demo data (first run only)
docker exec appointment_backend python seed.py
```

### Access Points

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| API Docs (ReDoc) | http://localhost:8000/redoc |
| Health Check | http://localhost:8000/health |
| MCP Server | http://localhost:8001/mcp |
| Nginx Proxy | http://localhost |

### Common Commands

```bash
# Stop all services
docker-compose down

# View logs
docker-compose logs -f
docker-compose logs -f backend   # specific service

# Full rebuild
docker-compose down -v
docker system prune -f
docker-compose up --build

# Database shell
docker exec -it appointment_db psql -U postgres -d appointment_db

# Redis CLI
docker exec -it appointment_redis redis-cli
```

### Local Development

**Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

### Troubleshooting

| Problem | Fix |
|---------|-----|
| Backend won't start | `docker-compose logs backend` → rebuild if needed |
| Port in use | `lsof -i :8000` then `kill -9 <PID>` |
| DB connection error | `docker-compose down -v && docker-compose up` |
| pgvector error | Set `ENABLE_PGVECTOR=false` in `.env` (uses JSON storage by default) |

---

## 6. External Integrations

The platform runs fully without any API keys. All integrations are optional:

### Email (SMTP)
```bash
# backend/.env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=<your-email>
SMTP_PASS=<app-password>
```
Without config, emails are logged to console. For testing use [Mailtrap](https://mailtrap.io) (free, 100 emails/month).

### Razorpay Payments
```bash
# backend/.env
RAZORPAY_KEY_ID=rzp_test_<key>
RAZORPAY_KEY_SECRET=<secret>

# frontend/.env
VITE_RAZORPAY_KEY_ID=rzp_test_<key>
```

### Google OAuth
```bash
# backend/.env — add redirect URI http://localhost:8000/api/auth/google/callback in GCP
GOOGLE_CLIENT_ID=<client-id>
GOOGLE_CLIENT_SECRET=<client-secret>
```

### AI Chatbot (Gemini / Grok)
```bash
# backend/.env — Gemini is primary, Grok is fallback
GEMINI_API_KEY=<key>
GROK_API_KEY=<key>
```

### Cloudinary (File Uploads)
```bash
# backend/.env
CLOUDINARY_CLOUD_NAME=<name>
CLOUDINARY_API_KEY=<key>
CLOUDINARY_API_SECRET=<secret>
```

---

## 7. MCP Server

The project includes a read-only Model Context Protocol server. It exposes safe tools that give AI clients structured access to live AppointEase data — providers, availability, appointments, and platform metrics — without any write access.

### How MCP is actually used in this project

The MCP server is **not just a demo**. It powers three real workflows:

**1. AI Chatbot provider search and slot lookup**
When a customer asks the AI assistant "Book a doctor in Delhi", the chatbot calls:
- `search_providers` — to find matching verified providers from live DB
- `get_provider_availability` — to fetch real available slots for a date
- `get_customer_summary` — to retrieve the customer's loyalty points and appointment context

The flow: `React chat widget → POST /api/mcp-tools/providers → MCP tool → PostgreSQL → structured response → chatbot reply`

**2. Role-scoped dashboard context**
Every dashboard loads live context via the MCP bridge:
- Customers: `get_customer_summary` for appointment counts, loyalty tier, wallet
- Providers: `get_provider_dashboard` for schedule, revenue, ratings, pending requests  
- Admins: `get_admin_dashboard` for platform totals, top providers, approval queue

**3. MCP Inspector & external AI clients**
External AI agents (Claude, GPT-4 with tools, custom agents) can connect to `http://localhost:8001/mcp` and call tools directly. The tool catalog is discoverable via `list_available_tools`. Role scoping limits which tools each caller can see.

### Available MCP Tools

| Tool | Role | Purpose |
|------|------|---------|
| `health_check` | public | DB connectivity check |
| `list_categories` | public | All active service categories |
| `search_providers` | public | Semantic provider search |
| `get_provider_details` | public | Full provider profile |
| `get_provider_availability` | public | Available slots for a date |
| `search_project_knowledge` | public | Platform docs search |
| `get_customer_summary` | customer | Appointments, loyalty, invoices |
| `get_recent_appointments` | customer/provider | Last N appointments |
| `get_provider_dashboard` | provider | Schedule, revenue, ratings |
| `get_platform_overview` | admin | Platform-wide metrics |
| `get_admin_dashboard` | admin | Top providers, approvals, revenue |
| `admin_search_user` | admin | Find user by name/email |
| `admin_get_user_detail` | admin | Full user detail |

### Run with Docker
```bash
docker-compose up --build mcp
```
MCP endpoint: `http://localhost:8001/mcp`

### Run Locally
```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL="postgresql+asyncpg://postgres:<password>@localhost:5432/appointment_db"
python -m app.mcp_server
```

### Inspect with MCP Inspector
```bash
npx -y @modelcontextprotocol/inspector
# Connect to: http://localhost:8001/mcp
```

### Super Admin Document RAG

Provider onboarding documents are reviewed by super admins via an AI assistant that answers questions grounded in indexed document chunks.

```
POST /api/admin/providers/{provider_id}/document-ai/reindex   — index docs
POST /api/admin/providers/{provider_id}/document-ai/ask       — ask a question
```

The RAG assistant uses a **separate API key** (`GEMINI_RAG_API_KEY`) from the chatbot (`GEMINI_API_KEY`) to prevent document indexing and Q&A from exhausting the chatbot's quota. Falls back to `GEMINI_API_KEY` then `GROK_API_KEY` if not set.

Embeddings are stored as JSON in PostgreSQL by default. Set `ENABLE_PGVECTOR=true` to use a real vector index with a pgvector-enabled Postgres image.

---

## 8. AI Chatbot

The chatbot is a context-augmented AI assistant. It retrieves live user account data from PostgreSQL and combines it with the user's question before sending to an LLM.

### How It Works

1. User sends a message.
2. Backend reads the current logged-in user's role.
3. Backend builds a role-specific context from the database.
4. Backend constructs a system prompt with platform knowledge.
5. Backend sends: user message + conversation history + retrieved context + system prompt to the model.
6. Model returns a reply with role-aware quick-action suggestions.

### Context Fetched Per Role

| Role | Data Retrieved |
|------|---------------|
| Customer | Total/upcoming/pending/completed/cancelled appointments, loyalty points, tier, invoice count |
| Provider | Profile, all appointment counts, avg rating, review count, total revenue |
| Admin | Total users, customers, appointments, active providers, categories, platform revenue, avg rating |

### LLM Configuration

- **Primary**: Gemini 2.5 Flash — `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- **Fallback**: Grok — `https://api.x.ai/v1/chat/completions`

Role security ensures customers cannot access admin data, providers cannot access admin panels, and admins can see everything.

---

## 9. Demo Credentials

Run `backend/seed.py` to create demo users.

### Admin
| Email | Password |
|-------|----------|
| admin@appointly.com | Admin@2024 |

### Customers (password: `Demo@1234`)
| Name | Email |
|------|-------|
| Priya Sharma | priya.sharma@email.com |
| Amit Patel | amit.patel@email.com |
| Sneha Reddy | sneha.reddy@email.com |
| Vikram Singh | vikram.singh@email.com |
| Ananya Iyer | ananya.iyer@email.com |
| Rohan Gupta | rohan.gupta@email.com |
| Kavita Nair | kavita.nair@email.com |
| Arjun Mehta | arjun.mehta@email.com |
| Deepika Joshi | deepika.joshi@email.com |
| Sanjay Verma | sanjay.verma@email.com |

### Providers (password: `Demo@1234`)
| Name | Email | Profile |
|------|-------|---------|
| Dr. Arun Kapoor | dr.arun.kapoor@email.com | General Medicine, Mumbai, ₹2500/hr |
| Dr. Meera Shah | dr.meera.shah@email.com | Dermatology, Delhi, ₹3500/hr |
| Neha Kapoor | neha.beauty@email.com | Hair Styling, Bangalore, ₹1500/hr |
| Swami Raghav | swami.raghav@email.com | Yoga & Meditation, Hyderabad, ₹800/hr |
| Prof. Suresh Iyer | prof.suresh.iyer@email.com | Maths Tutoring, Chennai, ₹1200/hr |
| Manish Tiwari | manish.tiwari@email.com | UPSC Coaching, Pune, ₹2000/hr |
| Adv. Sunita Desai | adv.sunita.desai@email.com | Property Law, Kolkata, ₹5000/hr |
| Ritu Malhotra | ritu.malhotra@email.com | Interior Design, Ahmedabad, ₹3000/hr |

Additional generated provider accounts follow pattern `<category>-<specialization>-<number>@providers.appointease.test`, all with password `Demo@1234`.

---

## 10. Bug Fixes & Known Issues

### Already Implemented
- [x] Razorpay checkout modal on BookAppointment page
- [x] Payment verification endpoint (`/api/payments/verify`)
- [x] Appointment created after payment success
- [x] OAuth callback tokens stored in localStorage
- [x] Reschedule button on appointment detail page
- [x] Dark mode persistence via localStorage
- [x] Rate limiting on all endpoints via RateLimitMiddleware

### Requires External Config
- [ ] Google OAuth: Add `http://localhost/api/auth/google/callback` to redirect URIs in GCP
- [ ] Microsoft OAuth: Change app to "Multitenant + personal accounts" in Azure Portal
- [ ] Email: Verify SMTP credentials in backend `.env`
- [ ] Gemini API: Monitor quota at https://ai.google.dev (free: 1500 req/day)

### High Priority (Business-Critical)

| # | Area | Issue |
|---|------|-------|
| 1 | Payment | Razorpay modal not opening on BookAppointment |
| 2 | Payment | No payment verification after Razorpay success |
| 3 | Payment | Invoice not auto-generated after payment |
| 4 | Wallet | Wallet balance not deductible during booking |
| 5 | Wallet | Promo code redemption not tracked in wallet |
| 6 | Booking | No email confirmation after booking |
| 7 | Booking | Double-booking possible with simultaneous requests |
| 8 | Provider | New provider gets full access before admin approval |
| 9 | Provider | Cannot set different slot durations per day |
| 10 | Admin | No way to view individual user's full activity |

### Medium Priority (UX & Data Integrity)

| # | Area | Issue |
|---|------|-------|
| 11 | Auth | OAuth callback doesn't store tokens in localStorage |
| 12 | Auth | No "Stay logged in" functionality |
| 13 | Auth | Password reset email not actually sent |
| 14 | Search | No text highlighting in search results |
| 15 | Search | No "Recently Viewed Providers" section |
| 16–20 | Booking/Reviews | Reminders, recurring bookings, review responses |
| 21–30 | Data | Stats mismatches, stale ratings, timezone issues, plain-text chat |

### Low Priority (Performance & Security)

| # | Area | Issue |
|---|------|-------|
| 41–45 | Performance | No lazy load, no image optimization, no service worker, no Redis cache usage, N+1 queries |
| 46–48 | SEO/A11y | Missing meta tags, aria-describedby, low color contrast |
| 49–50 | Security | No rate limit on AI chat, JWT in localStorage instead of httpOnly cookie |

**Sprint order**: Items 1–10 → 11–20 → 21–30 → 31–50

---

## 11. Platform Enhancements (V2 Roadmap)

### Business & Revenue
| # | Enhancement |
|---|-------------|
| 1 | Subscription billing for providers (₹999/month via Razorpay recurring) |
| 2 | Commission model (5–10% platform cut per completed appointment) |
| 3 | Featured provider listings (paid placement) |
| 4 | Cancellation fee policy (charge customers who cancel within 2 hours) |
| 5 | Automated refund workflow when provider cancels |
| 6 | Multi-service providers (multiple services at different rates) |
| 7 | Package deals (5/10-session bundles at discounted rates) |
| 8 | Referral program (₹100 credit per referred user who books) |
| 9 | Provider analytics dashboard (conversion rate, peak hours, revenue trends) |
| 10 | Dynamic pricing (peak/off-peak rates per time slot) |

### Customer Experience
| # | Enhancement |
|---|-------------|
| 11 | Appointment reminders — push + email 24h and 1h before |
| 12 | Recurring bookings (weekly/monthly in one click) |
| 13 | Instant booking (auto-confirm for verified providers) |
| 14 | Provider comparison (side-by-side rate, rating, availability) |
| 15 | Booking history export (PDF/CSV) |
| 16 | Smart recommendations (ML-based on booking history) |
| 17 | Real-time chat (live messaging before/after booking) |
| 18 | Video consultation (integrated video calls) |
| 19 | Multi-language support (Hindi, Tamil, Telugu, Bengali) |
| 20 | WCAG 2.1 AA compliance |

### Provider Experience
| # | Enhancement |
|---|-------------|
| 21 | Staff management (multiple staff, individual calendars) |
| 22 | Auto-accept rules (conditions to auto-confirm bookings) |
| 23 | Buffer time between appointments (15–30 min gap) |
| 24 | Service duration flexibility (30/45/60 min per service) |
| 25 | Client notes (private notes on customers) |
| 26 | No-show tracking (flag repeat offenders) |
| 27 | Bulk availability update (set entire month at once) |
| 28 | Holiday calendar integration (auto-block national holidays) |
| 29 | Revenue reports with GST breakdown for tax filing |
| 30 | Auto-send review request 24h after completed appointment |

### Admin & Operations
| # | Enhancement |
|---|-------------|
| 31 | Provider verification workflow with document review |
| 32 | Dispute resolution (customer raises dispute, admin mediates) |
| 33 | Platform-wide search across all entities |
| 34 | Automated weekly email digest to admin |
| 35 | Fraud detection (flag mass cancellations, fake reviews) |
| 36 | Content moderation (auto-flag inappropriate reviews) |
| 37 | SLA monitoring (track provider response times) |
| 38 | Bulk user actions (select multiple users for bulk operations) |
| 39 | Custom email templates from dashboard |
| 40 | System health dashboard (API response times, error rates, uptime) |

### Technical & Security
| # | Enhancement |
|---|-------------|
| 41 | JWT in httpOnly cookies (move from localStorage — XSS protection) |
| 42 | Two-factor authentication (OTP via SMS/email) |
| 43 | API versioning (`/api/v1/` prefix) |
| 44 | Proper Alembic migration files for all schema changes |
| 45 | Automated unit tests for critical flows |
| 46 | CDN for static assets (CloudFront/Cloudflare) |
| 47 | WebSocket notifications (real-time push, replace polling) |
| 48 | Database connection pooling optimization |
| 49 | Structured JSON logs with request tracing (correlation IDs) |
| 50 | CI/CD pipeline (GitHub Actions) |

**Implementation timeline**:
- Week 1–2: Items 11, 13, 23, 24, 31
- Week 3–4: Items 1, 2, 5, 12, 30
- Month 2: Items 41, 42, 44, 45, 50
- Month 3: Items 16, 17, 18, 21, 47

---

## 12. Usability Fixes

These are polish-only improvements to existing features — no new APIs or schema changes needed. Estimated effort: 1–4 hours each.

### UI/UX Polish (1–15)
| # | Fix | Page |
|---|-----|------|
| 1 | Loading shimmer on provider cards | Find Providers |
| 2 | "No slots available" message | Book Appointment |
| 3 | "Clear all filters" button | Find Providers |
| 4 | Appointment count badge on sidebar link | Customer Sidebar |
| 5 | Hover tooltip on truncated provider names | Provider Cards |
| 6 | Provider's next available date on card | Find Providers |
| 7 | Confirmation toast for favorites add/remove | Favorites |
| 8 | "You" label on own messages in comments | Appointment Detail |
| 9 | Pull-to-refresh on mobile appointment lists | My Appointments |
| 10 | Time elapsed since notification ("2h ago") | Notifications |
| 11 | Keyboard shortcut hint (Cmd+K) near search | Header |
| 12 | Total count in "My Appointments" header | My Appointments |
| 13 | Animation on appointment status change | Appointment Detail |
| 14 | Provider response time on profile | Provider Detail |
| 15 | "Copy appointment ID" button | Appointment Detail |

### Data Display & Consistency (16–30)
| # | Fix | Page |
|---|-----|------|
| 16 | Consistent date format "Jun 4, 2026" | All pages |
| 17 | "Today" / "Tomorrow" / "Yesterday" for recent dates | Appointments |
| 18 | Appointment duration alongside time slot | Booking & Detail |
| 19 | Provider's total completed appointments | Provider Detail |
| 20 | "Member since [date]" on profiles | Profile |
| 21 | Loyalty tier progress bar | Customer Dashboard |
| 22 | Invoice download status | Invoices |
| 23 | "Last active" timestamp for providers | Admin Users |
| 24 | Appointment notes in provider request list | Provider Requests |
| 25 | Cancellation reason in appointment list | My Appointments |
| 26 | Provider's working hours on profile | Provider Detail |
| 27 | "X people viewing" for popular providers | Provider Detail |
| 28 | Total savings from coupons in wallet | Wallet |
| 29 | Appointment history count on provider cards | Find Providers |
| 30 | Provider review response rate | Provider Detail |

### Form & Input (31–40)
| # | Fix | Page |
|---|-----|------|
| 31 | Auto-focus first input on all forms | All forms |
| 32 | Password strength indicator | Register |
| 33 | "Show password" toggle on register | Register |
| 34 | Real-time phone number format validation | Profile/Register |
| 35 | Pre-fill booking notes with common templates | Book Appointment |
| 36 | Character count on text areas | Booking, Reviews |
| 37 | Human-readable date below date picker | Book Appointment |
| 38 | Disable past time slots for today | Book Appointment |
| 39 | "Select all" / "Deselect all" for availability days | Availability |
| 40 | Inline form validation (not just on submit) | All forms |

### Navigation & Flow (41–50)
| # | Fix | Page |
|---|-----|------|
| 41 | Breadcrumb "Back to [page]" on detail pages | All detail pages |
| 42 | Restore scroll position on back navigation | Provider Listings |
| 43 | "Book again" on completed appointment | Appointment Detail |
| 44 | "You have X pending requests" banner | Provider Dashboard |
| 45 | Quick-action buttons on appointment cards | My Appointments |
| 46 | Navigate to appointment on notification click | Notifications |
| 47 | "View all" links on dashboard sections | Customer Dashboard |
| 48 | Empty state with action for providers with no availability | Provider Availability |
| 49 | "Share profile" button on provider detail | Provider Detail |
| 50 | Redirect authenticated users from login/register to dashboard | Login/Register |

---

## 13. Features Overview

### Authentication & Authorization
- JWT authentication with access/refresh tokens
- Role-based access control: Customer, Provider, Admin
- Google OAuth social login
- Secure bcrypt password hashing

### Customer Features
- Browse and filter service providers by category, location, availability
- Book appointments with real-time slot availability
- Pay via Razorpay; wallet refund on cancellation
- Reschedule or cancel with fee logic
- Appointment history, reviews, favorites
- Loyalty points, rewards, achievements
- Coupons and wallet management
- AI chatbot for help and navigation

### Service Provider Features
- Onboarding with admin approval flow
- Profile with specialization, bio, and documents
- Configurable availability (daily/weekly)
- Accept/manage appointment requests
- Daily and weekly schedule views
- Revenue and rating analytics

### Admin Features
- User and provider management (activate/deactivate)
- Provider approval/rejection workflow
- Platform-wide appointment monitoring
- Service category management
- Analytics dashboard with charts
- Audit log for all admin actions
- Broadcast notifications to users

### Scheduling Engine
- Real-time availability checking
- Double-booking prevention
- Configurable slot durations
- Buffer time support
- Availability exception dates

---

## 14. Business Rules

- Booking is paid — appointments are confirmed only after successful payment.
- Prices are calculated in the backend (base + GST − loyalty/coupon discounts).
- Provider access requires admin approval.
- Provider cancellation → full refund to customer wallet.
- Customer cancellation → ₹50 fee deducted, remainder refunded to wallet.
- Rescheduling is blocked after completion or cancellation.
- Completed appointments unlock reviews and loyalty points.
- Loyalty points are revoked if appointment is cancelled post-completion.

---

## 15. API Reference

Full interactive docs: http://localhost:8000/docs

Key API groups:

| Group | Endpoints |
|-------|-----------|
| Auth | register, login, refresh token, profile, Google OAuth |
| Customers | list providers, view provider, book, reschedule, cancel, appointments, reviews, favorites, wallet, invoices |
| Providers | create profile, manage availability, view appointments, update profile, earnings, schedule |
| Admin | list/activate/deactivate users, provider approvals, categories, appointments, reports, audit logs, broadcasts |
| AI | send message, role-aware response with suggestions |
| Payments | Razorpay order, verify payment, handle refund |

---

## 16. Database Design

The database stores: users, provider profiles, availability schedules, appointments, notifications, reviews, invoices, loyalty accounts, achievements, favorites, coupons, waitlist entries, audit logs, and payment records.

Every booking and refund is tied back to stored records, ensuring accurate history, payment tracking, refund calculation, and admin reporting.

---

## 17. Team Division Guide

### Member 1 — Auth, Landing, Customer Booking
- Login, registration, Google OAuth, protected routes
- Customer dashboard, provider browsing, booking flow
- **Demo**: Register → search provider → book appointment → show payment

### Member 2 — Provider Module & Scheduling
- Provider onboarding, pending approval page
- Availability management, schedule calendar, provider appointments
- **Demo**: Register as provider → pending approval → dashboard → availability

### Member 3 — Admin Panel, Analytics, User Control
- Admin dashboard, user management, provider approvals
- Categories, appointments, reports, audit logs, broadcasts
- **Demo**: Admin dashboard → user management → approve provider → reports

### Member 4 — AI Chatbot, Payments, Wallet, Rewards, Notifications
- AI chatbot, Razorpay payment flow, refund logic
- Wallet, loyalty points, achievements, notifications, invoices
- **Demo**: Ask chatbot → wallet/rewards → invoice → notification panel

---

## 18. Future Scope

- Vector search for chatbot (pgvector + embeddings)
- Advanced AI memory across sessions
- Push notifications (mobile/web)
- Mobile app (React Native)
- Video meeting integration
- Smarter recommendation engine
- Richer provider verification checks
- Analytics exports (PDF/CSV)
- CI/CD and automated testing coverage

---

## 19. AI Features Roadmap

50 practical AI features that integrate directly with the existing platform stack (FastAPI + PostgreSQL + Gemini/Grok + React).

### Already Implemented

| # | Feature | Status |
|---|---------|--------|
| 1 | AI Chatbot (Gemini/Grok) | ✅ Live |
| 2 | No-Show Predictor | ✅ Live |
| 3 | Sentiment Analysis on Reviews | ✅ Live |
| 4 | Document RAG for Provider Onboarding | ✅ Live |
| 5 | Smart Slot Suggestions | ✅ Live |
| 6 | Personalized Nudges | ✅ Live |
| 7 | Dynamic Pricing Suggestions | ✅ Live |
| 8 | Auto Document Verification Checklist | ✅ Live |

### Next 50 AI Features to Implement

#### Booking & Appointments

**9. Smart Reschedule Suggestions**
- When a customer cancels, AI suggests 3 optimal reschedule slots based on their past booking times and provider availability.
- Integration: `/api/appointments/{id}/reschedule-suggestions` → Gemini analyses history → returns ranked slots.

**10. Appointment Summary Generator**
- After a completed appointment, AI generates a short summary (what was discussed, follow-up needed) sent via email.
- Integration: triggered on `status → COMPLETED` event → Gemini prompt → stored in `appointment.ai_summary` column → shown in AppointmentDetail page.

**11. Conflict Detector**
- Warns customer if they try to book overlapping appointments across providers.
- Integration: frontend checks existing bookings before confirming → backend `/api/appointments/conflict-check` endpoint.

**12. Booking Intent Predictor**
- Predicts which service a returning customer is likely to book next based on their history.
- Integration: `/api/recommendations/next-booking` → shown as "You might want to book..." card on CustomerDashboard.

**13. Late Arrival Predictor**
- Predicts probability of customer arriving late based on past patterns and sends provider a heads-up.
- Integration: cron job 30 min before appointment → ML score → push notification to provider if score > 0.6.

**14. Appointment Duration Estimator**
- AI estimates realistic session duration for a new service type based on similar completed appointments.
- Integration: shown during booking flow as "Estimated time: ~45 min" using `/api/availability/estimate-duration`.

#### Provider Intelligence

**15. Provider Match Score**
- Scores how well a provider matches a customer's needs (0–100) based on reviews, category, location, past bookings.
- Integration: `/api/providers/{id}/match-score?customer_id=` → shown as a badge on ProviderListings and ProviderDetail.

**16. Provider Performance Report (Weekly)**
- Auto-generated weekly AI report for providers: bookings trend, top review themes, no-show rate, revenue.
- Integration: cron every Monday → Gemini generates report → stored as notification + emailed to provider.

**17. Review Response Drafter**
- AI drafts a professional reply for providers to respond to customer reviews.
- Integration: "Draft AI Reply" button on provider's reviews page → Gemini prompt → editable text field → POST to `/api/reviews/{id}/reply`.

**18. Provider Bio Generator**
- AI rewrites a provider's raw profile description into a polished, SEO-friendly bio.
- Integration: "Improve with AI" button on ProviderProfile page → Gemini → shows diff → provider accepts.

**19. Availability Gap Detector**
- Detects days/times with low bookings and suggests the provider open more slots.
- Integration: `/api/providers/{id}/availability-gaps` → shown as a tip card on ProviderDashboard.

**20. Skill Gap Identifier**
- Analyses customer feedback to identify skills the provider should improve or certify.
- Integration: `/api/providers/{id}/skill-gaps` → Gemini summarises negative review themes → shown in provider analytics.

#### Customer Experience

**21. Personalised Provider Recommendations**
- Recommends providers based on customer's booking history, location, and preferences using collaborative filtering.
- Integration: `/api/recommendations/providers` → shown as "Recommended for you" section on CustomerDashboard.

**22. Smart Search with NLP**
- Lets customers search "I need a yoga teacher near Pune on weekends" and returns matching providers.
- Integration: `/api/providers/search?q=natural+language+query` → Gemini parses intent → structured filter applied.

**23. Review Summariser**
- Summarises all reviews for a provider into 3 bullet points: best at, could improve, overall verdict.
- Integration: `/api/providers/{id}/review-summary` → shown in ProviderDetail above individual reviews.

**24. FAQ Auto-Answer**
- Customer types a question on the provider's profile (e.g. "Do you offer home visits?") → AI answers from profile + past chat history.
- Integration: "Ask a question" input on ProviderDetail → `/api/providers/{id}/ask` → Gemini.

**25. Personalised Reminders**
- AI crafts a personalised reminder message per customer (not generic) referencing their provider name, service, and last visit.
- Integration: reminder cron → Gemini generates custom message → sent via email/notification.

**26. Post-Appointment Follow-up Suggester**
- Suggests next steps to the customer after an appointment (e.g. "Book a follow-up in 2 weeks" or "Try these exercises").
- Integration: shown on AppointmentDetail page after completion via `/api/appointments/{id}/followup-suggestions`.

**27. Budget Estimator**
- Tells customer "Based on your planned bookings this month, your estimated spend is ₹4,500."
- Integration: `/api/customers/budget-estimate` → shown on Wallet/Dashboard page.

#### Admin & Operations

**28. Fraud Detection**
- Flags suspicious accounts: multiple bookings with no-shows, fake reviews, bulk cancellations.
- Integration: `/api/admin/fraud-alerts` → background job scores each user → shown as alert badges in UserManagement.

**29. Revenue Forecasting**
- Predicts next 30-day platform revenue using historical booking trends.
- Integration: `/api/admin/revenue-forecast` → time-series model → shown as a chart on AdminDashboard.

**30. Churn Predictor**
- Identifies customers likely to stop using the platform (no bookings in 30+ days + declining engagement).
- Integration: `/api/admin/churn-risk` → Gemini scores users → exportable CSV + notification campaign trigger.

**31. Category Demand Heatmap**
- Shows which service categories are trending up/down by city/region.
- Integration: `/api/admin/category-demand` → aggregates booking data → D3/Recharts heatmap on Reports page.

**32. Auto-Moderation of Reviews**
- Flags abusive, spam, or fake reviews before they go live using AI content moderation.
- Integration: on review POST → Gemini content check → if flagged, sets `review.status = 'pending_review'` → admin queue.

**33. Provider Supply-Demand Gap**
- Alerts admin when a category has high demand but few available providers in a city.
- Integration: `/api/admin/supply-demand-gaps` → shown as action items on AdminDashboard.

**34. Smart Coupon Targeting**
- AI decides which customers should receive which coupon based on spending patterns and churn risk.
- Integration: `/api/admin/coupons/smart-distribute` → Gemini segments users → auto-assigns coupons.

#### Communication & Notifications

**35. Smart Notification Timing**
- Sends notifications at the time each user is most likely to open them (based on past open times).
- Integration: notification service stores preferred send time per user → cron sends at optimal window.

**36. Multilingual Notifications**
- Detects user's preferred language from profile/browser and sends emails/notifications in that language.
- Integration: Gemini translates notification content → stored per user language preference.

**37. Chat Tone Analyser**
- Monitors chat between customer and provider, flags hostile or unprofessional messages.
- Integration: on each chat message POST → Gemini sentiment check → if toxic, flag for admin review.

**38. Auto-Reply for Providers**
- When provider is offline, AI auto-replies to customer messages using provider's FAQ and profile info.
- Integration: chat service checks provider last-seen → if offline > 2 hrs → Gemini generates contextual reply.

#### Payments & Finance

**39. Smart Invoice Describer**
- Auto-generates a professional invoice description from appointment notes and service type.
- Integration: on invoice creation → Gemini generates description → stored in `invoice.description`.

**40. Refund Eligibility Checker**
- When customer requests refund, AI checks cancellation policy, time of cancellation, and history to recommend approve/deny.
- Integration: `/api/payments/refund-eligibility/{appointment_id}` → Gemini decision → shown to admin.

**41. Expense Categorisation for Providers**
- Helps providers categorise their earnings by service type for GST/tax purposes.
- Integration: `/api/providers/me/earnings-summary` → Gemini categorises transactions → downloadable report.

#### Loyalty & Gamification

**42. AI-Powered Loyalty Tier Predictor**
- Tells customer "You're 3 bookings away from Gold tier — here are the fastest ways to get there."
- Integration: `/api/loyalty/tier-progress` → shown on Rewards page.

**43. Personalised Challenge Generator**
- Creates weekly booking challenges tailored to each customer ("Book a wellness session this week for 50 bonus points").
- Integration: cron every Monday → Gemini generates challenge per user segment → shown on Rewards page.

**44. Achievement Unlock Predictor**
- Shows "You're close to unlocking the 'Health Champion' badge — 1 more healthcare booking needed."
- Integration: `/api/achievements/near-unlock` → shown on CustomerDashboard as motivation strip.

#### Safety & Trust

**45. Background Check Summary**
- For providers who submit verification documents, AI summarises what's verified vs unverified.
- Integration: admin document review → Gemini checklist → shown on ProviderApprovals page (extends feature #8).

**46. Trust Score for Providers**
- Composite AI-calculated score (0–100) based on reviews, no-show rate, response time, document verification.
- Integration: `/api/providers/{id}/trust-score` → shown as a badge on ProviderDetail and ProviderListings.

**47. Customer Safety Score**
- Scores customers on reliability: cancellation rate, payment history, review behaviour.
- Integration: `/api/customers/{id}/reliability-score` → shown to providers before confirming appointments.

#### Analytics & Insights

**48. Appointment Trend Explainer**
- When admin sees a spike or drop in appointments, AI explains why ("Diwali week caused 40% drop in bookings").
- Integration: `/api/admin/trend-explanation?metric=appointments&period=week` → Gemini analyses data → shown on Reports.

**49. Provider Earnings Insights**
- Tells provider "You earn 3x more on Saturday mornings — consider adding more slots then."
- Integration: `/api/providers/me/earnings-insights` → Gemini analyses booking × revenue patterns → shown on ProviderDashboard.

**50. Customer Lifetime Value Predictor**
- Predicts total spend a customer will make on the platform over the next 6 months.
- Integration: `/api/admin/users/{id}/lifetime-value` → shown in UserDetail admin page for targeting decisions.

**51. Seasonal Demand Predictor**
- Forecasts which service categories will spike in the next 30 days (e.g. bridal services before wedding season).
- Integration: `/api/admin/seasonal-forecast` → shown on AdminDashboard as "Upcoming demand spikes".

**52. Smart Waitlist Prioritisation**
- When a slot opens, AI ranks waitlisted customers by likelihood to actually book (not just by join time).
- Integration: waitlist service → Gemini scores each waitlisted customer → notifies highest-score first.

**53. Session Quality Scorer**
- After a completed appointment, AI scores the session quality (1–10) based on notes, duration variance, and review.
- Integration: `/api/appointments/{id}/quality-score` → stored in DB → used in provider performance metrics.

**54. Smart Category Suggester for New Providers**
- When a new provider types their specialization during onboarding, AI suggests the best matching category.
- Integration: `/api/providers/suggest-category?specialization=` → Gemini maps text → pre-fills category dropdown in ProviderOnboardingPage.

**55. Cancellation Reason Classifier**
- Automatically classifies free-text cancellation reasons into structured categories (scheduling conflict, health, price, etc.).
- Integration: on appointment cancellation → Gemini classifies reason → stored as `cancellation_category` → used in admin analytics.

**56. Personalised Onboarding Tips for Providers**
- After a provider completes onboarding, AI generates 5 personalised tips to get their first booking faster.
- Integration: shown on ProviderPendingApprovalPage after approval → Gemini generates based on their category and location.

**57. Smart Availability Filler**
- Suggests to provider which empty time slots they should activate based on peak demand times in their category/city.
- Integration: `/api/providers/me/suggested-availability` → shown as "Add these slots" on ManageAvailability page.

**58. Auto-Tag Appointments**
- Automatically tags each appointment with relevant labels (first-visit, recurring, high-value, urgent) for easy filtering.
- Integration: background job after booking → Gemini assigns tags → stored in `appointment.tags` → filterable in MyAppointments.

### Implementation Priority

| Priority | Features |
|----------|---------|
| High (implement next) | #9, #12, #15, #21, #22, #23, #28, #46 |
| Medium | #10, #16, #17, #24, #29, #30, #38, #54 |
| Low (future) | #13, #36, #41, #51, #52, #57 |

### Tech Stack for New Features

- **AI Model**: Gemini 1.5 Flash (free tier) for all text/classification tasks
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` (already in requirements.txt)
- **Background Jobs**: FastAPI startup + asyncio tasks (no Celery needed on free tier)
- **Storage**: Neon PostgreSQL (existing) — add JSONB columns for AI outputs
- **Frontend**: React Query for caching AI responses (avoid re-fetching same data)

---

## 20. Detailed Bugs & Improvements Backlog

> Identified from a senior engineer perspective across frontend, backend, security, UX, and data integrity. Prioritized by impact.

### Critical — Fix These First

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 1 | Auth | After Google/Microsoft OAuth redirect, the dashboard shows a blank page because the callback page does not reload after storing tokens in localStorage. The auth store is not re-hydrated. | `LoginPage.tsx`, auth store |
| 2 | Booking | The redeem points input field displays `0` as a static value even when the user has no points. It should show an empty string when the value is zero so the field looks clean. | `BookAppointment.tsx` |
| 3 | Booking | When a customer selects a date or time slot, the page does not scroll down to the next visible action (time picker or notes section). User misses what to do next. | `BookAppointment.tsx` |
| 4 | Admin | The User Management page shows an "Approve" button for pending providers but no "Reject" button alongside it. Admin cannot reject without going to Provider Approvals. | `UserManagement.tsx` |
| 5 | RAG | The chatbot AI (`ai_chat.py`) and the document RAG (`provider_document_rag_service.py`) both call the same Gemini API key with no rate separation. Heavy document indexing or Q&A exhausts the quota for the chatbot and vice versa. | `ai_chat.py`, `provider_document_rag_service.py` |
| 6 | Backend | `KNOWLEDGE_FILES` in `ai_chat_service.py` still references `PROJECT-PRESENTATION-DOC.md` which no longer exists (was merged into README). The file path resolves to nothing at startup. | `ai_chat_service.py` |

### High Priority

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 7 | MCP | MCP tool scope lists (`CUSTOMER_TOOLS`, `ADMIN_TOOLS`) exist but are never enforced. Any client knowing the tool name can call `get_platform_overview` without being an admin. | `mcp_server.py` |
| 8 | Provider Onboarding | The document/license upload step is a generic file picker. There is no dropdown to select a document type (e.g. Medical License, Bar Council Certificate) specific to the provider's chosen category. | `ProviderOnboarding.tsx` |
| 9 | Provider Onboarding | There is no proof-of-identity section (Aadhaar, PAN, Passport, etc.) in the onboarding form. Providers can be approved without any ID verification. | `ProviderOnboarding.tsx` |
| 10 | Profile | All users have the same generic avatar. There is no way to select a cartoon/illustrated avatar. The profile page has no avatar selection UI. | `Profile.tsx` |
| 11 | Admin | The Provider Approvals page has overlapping detail sections — submitted details and provider details cards render the same fields (specialization, category, experience, rate) twice in the same expanded view. | `ProviderApprovals.tsx` |
| 12 | Admin | The Provider Approvals page layout is hard to read: the RAG assistant box appears mid-card before the approve/reject controls. The approve/reject panel and the RAG box should be visually separated with clear section headings. | `ProviderApprovals.tsx` |
| 13 | Backend | `ai_chat_service.py` `KNOWLEDGE_FILES` uses `lru_cache(maxsize=1)` to load chunks. These are recomputed on every server restart and loaded into process memory. No persistence across restarts. | `ai_chat_service.py` |
| 14 | MCP | `search_providers` in `mcp_server.py` fetches all verified providers before filtering. At 165+ providers this loads everything into Python memory. DB-level filtering is not applied. | `mcp_server.py` |
| 15 | Backend | `ProviderDocumentRAGService` loads the sentence-transformer model in a module-level `_EMBEDDER = None` singleton. If two requests arrive before the model finishes loading, it can be initialized twice. | `provider_document_rag_service.py` |

### Medium Priority — UX & Data

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 16 | Booking | The `Continue to Confirmation` button at step 2 (Details) is at the bottom of the card but may be below the fold on mobile. User does not notice it. | `BookAppointment.tsx` |
| 17 | Booking | The `pointsToRedeem` state is initialized to `0` (integer) but the input `onChange` uses `Number(e.target.value \|\| 0)`. If the user clears the field, the value snaps to `0` immediately instead of allowing the empty string. | `BookAppointment.tsx` |
| 18 | Availability | `AvailabilityService.get_available_slots` is called inside the MCP server directly. If the DB is slow, the MCP request blocks. No timeout or fallback. | `mcp_server.py`, `availability_service.py` |
| 19 | Search | Provider search in MCP (`search_providers`) and in the chatbot (`AIChatRetrievalService.search_providers`) are two separate implementations with different scoring logic. Results differ for the same query. Should share one implementation. | `mcp_server.py`, `ai_chat_service.py` |
| 20 | Admin | `get_reports()` in `admin.py` calculates monthly data by subtracting `i * 30` days from today, which is inaccurate for months with different lengths. Month-boundary queries will miss or double-count records. | `admin.py` |
| 21 | Backend | `ProviderDocumentRAGService.reindex_provider` deletes all existing chunks before re-indexing. If re-indexing fails mid-way, the provider has zero chunks and the admin gets no warning. | `provider_document_rag_service.py` |
| 22 | Backend | `_chunk_text` in `provider_document_rag_service.py` always uses `max_chars=1100, overlap=180` regardless of document type. A one-page certificate is chunked the same way as a 10-page resume. | `provider_document_rag_service.py` |
| 23 | Backend | `AIChatRetrievalService.is_booking_intent` uses exact token matching over ~5 hardcoded phrases. It misses natural phrasing like "set up a consultation", "I'd like to see a doctor", "get an appointment". | `ai_chat_service.py` |
| 24 | Performance | `_get_user_context()` in `ai_chat.py` runs 6–9 separate `SELECT COUNT` queries sequentially. All counts for a single user's context could be batched into one query per status using `GROUP BY`. | `ai_chat.py` |
| 25 | Security | JWT access tokens are stored in `localStorage` which is accessible to any JavaScript on the page (XSS risk). The `REFRESH_TOKEN_EXPIRE_DAYS=7` refresh token is also in localStorage. Should be in httpOnly cookies. | Auth store, `auth.py` |

### Medium Priority — Missing Validations

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 26 | Forms | There is no input validation on phone number fields (any string is accepted). Backend receives and stores malformed phone numbers. | `RegisterPage.tsx`, `Profile.tsx` |
| 27 | Forms | The onboarding `hourly_rate` field accepts negative values in the frontend (only `min={0}` on the backend schema). A provider can submit `rate = -100`. | `ProviderOnboarding.tsx` |
| 28 | Forms | Review comment text area has no minimum length validation. Empty or single-character reviews can be submitted. | Review form |
| 29 | Backend | `create_appointment` does not validate that `appointment_date` is in the future. A customer can book a date in the past (today minus one year). | `appointments.py` |
| 30 | Backend | `cancel_appointment` does not validate that the appointment being cancelled belongs to the requesting customer. An `is_owner` check is needed. | `appointments.py` |

### Low Priority — Polish & Performance

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 31 | UI | `UserManagement.tsx` hardcodes dark mode only for some elements. `text-gray-900` class used without `dark:text-gray-100` counterpart on several elements. | `UserManagement.tsx` |
| 32 | UI | `ProviderApprovals.tsx` has a duplicate `dark:text-gray-100` and `dark:bg-gray-800` on the Card but the inner confirmation section uses hardcoded `bg-white`. Breaks dark mode. | `ProviderApprovals.tsx` |
| 33 | Performance | `_load_knowledge_chunks` in `ai_chat_service.py` uses `@lru_cache(maxsize=1)`. If README is updated while the server is running, the cache never refreshes. Should use a file-hash-based cache key. | `ai_chat_service.py` |
| 34 | Performance | `list_pending_providers` in `admin.py` calls `get_pending_providers()` which returns full provider data including all documents. At scale, sending all document metadata on every admin page load is wasteful. | `admin.py`, `admin_service.py` |
| 35 | UI | The `BookAppointment` page shows all four steps always visible (Date, Time, Details, Confirm) even before completing earlier steps. There is no visual lock/disabled state on steps 2–3 when step 1 isn't done. | `BookAppointment.tsx` |
| 36 | Backend | `broadcast_notification` in `admin.py` loops over users and calls `create_notification` one by one. For 1000+ users this is extremely slow. Should use a bulk insert. | `admin.py` |
| 37 | Backend | `get_reports` in `admin.py` has a duplicate `from app.models.invoice import Invoice` import inside the function body (already imported at the top of the file). | `admin.py` |
| 38 | Backend | `ai_chat.py` has no rate limit applied to `POST /api/ai-chat`. The global RateLimitMiddleware may not be tight enough for an endpoint that calls external paid APIs. AI quota exhaustion is a real risk. | `ai_chat.py`, `rate_limiter.py` |
| 39 | Backend | `_generate_llm_reply` in `ai_chat.py` raises a bare `HTTPException(503)` when neither Gemini nor Grok is configured, instead of gracefully falling back to retrieval-only mode. | `ai_chat.py` |
| 40 | DB | There are no DB-level unique constraints on `(provider_id, appointment_date, start_time)` in the appointments table. The double-booking prevention is only in application logic. A concurrent request can bypass it. | `appointment.py` model, Alembic migration needed |

### Low Priority — SEO, A11y, DX

| # | Area | Issue | File(s) |
|---|------|-------|---------|
| 41 | A11y | Icon-only buttons (close, expand, minimize) in the Provider Approvals card have no `aria-label`. Screen readers will announce "button" with no context. | `ProviderApprovals.tsx` |
| 42 | A11y | The `TimeSlotPicker` renders slots as `<button>` elements without `aria-pressed` or `aria-selected` to communicate the selected state to screen readers. | `TimeSlotPicker` component |
| 43 | DX | `BookAppointment.tsx` contains inline Razorpay window type cast `(window as any).Razorpay`. Should be extracted to a typed helper `getWindowRazorpay()` with a proper type declaration. | `BookAppointment.tsx` |
| 44 | DX | `ai_chat.py` imports `re` inside the function body of `classify_intent()` instead of at the module top level. | `ai_chat.py` |
| 45 | DX | `admin.py` `get_reports()` is a 100-line function doing 8+ DB queries inline. Should be extracted to `AdminService.get_reports()` to maintain the service-layer pattern used elsewhere. | `admin.py` |
| 46 | SEO | The `LandingPage.tsx` has no `<meta>` tags for description, og:title, or og:image. Social sharing shows a blank preview. | `LandingPage.tsx` |
| 47 | Config | `ENABLE_PGVECTOR=false` is the default in `.env.example`. Every fresh deployment silently uses slow linear scan instead of the vector index. Default should be `true` with a clear note. | `.env.example` |
| 48 | Config | `KNOWLEDGE_FILES` tuple in `ai_chat_service.py` still has the path for `PROJECT-PRESENTATION-DOC.md` which was merged into README. Silently skipped (file doesn't exist), but still clutters logs. | `ai_chat_service.py` |
| 49 | Docker | `docker-compose.yml` does not specify healthchecks for the `backend` or `db` services. The `mcp` and `frontend` containers can start before the DB is ready, causing startup errors. | `docker-compose.yml` |
| 50 | Tests | There are zero automated tests in the project. No `pytest` tests for critical flows: payment verification, double-booking prevention, provider approval, loyalty point deduction. A single broken migration can silently break these. | `backend/tests/` (missing) |

### Sprint Order

**Sprint 1**: #1 (OAuth blank page), #2 (points field 0), #3 (booking scroll), #4 (reject button), #5 (RAG/chat API split), #6 (missing knowledge file)

**Sprint 2**: #7 (MCP enforcement), #8 (document type dropdown), #9 (identity proof), #10 (avatar picker), #11/#12 (approval page layout), #25 (JWT security)

**Sprint 3**: #26–#30 (input validations), #29 (past date booking), #38 (AI rate limit), #40 (DB unique constraint)

**Sprint 4**: #41–#50 (polish, a11y, DX, tests)

---

## 21. Cal.com-Inspired Feature Backlog

50 product ideas we can implement to take AppointEase to a higher level.

### Booking Experience

1. Booking links for every provider.
2. Team scheduling with round-robin assignment.
3. Collective scheduling across multiple hosts.
4. Instant booking with availability rules.
5. Buffer time before and after meetings.
6. Custom booking questions per service.
7. Conditional intake forms based on service type.
8. Reschedule links that preserve context.
9. Cancel links with structured reason capture.
10. Booking flows with branded confirmation pages.

### Calendar and Meetings

11. Two-way Google Calendar sync.
12. Two-way Microsoft Outlook Calendar sync.
13. Google Meet auto-link generation.
14. Microsoft Teams meeting auto-link generation.
15. Zoom meeting creation on booking.
16. Slack notification routing for bookings.
17. Webhook support for external automation.
18. iCal export for every confirmed booking.
19. Calendar conflict detection before checkout.
20. Read-only calendar overlays for busy times.

### Teams and Workflows

21. Multiple staff calendars under one provider account.
22. Shared scheduling pools for clinics or salons.
23. Assignment rules by specialization.
24. Booking approvals for high-value appointments.
25. Approval queues for concierge-style scheduling.
26. Internal notes visible only to staff.
27. Appointment handoff between team members.
28. Shared resources like rooms and equipment.
29. Workflow automations for reminders and follow-ups.
30. Booking reminders based on user preference.

### Customer Experience

31. Self-serve rescheduling with smart slot suggestions.
32. Smart waitlist for canceled slots.
33. Preferred time-of-day learning per customer.
34. Booking history timeline on customer dashboard.
35. One-click rebook from previous appointments.
36. Guest booking without account creation.
37. Multi-participant booking for group sessions.
38. Timezone-aware scheduling for remote services.
39. Personalized booking confirmation messages.
40. Personalized post-appointment summaries.

### Provider Experience

41. Provider booking page themes and branding.
42. Custom domains for premium providers.
43. Embedded booking widgets for external sites.
44. Availability templates by weekday and season.
45. Vacation mode with auto-reopen date.
46. Revenue and booking analytics for providers.
47. AI-powered bio and profile optimization.
48. AI-powered review reply suggestions.
49. Availability gap detection with recommended slots.
50. Premium insights dashboard with growth recommendations.

### Notes

- These are written to be implementation-ready enough for product planning.
- We can convert any item into an epic, a backend endpoint, or a UI screen next.

---

## 22. License

MIT
