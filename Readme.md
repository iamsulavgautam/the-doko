

#  DOKO APP — FULL SYSTEM ENGINEERING SPEC (v1)

---

# 0. DOCUMENT PURPOSE

This document defines the complete system architecture of **Doko App**, a content-first super app combining:

* Smart short-form news (Inshorts-style feed)
* Entertainment (video/audio)
* Utilities (calendar, forex, alerts)
* AI personalization engine
* Social engagement system
* Monetization (ads + sponsorships)

Built for:

> High engagement • Scalable architecture • Modular feature expansion

---

# 1. HIGH-LEVEL SYSTEM OVERVIEW

---

## 1.1 Core System Philosophy

* Feed-first product (swipe-based content consumption)
* AI-driven personalization
* Modular feature architecture
* High-performance caching layer
* Event-driven engagement tracking

---

## 1.2 SYSTEM ARCHITECTURE FLOW

```text
Flutter App (GetX UI Layer)
        ↓
REST API (Go API Gateway)
        ↓
Usecase Layer (Business Logic)
        ↓
Repository Layer (Abstraction)
        ↓
Infrastructure Layer
        ↓
PostgreSQL + Redis + External APIs
```

---

# 2. FRONTEND ARCHITECTURE (FLUTTER + GETX)

---

## 2.1 CORE PRINCIPLES

* Feature-based modular structure
* GetX pattern strictly followed:

  * Bindings → Controllers → Views
* Dependency injection via Bindings only
* No global service abuse
* Lazy route loading
* Reactive state via Rx variables

---

## 2.2 FRONTEND FOLDER STRUCTURE

```bash
lib/
├── main.dart

├── app/
│   ├── app.dart
│   ├── bindings/
│   │   └── initial_binding.dart
│   ├── routes/
│   │   ├── app_pages.dart
│   │   ├── app_routes.dart
│   │   └── route_guard.dart
│   └── middleware/
│       ├── auth_middleware.dart
│       └── role_middleware.dart

├── core/
│   ├── base/
│   │   ├── base_controller.dart
│   │   ├── base_repository.dart
│   │   ├── base_usecase.dart
│   │   └── base_model.dart
│
│   ├── config/
│   │   ├── env.dart
│   │   ├── app_config.dart
│   │   └── flavor_config.dart
│
│   ├── network/
│   │   ├── api_client.dart
│   │   ├── api_endpoints.dart
│   │   └── interceptors/
│   │       ├── auth_interceptor.dart
│   │       ├── logging_interceptor.dart
│   │       └── error_interceptor.dart
│
│   ├── storage/
│   │   ├── local_storage.dart
│   │   └── secure_storage.dart
│
│   ├── cache/
│   │   ├── cache_manager.dart
│   │   └── cache_policy.dart
│
│   ├── error/
│   │   ├── exceptions.dart
│   │   └── failures.dart
│
│   ├── services/
│   │   ├── analytics_service.dart
│   │   ├── notification_service.dart
│   │   └── connectivity_service.dart
│
│   ├── theme/
│   │   ├── app_theme.dart
│   │   ├── colors.dart
│   │   ├── typography.dart
│   │   └── spacing.dart
│
│   └── utils/
│       ├── constants.dart
│       ├── extensions.dart
│       ├── helpers.dart
│       └── validators.dart

├── shared/
│   ├── widgets/
│   │   ├── buttons/
│   │   ├── cards/
│   │   ├── loaders/
│   │   └── dialogs/
│   │
│   ├── components/
│   │   ├── ad_banner.dart
│   │   ├── video_player.dart
│   │   ├── swipe_story_card.dart
│   │   └── media_viewer.dart
│   │
│   ├── layouts/
│   │   ├── app_scaffold.dart
│   │   └── responsive_layout.dart
│   │
│   ├── mixins/
│   │   ├── pagination_mixin.dart
│   │   ├── loading_mixin.dart
│   │   └── error_mixin.dart
│   │
│   └── models/
│       ├── base_response.dart
│       └── pagination_model.dart

├── features/

│   ├── feed/
│   │   ├── bindings/
│   │   │   └── feed_binding.dart
│   │   ├── controllers/
│   │   │   └── feed_controller.dart
│   │   ├── views/
│   │   │   ├── feed_view.dart
│   │   │   └── story_detail_view.dart
│   │   ├── widgets/
│   │   │   ├── story_card.dart
│   │   │   ├── story_actions.dart
│   │   │   └── feed_loader.dart
│   │   ├── data/
│   │   │   ├── models/
│   │   │   │   └── story_model.dart
│   │   │   ├── datasources/
│   │   │   │   ├── feed_remote_ds.dart
│   │   │   │   └── feed_local_ds.dart
│   │   │   └── repositories/
│   │   │       └── feed_repository_impl.dart
│   │   └── domain/
│   │       ├── entities/
│   │       │   └── story.dart
│   │       ├── repositories/
│   │       │   └── feed_repository.dart
│   │       └── usecases/
│   │           ├── get_feed_usecase.dart
│   │           └── track_story_usecase.dart

│   ├── news/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── views/
│   │   ├── widgets/
│   │   ├── data/
│   │   └── domain/

│   ├── entertainment/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── views/
│   │   ├── widgets/
│   │   ├── data/
│   │   └── domain/

│   ├── calendar/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── views/
│   │   └── data/

│   ├── finance/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── views/
│   │   ├── data/
│   │   └── domain/

│   ├── engagement/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── views/
│   │   ├── widgets/
│   │   └── data/

│   ├── interactive/
│   ├── media_social/
│   ├── social_emotional/
│   └── content_expansion/

├── l10n/
│   ├── app_en.arb
│   ├── app_ne.arb
│   ├── app_hi.arb
│   └── intl_utils.yaml

├── gen/
│   ├── assets.gen.dart
│   ├── colors.gen.dart
│   ├── fonts.gen.dart
│   └── l10n/
│       └── intl_messages_all.dart
```


---

## 2.3 GETX FLOW RULE

```text
Route → Binding → Controller → Repository → API → Backend
```

Each feature MUST contain:

* Binding (DI layer)
* Controller (state + logic)
* Repository (data abstraction)
* Views (UI layer)

---

# 3. FEED SYSTEM (CORE PRODUCT ENGINE — INSHORTS STYLE)

---

## 3.1 FEED DESIGN PRINCIPLE

> One card at a time + swipe navigation + ultra-short content

### NOT:

* article list `✕`
* blog feed `✕`
* timeline `✕`

### IS:

* swipe-based story cards `✓`
* full-screen consumption `✓`
* dopamine-driven ranking `✓`

---

## 3.2 FEED UI BEHAVIOR

* Vertical swipe (PageView)
* One story per screen
* Preload next 3 cards
* Cache previous 5 cards
* Smooth animation transitions

---

## 3.3 STORY CARD MODEL

```json
{
  "id": "uuid",
  "title": "Nepal introduces new budget policy",
  "summary": "Government increased infrastructure spending by 12%...",
  "image": "cdn_url",
  "category": "politics",
  "source": "BBC",
  "type": "news | video | audio",
  "reading_time": "6-10 sec",
  "published_at": "timestamp"
}
```

---

## 3.4 FEED RULES

* Summary: max 60–90 words
* Single headline per card
* Visual-first (image optional but recommended)
* No long article body
* Optional “read more” expansion

---

## 3.5 FEED USER ACTIONS

* Like `♥`
* Dislike `✖`
* Share `↗`
* Save `⌖`
* View (tracked automatically)

---

# 4. FEED API DESIGN

---

## 4.1 MAIN FEED API

```http
GET /api/v1/feed?cursor={cursor}
```

### Response:

```json
{
  "next_cursor": "xyz123",
  "items": [
    {
      "id": "uuid",
      "title": "Breaking News",
      "summary": "Short summary...",
      "image": "cdn_url",
      "category": "news",
      "score": 0.92
    }
  ]
}
```

---

## 4.2 CONTENT API

```http
GET /api/v1/content/{id}
GET /api/v1/content?category=sports
```

---

## 4.3 ENGAGEMENT EVENTS

```http
POST /api/v1/event/view
POST /api/v1/event/skip
POST /api/v1/event/share
```

---

## 4.4 REACTIONS

```http
POST /api/v1/reaction
```

---

## 4.5 ADS FEED

```http
GET /api/v1/ads/feed
```

---

# 5. FEED RECOMMENDATION ENGINE (CORE INTELLIGENCE)

---

## 5.1 SCORING MODEL

```text
Final Score =
  (User Interest Match × 0.45)
+ (Engagement Rate × 0.25)
+ (Recency Score × 0.20)
+ (Trending Boost × 0.10)
```

---

## 5.2 USER INTEREST VECTOR

Stored per user:

```json
{
  "politics": 0.9,
  "sports": 0.7,
  "tech": 0.85
}
```

Stored in Redis:

```text
user_vector:{user_id}
```

---

## 5.3 FEED GENERATION FLOW

```text
1. Fetch candidate content
2. Filter by language/region
3. Apply ranking model
4. Sort by score
5. Cache result in Redis
6. Serve to user
```

---

## 5.4 TRENDING BOOST SYSTEM

* 0–1 hour → high boost
* 1–6 hours → medium boost
* 6–24 hours → decay
* > 24 hours → low priority

---

# 6. BACKEND ARCHITECTURE (GO CLEAN ARCHITECTURE)

---

## 6.1 STRUCTURE

```bash
backend/
├── cmd/server/main.go
├── internal/
│   ├── config/
│   ├── domain/
│   ├── repository/
│   ├── usecase/
│   ├── delivery/http/
│   ├── infrastructure/
│   └── services/
├── pkg/
└── scripts/
```

---

## 6.2 LAYER RESPONSIBILITY

* Domain → Entities
* Repository → DB abstraction
* Usecase → Business logic
* Delivery → HTTP handlers
* Infrastructure → DB/Redis/APIs

---

## 6.3 REQUEST FLOW

```text
Handler
 → Middleware (JWT/Auth)
   → Usecase
     → Repository
       → DB / Redis / External APIs
```

---

# 7. DATABASE DESIGN (POSTGRESQL)

---

## 7.1 USERS

```sql
users (
  id UUID PRIMARY KEY,
  name TEXT,
  email TEXT UNIQUE,
  phone TEXT UNIQUE,
  password_hash TEXT,
  avatar TEXT,
  language TEXT,
  created_at TIMESTAMP
)
```

---

## 7.2 CONTENT

```sql
contents (
  id UUID PRIMARY KEY,
  title TEXT,
  summary TEXT,
  body TEXT,
  type TEXT,
  source TEXT,
  category_id UUID,
  media_url TEXT,
  thumbnail TEXT,
  published_at TIMESTAMP
)
```

---

## 7.3 CATEGORIES

```sql
categories (
  id UUID PRIMARY KEY,
  name TEXT,
  slug TEXT
)
```

---

## 7.4 REACTIONS

```sql
reactions (
  id UUID PRIMARY KEY,
  user_id UUID,
  content_id UUID,
  type TEXT,
  created_at TIMESTAMP
)
```

---

## 7.5 FEED EVENTS

```sql
feed_events (
  id UUID PRIMARY KEY,
  user_id UUID,
  content_id UUID,
  event_type TEXT,
  dwell_time INT,
  created_at TIMESTAMP
)
```

---

## 7.6 ADS

```sql
ads (
  id UUID PRIMARY KEY,
  title TEXT,
  media_url TEXT,
  target_url TEXT,
  impressions INT,
  clicks INT
)
```

---

# 8. REDIS ARCHITECTURE

---

## 8.1 USE CASES

* Feed caching
* Session storage
* Trending data
* Rate limiting

---

## 8.2 KEYS

```text
feed:user:{id}
trend:global
session:{user_id}
rate_limit:{ip}
```

---

# 9. AUTH SYSTEM

---

## 9.1 FLOW

* Login via email/phone/OAuth
* JWT issued

---

## 9.2 TOKENS

| Token   | Duration | Storage        |
| ------- | -------- | -------------- |
| Access  | 15 min   | memory         |
| Refresh | 30 days  | secure storage |

---

## 9.3 ENDPOINTS

```http
POST /auth/login
POST /auth/register
POST /auth/refresh
POST /auth/logout
```

---

# 10. CMS SYSTEM

---

## FEATURES

* Content upload
* Category tagging
* Scheduling
* Ads management
* Analytics dashboard

---

## ENDPOINTS

```http
POST /admin/content
PUT /admin/content/{id}
DELETE /admin/content/{id}
```

---

# 11. NOTIFICATION SYSTEM

---

* Firebase Cloud Messaging
* Breaking news alerts
* Engagement reminders

---

# 12. ANALYTICS SYSTEM

---

Tracks:

* CTR
* dwell time
* retention
* engagement rate

Pipeline:

```text
App → Event API → Queue → Analytics Service → DB
```

---

# 13. DEPLOYMENT ARCHITECTURE

---

## STACK

* Go backend
* PostgreSQL
* Redis
* CDN for media
* Dockerized services

---

## FLOW

```text
Flutter App
   ↓
Go API Server
   ↓
PostgreSQL + Redis
```

---

## SCALING

* Horizontal backend scaling
* Redis caching layer
* Load balancer
* CDN optimization

---

# 14. SECURITY LAYER

---

* JWT authentication
* Rate limiting
* Input validation
* SQL injection protection
* CORS policies
* API throttling

---

