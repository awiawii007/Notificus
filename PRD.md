# Notificus — Product Requirements Document

> **Version:** 1.0 | **Date:** 2026-04-09 | **Status:** Draft | **Author:** Product Team

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Vision & Mission](#3-vision--mission)
4. [Target Users & Personas](#4-target-users--personas)
5. [Goals & Success Metrics](#5-goals--success-metrics)
6. [Product Scope](#6-product-scope)
7. [User Journey & Flow](#7-user-journey--flow)
8. [Feature Requirements](#8-feature-requirements)
9. [System Architecture](#9-system-architecture)
10. [Safety Architecture — Anti-Ban Strategy](#10-safety-architecture--anti-ban-strategy)
11. [Data Models](#11-data-models)
12. [Third-Party Integrations](#12-third-party-integrations)
13. [Privacy & Legal Considerations](#13-privacy--legal-considerations)
14. [Monetization Strategy](#14-monetization-strategy)
15. [Go-To-Market Strategy](#15-go-to-market-strategy)
16. [Milestones & Phasing](#16-milestones--phasing)
17. [Risks & Mitigations](#17-risks--mitigations)
18. [Open Questions](#18-open-questions)
- [Appendix A — AI Analysis Prompt Template](#appendix-a--ai-analysis-prompt-template)
- [Appendix B — Tech Stack Summary](#appendix-b--tech-stack-summary)
- [Appendix C — How the Share Sheet Works](#appendix-c--how-the-share-sheet-works)

---

## 1. Executive Summary

**App Name:** Notificus *(formerly working title: Execify)*
**Tagline:** "Stop Saving. Start Doing."

Notificus is an AI-powered "Save & Actually Use" mobile application that bridges the intent-to-action gap for social media content consumers. Users share videos from TikTok, Instagram Reels, YouTube Shorts, and Twitter/X directly to the app via the native OS share sheet. The backend fetches and analyzes the video content, uses AI to generate a concise summary, a practical getting-started guide, and a viral content analysis. It then sends smart, contextual push notification reminders that prompt users to actually try or implement what they watched.

**Core Flow:**
1. User encounters an interesting video on any social platform
2. User taps "Share" → selects Notificus
3. Backend receives the URL, downloads the video in a safety-isolated container
4. AI pipeline transcribes audio, analyzes frames, and generates structured insights
5. Smart reminder is scheduled and delivered at the optimal moment

**Version:** 1.0 | **Date:** 2026-04-09

---

## 2. Problem Statement

### The "Save Graveyard" Problem

Every major social platform offers a "Save" or "Bookmark" feature. Users tap it enthusiastically — and then never return. Instagram's Saved Posts, TikTok's Favourites, YouTube's Watch Later, and browser bookmarks are all virtual graveyards of good intentions.

> *"I saved 200 TikToks about AI tools I want to try. I have tried zero of them."*

This is not a content discovery problem. Users find great content. It is an **intent-to-action conversion problem**. The gap between saving a piece of content and actually doing something with it is enormous, and no existing tool bridges it effectively.

### Why Existing Tools Fail

| Tool | What It Does | Why It Fails This Use Case |
|---|---|---|
| **Readwise** | Resurfaces saved text highlights | No video support; reminds you to *read*, not to *act* |
| **Pocket / Matter** | Read-it-later for articles and podcasts | No short-form video; no actionable reminders |
| **Platform Native Bookmarks** | Saves content in-app | No AI analysis; no reminders; buried in platform UI |
| **Notion AI / Save to Notion** | Web content clipping | No video analysis; no proactive follow-up |
| **Recall.ai** | Summarizes YouTube videos | Single platform; no reminder/action system |

### The Specific Pain

The core insight is behavioral: people save content with genuine motivation ("I want to try this AI tool"), but without a structured external trigger, that motivation decays within hours. Notificus acts as that external trigger — a knowledgeable friend who watched the video with you, summarized it, and then texted you three days later: *"Hey, remember that Cursor AI tutorial? Here's step one. Takes 5 minutes."*

---

## 3. Vision & Mission

### Vision

A world where every piece of content someone finds inspiring or useful actually leads to a meaningful action in their life.

### Mission

To be the bridge between content consumption and real-world execution — by turning passive saves into active reminders backed by AI-powered analysis.

### Elevator Pitch

*"Notificus is like having a personal assistant who watches every video you want to learn from, summarizes it into actionable steps, and reminds you at the right time to actually do it. Instead of building a graveyard of saved content, you build a track record of things you've tried."*

---

## 4. Target Users & Personas

### 🧑‍💻 Persona 1: The Curious Builder

| Attribute | Detail |
|---|---|
| **Age** | 24–38 |
| **Role** | Developer, indie hacker, startup founder |
| **Behavior** | Consumes heavy volumes of AI/tech content on TikTok and YouTube Shorts; saves dozens of tutorials weekly; rarely executes because of context switching |
| **Motivation** | Stay ahead of the curve; discover and ship new tools quickly |
| **Pain** | "I watch five 'you should try this AI tool' videos per day. By the time I sit down to code, I've forgotten all of them." |
| **Willingness to Pay** | High — $8–15/month if it demonstrably saves time or helps them ship faster |

### 🎓 Persona 2: The Ambitious Learner

| Attribute | Detail |
|---|---|
| **Age** | 18–30 |
| **Role** | Student, junior professional, self-taught learner |
| **Behavior** | Uses TikTok and Instagram as informal learning platforms; saves educational content compulsively; often overwhelmed by the backlog |
| **Motivation** | Skill up, land a better job, prove competence |
| **Pain** | "I have a whole folder of 'learn Python' videos. I've watched them all once and done nothing." |
| **Willingness to Pay** | Moderate — $5–8/month; price-sensitive but will pay if value is clear |

### 📊 Persona 3: The Content Strategist

| Attribute | Detail |
|---|---|
| **Age** | 28–45 |
| **Role** | Marketer, social media manager, content creator |
| **Behavior** | Monitors viral content daily for strategic insight; wants to understand *why* things go viral, not just what they contain |
| **Motivation** | Replicate viral patterns; stay ahead of trends; produce better-performing content |
| **Pain** | "I see a video with 10M views and I can't figure out what made it blow up. I need a system." |
| **Willingness to Pay** | High — $15–30/month for team access and export features |

---

## 5. Goals & Success Metrics

### Business Goals

1. Reach product-market fit within 6 months of public launch
2. Achieve $10K MRR within 12 months
3. Establish Notificus as the default tool for "acting on saved content" in the developer/creator community

### OKRs

**OKR 1 — Drive Core Engagement**
- **Objective:** Users find Notificus indispensable for turning saved content into action
- **KR1:** 40% of users share at least 5 videos in their first 30 days
- **KR2:** 30% of delivered reminders result in a user-confirmed "action taken"
- **KR3:** D30 retention ≥ 25%

**OKR 2 — Grow the User Base**
- **Objective:** Build a meaningful audience of early adopters
- **KR1:** 10,000 registered users by end of Month 4
- **KR2:** 500 paying subscribers by end of Month 6
- **KR3:** Net Promoter Score (NPS) ≥ 45 among weekly active users

**OKR 3 — Operate Sustainably**
- **Objective:** Keep unit economics healthy at scale
- **KR1:** Cost per analyzed video ≤ $0.10
- **KR2:** Gross margin ≥ 60% at 1,000 paying users
- **KR3:** < 2% monthly churn on Pro tier

### ⭐ North Star Metric

**"Actions Taken"** — the number of times per week a user taps "I tried this" or confirms completing a reminder-prompted action. This metric captures both product value and behavior change.

---

## 6. Product Scope

### ✅ In Scope — V1 (MVP)

- iOS and Android mobile app with native share sheet integration
- URL ingestion from TikTok, Instagram Reels, YouTube Shorts, Twitter/X
- Backend video download pipeline (yt-dlp in isolated container)
- Audio transcription via OpenAI Whisper
- AI analysis: content type classification, topic extraction, getting-started steps
- Viral analysis (hook, emotion, spread mechanism)
- Single smart push notification reminder per content item
- Basic content library (list of saved items with summaries)
- User onboarding flow (3 screens)
- Free and Pro tier with Stripe billing

### 🔜 In Scope — V2

- Editable reminders (change time, snooze, reschedule)
- Multiple reminders per item (Day 1, Day 3, Day 7 sequence)
- Feedback and learning loop ("Was this useful?" → adjusts future reminders)
- Team/shared content library
- CSV/Notion export of content summaries
- Long-form YouTube video support (chapters, timestamps)
- WhatsApp / Telegram bot interface as alternative input method

### ❌ Out of Scope — V1

- Web browser extension
- Desktop app
- Any video hosting or social publishing features
- Public content feed or social features
- Podcast or audio-only content analysis
- Integration with Notion, Obsidian, or other PKM tools

---

## 7. User Journey & Flow

### Primary Flow: Share a Tutorial Video

```
User watches TikTok about "How to use Cursor AI"
        │
        ▼
User taps Share → selects "Notificus" from share sheet
        │
        ▼
App receives URL (e.g. https://vm.tiktok.com/XXXXX)
        │
        ▼
App shows "Saving..." confirmation screen
        │
        ▼
Backend: URL sent to job queue
        │
        ▼
Worker: Resolve redirect → check content cache
        │
    ┌───┴───┐
  Cache    No cache
   Hit      │
    │       ▼
    │   Download video (yt-dlp via residential proxy)
    │       │
    │       ▼
    │   Extract audio + sample frames (ffmpeg)
    │       │
    │       ▼
    │   Transcribe audio (Whisper API)
    │       │
    │       ▼
    │   Analyze frames (GPT-4o Vision / Gemini)
    │       │
    │       ▼
    └──► Master Analysis (GPT-4o) → JSON output
                │
                ▼
        Store result in DB + cache
                │
                ▼
        Schedule smart push reminder
                │
                ▼
        Push notification delivered
        "Ready to try Cursor AI? Here's step 1 (5 min)."
                │
                ▼
        User taps → opens Notificus
                │
                ▼
        Content detail screen: Summary + Steps + Viral Analysis
                │
                ▼
        User marks "I tried this" ✅
```

### Secondary Flow: Non-Tutorial / Viral Content

When the AI classifies the content as entertainment, meme, or non-instructional:

1. Summary focuses on *why it went viral* (hook, emotion, spread mechanism)
2. Getting-started steps are replaced with "Creator Insights" (e.g., "This used a pattern-interrupt hook in the first 1.5 seconds")
3. Reminder message is framed for the content strategist persona: *"Remember that viral meme format? Here's how to use it in your next post."*

### Fallback Flow: Link Cannot Be Resolved

```
Backend fails to download video
        │
        ▼
Push notification: "We couldn't access this video automatically"
        │
        ▼
User taps → prompted to share the video file directly (mp4)
        │
    ┌───┴────────────────────┐
   User shares file      User ignores
        │                    │
        ▼                    ▼
   Pipeline continues   Item archived
   from Step 3          with "unresolved" status
```

---

## 8. Feature Requirements

### F1: Share Extension / Intent Receiver (P0)

**Description:** Native OS integration that allows users to share URLs and video files from any app directly to Notificus.

**Requirements:**
- Android: `intent-filter` for `text/plain` and `video/*` MIME types
- iOS: Share Extension target accepting `NSExtensionActivationSupportsWebURL` and `NSExtensionActivationSupportsMovie`
- App receives payload and immediately dispatches a job to the backend queue
- Confirmation UI shown within 500ms of share action
- Works entirely offline-to-queue (job is queued even with poor connectivity)

**Acceptance Criteria:**
- ✅ App appears in share sheet on a fresh install (iOS and Android)
- ✅ Sharing a TikTok link shows "Saved to Notificus" confirmation in < 1s
- ✅ Sharing a video file from Files app queues a download job correctly
- ✅ Duplicate URL shared within 24 hours is deduplicated and shows "Already saved"

---

### F2: Video Analysis Pipeline Backend (P0)

**Description:** The core backend system that processes shared content from URL to structured AI output.

**Sub-features:**

| Sub-feature | Priority | Description |
|---|---|---|
| F2.1 URL Resolution | P0 | Resolve short links, extract canonical video ID |
| F2.2 Cache Lookup | P0 | Check if video has been analyzed before |
| F2.3 Video Download | P0 | yt-dlp in isolated container via residential proxy |
| F2.4 Media Extraction | P0 | ffmpeg for audio stream + key frame sampling |
| F2.5 Audio Transcription | P0 | OpenAI Whisper for speech-to-text |
| F2.6 Frame Analysis | P0 | GPT-4o Vision / Gemini for visual context |
| F2.7 Master Analysis | P0 | GPT-4o synthesis into structured JSON output |
| F2.8 Storage | P0 | Store result in PostgreSQL; cache in Redis |
| F2.9 Notification Trigger | P0 | Dispatch push notification after analysis complete |

**Requirements:**
- End-to-end processing time ≤ 90 seconds for videos under 3 minutes
- Video files deleted from storage within 24 hours of processing
- Audio files deleted immediately after transcription
- Failed jobs retried up to 3 times with exponential backoff
- Worker is stateless and horizontally scalable

**Acceptance Criteria:**
- ✅ A valid TikTok URL produces a structured JSON output within 90s
- ✅ A previously analyzed video returns from cache within 2s
- ✅ Failed download triggers graceful degradation (user notified)
- ✅ Video binary not present in storage > 24h after processing

---

### F3: Smart Reminder Engine (P0)

**Description:** Schedules and delivers contextual push notifications that prompt users to act on saved content.

**Requirements:**
- Default reminder schedule: Day 1 after analysis completion
- Reminder message uses AI-generated content (from `reminder_message` field)
- Message is actionable: includes the tool name, first step, and estimated time
- Respects user notification preferences (time-of-day window)
- Do-Not-Disturb window: 10pm–8am local time by default

**Acceptance Criteria:**
- ✅ Push notification delivered within ±10 minutes of scheduled time
- ✅ Notification body matches AI-generated `reminder_message` field
- ✅ Tapping notification deep-links to correct content item
- ✅ User can dismiss reminder without opening app
- ✅ No reminders sent outside user's active hours window

---

### F4: Content Library / Dashboard (P1)

**Description:** In-app list view of all saved content items with status indicators.

**Requirements:**
- List view with thumbnail, title, topic tag, and status (Pending / Ready / Tried)
- Filter by content type (Tutorial / Viral Analysis / Unresolved)
- Tap to open content detail screen (summary, steps, viral analysis, reminder info)
- Swipe-to-delete
- Search by keyword

**Acceptance Criteria:**
- ✅ All saved items appear in library within 5 seconds of app open
- ✅ Filtering by content type shows correct subset
- ✅ Content detail screen displays all AI-generated fields
- ✅ "I tried this" action updates item status to "Tried" ✅

---

### F5: Onboarding Flow (P0)

**Description:** First-run experience explaining the app's value and requesting notification permission.

**Requirements:**
- 3-screen onboarding:
  1. **Welcome:** "Stop Saving. Start Doing." + value prop
  2. **How it works:** Share → Analyze → Remind (visual diagram)
  3. **Permission request:** Push notifications (required for core value)
- Skip allowed (but gently discouraged)
- Permission denied state handled gracefully with "You can enable this in Settings"

**Acceptance Criteria:**
- ✅ New user sees onboarding on first launch
- ✅ Onboarding not shown on subsequent launches
- ✅ Notification permission prompt appears on screen 3
- ✅ User who skips can still use the app (degraded reminder experience flagged in settings)

---

### F6: Viral Analysis Mode (P1)

**Description:** For non-tutorial content, provides structured analysis of why the content went viral.

**Requirements:**
- Triggered automatically when `content_type` is not `tutorial` or `product_demo`
- Output includes: hook analysis, emotion triggered, visual/audio pattern, spread mechanism
- Formatted as "Creator Insights" in the content detail UI
- Available to Pro tier users for export (Markdown / plain text)

**Acceptance Criteria:**
- ✅ Viral analysis fields populated for entertainment/meme content
- ✅ Creator Insights tab visible in content detail screen
- ✅ Pro users can export insights as Markdown
- ✅ Free users see teaser with "Upgrade to Pro" CTA

---

### F7: Feedback & Learning Loop (P1)

**Description:** Collects user feedback on reminder quality to improve future scheduling and messaging.

**Requirements:**
- "Was this reminder helpful?" prompt after user opens content from notification
- Binary thumbs up/down + optional free-text
- Feedback stored and associated with content item and analysis result
- V2: feedback used to adjust reminder delay for similar content types

**Acceptance Criteria:**
- ✅ Feedback prompt appears once per content item
- ✅ Response stored in database with timestamp
- ✅ Aggregate feedback visible in admin dashboard
- ✅ User can submit feedback without it blocking navigation

---

## 9. System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        MOBILE APP (React Native)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │Share Extension│  │Content Library│  │  Notification Handler  │ │
│  │(iOS/Android) │  │  Dashboard   │  │   (Deep Link Router)   │ │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬───────────┘ │
└─────────┼─────────────────┼───────────────────────┼─────────────┘
          │ HTTPS/REST       │ HTTPS/REST             │ FCM / APNs
          ▼                  ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                     API GATEWAY (Node.js + Fastify)              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────────┐ │
│  │ Auth Service│  │Content API  │  │   Reminder Scheduler     │ │
│  │  (JWT)      │  │  (CRUD)     │  │   (BullMQ + Redis)       │ │
│  └─────────────┘  └──────┬──────┘  └──────────────────────────┘ │
└──────────────────────────┼──────────────────────────────────────┘
                           │ Job Queue (BullMQ)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  VIDEO PROCESSING WORKERS (AWS ECS Fargate)      │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              Safety-Isolated Download Container             │  │
│  │  yt-dlp → ffmpeg → audio extraction → frame sampling       │  │
│  │  (No direct internet; routed via Residential Proxy Pool)    │  │
│  └────────────────────────────────────────────────────────────┘  │
│                           │                                       │
│                    ┌──────▼──────┐                                │
│                    │  AI Pipeline │                                │
│                    │             │                                 │
│               ┌────┴────┐  ┌────┴────┐                           │
│               │ Whisper │  │ GPT-4o  │                           │
│               │(Audio)  │  │(Vision) │                           │
│               └────┬────┘  └────┬────┘                           │
│                    └──────┬──────┘                                │
│                           │                                       │
│                    ┌──────▼──────┐                                │
│                    │  GPT-4o     │                                 │
│                    │  Master     │                                 │
│                    │  Analysis   │                                 │
│                    └──────┬──────┘                                │
└───────────────────────────┼──────────────────────────────────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
     ┌────────────┐  ┌────────────┐  ┌──────────┐
     │ PostgreSQL │  │   Redis    │  │  AWS S3  │
     │(Supabase)  │  │  (Cache)   │  │(Temp vid)│
     └────────────┘  └────────────┘  └──────────┘
```

### Video Processing Pipeline — Detailed Steps

**Step 1: URL Resolution + Cache Check**
- Resolve short-link redirects (e.g., `vm.tiktok.com/XXXXX` → canonical URL)
- Extract platform identifier and video ID
- Query `content_cache` table by `(platform, video_id)`
- Cache hit → skip to Step 7 (storage & notification)
- Cache miss → proceed to Step 2

**Step 2: Video Download (Safety-Isolated Container)**
- Spin up ephemeral ECS Fargate task with no persistent storage
- Route all outbound requests through residential proxy (Bright Data / Oxylabs)
- Execute `yt-dlp` with humanized config (see Layer 3 in Section 10)
- Download video to `/tmp` in container (never to persistent volume)
- Upload raw video to AWS S3 with 24-hour TTL lifecycle policy
- Container terminated after upload

**Step 3: Media Extraction (ffmpeg)**
- Extract audio stream as 16kHz mono WAV (optimized for Whisper)
- Sample key frames: 1 frame per 5 seconds, max 20 frames
- Upload audio and frames to S3 (24-hour TTL)
- Delete video binary from S3 immediately after extraction

**Step 4: Audio Transcription (Whisper)**
- Send WAV file to OpenAI `whisper-1` API
- Receive full transcript with word-level timestamps
- Store transcript in `content_items.transcript` (text, not binary)
- Delete audio file from S3 immediately after transcription complete

**Step 5: Frame Analysis (GPT-4o Vision / Gemini)**
- Send up to 10 sampled frames (base64 encoded) to vision model
- Prompt: "Describe what you see in this social media video frame. Note any text overlays, on-screen tools, UI elements, product demos, or visual demonstrations."
- Aggregate frame descriptions into a `visual_context` string
- Delete frame files from S3 after analysis

**Step 6: Master Analysis (GPT-4o)**
- Combine transcript + visual_context + platform + caption/hashtags
- Execute full analysis prompt (see Appendix A)
- Parse and validate JSON response against schema
- Retry up to 2 times if JSON is invalid or fields are missing

**Step 7: Storage & Notification**
- Write structured result to `content_items` table
- Write to `content_cache` table (platform, video_id, hash, result)
- Schedule reminder job in BullMQ for `suggested_reminder_delay_days`
- Send push notification via OneSignal: "Your summary is ready"
- Emit analytics event to PostHog

**Fallback F1: Download Failed**
- Log failure reason (403, 429, bot detection, geo-block)
- Increment failure counter for IP (triggers proxy rotation)
- Retry up to 3 times with different proxy IP
- After 3 failures: mark job as `failed`, send user notification asking for manual video upload

**Cost Estimate Per Video**
- Whisper transcription (~3 min audio): ~$0.018
- GPT-4o Vision (10 frames): ~$0.02–0.04
- GPT-4o Master Analysis (~2K tokens in, ~500 out): ~$0.015–0.025
- Total per video: **$0.03–$0.10**

---

## 10. Safety Architecture — Anti-Ban Strategy

> ⚠️ **This is the most critical operational section.** Platform bans on the backend would immediately halt all core functionality. Defense must be multi-layered.

---

### Layer 1 — Architecture Isolation

The single most important safety decision: **all platform interaction happens on the backend only**.

**What IS in the mobile app (store-reviewed):**
- ✅ Share extension (receives URL or file from OS)
- ✅ Push notification handler
- ✅ Content library UI
- ✅ Authentication and user profile
- ✅ Stripe payment flow

**What is NOT in the mobile app:**
- ❌ yt-dlp or any download library
- ❌ Any direct HTTP requests to TikTok, Instagram, or YouTube
- ❌ Any video processing logic
- ❌ Any proxy configuration
- ❌ Any web scraping code

**Why this matters:**
- App Store review cannot flag download logic that doesn't exist in the app
- If the backend gets IP-banned, the app itself is unaffected
- Platform legal notices would target the company/backend, not the app listing
- Users are never exposed to platform ToS violations

---

### Layer 2 — Residential Proxy Rotation

```
                   ┌──────────────────────────────────┐
                   │          Proxy Manager            │
                   │  (Bright Data / Oxylabs)          │
                   │                                   │
                   │  Pool: 100+ residential IPs       │
                   │  Geographic distribution:         │
                   │    USA: 30% | EU: 30%             │
                   │    Asia: 25% | Other: 15%         │
                   └──────────────┬───────────────────┘
                                  │ rotate IP per request
              ┌───────────────────┼────────────────────┐
              ▼                   ▼                    ▼
        US Residential      DE Residential      SG Residential
        IP: x.x.x.1         IP: x.x.x.2        IP: x.x.x.3
              │                   │                    │
              └───────────────────┼────────────────────┘
                                  │
                        ┌─────────▼──────────┐
                        │  Platform Request   │
                        │  (TikTok/IG/YT/X)  │
                        └────────────────────┘
```

**Proxy strategy:**
- Rotate IP on every request — never reuse the same IP for consecutive fetches
- Geo-target: match proxy country to likely video audience country when known
- Auto-retire IPs that receive 429 or 403 responses
- Maintain a "cool-down" list: retired IPs re-enter pool after 24 hours
- Cost: approximately $3–7/GB of proxied traffic

---

### Layer 3 — Request Humanization

All downloads use a heavily configured yt-dlp instance designed to mimic human browser behavior:

```yaml
# yt-dlp-config.yaml
user_agent: "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148"
sleep_interval: 2        # seconds between requests
max_sleep_interval: 8    # random jitter up to 8s
rate_limit: "500K"       # throttle download speed to 500KB/s
concurrent_fragment_downloads: 1  # no parallel fragments
retries: 3
fragment_retries: 3
socket_timeout: 30
no_check_certificates: false
add_headers:
  - "Accept-Language: en-US,en;q=0.9"
  - "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"
  - "DNT: 1"
```

---

### Layer 4 — Request Rate Limiting Per Platform

Hard limits enforced at the job queue level (not per worker):

| Platform | Max Fetches/Hour/IP | Global Concurrent Downloads |
|---|---|---|
| TikTok | 30 | 10 |
| Instagram | 20 | 10 |
| YouTube | 100 | 10 |
| Twitter/X | 25 | 10 |

Queue logic: if a platform's hourly limit is reached for all available IPs, jobs for that platform are paused and retried after the next rotation window.

---

### Layer 5 — Platform API Priority

Use official APIs wherever possible; fall back to yt-dlp only when necessary.

**YouTube:**
1. YouTube Data API v3 (transcripts via captions API, metadata, thumbnails) — **primary**
2. yt-dlp — **fallback** (if caption API unavailable or not a Shorts/standard video)

**TikTok:**
1. TikTok Display API (if app is approved) — **primary**
2. TikTok oEmbed API (metadata + thumbnail only) — **metadata fallback**
3. yt-dlp — **full content fallback**

**Instagram:**
1. Instagram oEmbed API (public content metadata) — **primary for metadata**
2. Meta Graph API (if business account permissions granted) — **secondary**
3. yt-dlp — **full content fallback**

**Twitter/X:**
1. Twitter API v2 (tweet text, metadata) — **primary for text content**
2. yt-dlp — **video download fallback**

---

### Layer 6 — Content Caching / Deduplication

Before any download attempt, check if the video has already been analyzed:

```sql
-- Cache lookup query
SELECT 
    cc.analysis_result,
    cc.created_at,
    cc.cache_hits
FROM content_cache cc
WHERE cc.platform = $1
  AND cc.video_id = $2
  AND cc.created_at > NOW() - INTERVAL '90 days'
ORDER BY cc.created_at DESC
LIMIT 1;

-- On cache hit: increment counter
UPDATE content_cache 
SET cache_hits = cache_hits + 1
WHERE platform = $1 AND video_id = $2;
```

**Cache hit rate target:** > 40% (as platform grows, popular videos are shared by many users)

**Benefit:** Every cache hit eliminates a platform request entirely, reducing both ban risk and API costs.

---

### Layer 7 — Legal Positioning

**App Store description — what to say:**
> "Notificus analyzes videos you share with it to create summaries and reminders. Share a link to any public video and we'll help you actually take action on what you watched."

**What NOT to say in any public description:**
- ❌ "Download TikTok/Instagram videos"
- ❌ "Save videos from social media"
- ❌ "Bypass platform restrictions"

**ToS requirements:**
- Notificus ToS must clearly state: "You may only share links to content you have the right to analyze. We do not store or redistribute video content."
- Privacy policy must disclose: AI analysis, transient video storage (< 24hr), data minimization
- Include a DMCA takedown mechanism

**Legal action buffer:**
- LLC incorporation in a jurisdiction with strong fair use protections (US)
- "Personal productivity tool" positioning — analysis is for the user's own benefit, not redistribution
- Videos deleted within 24 hours — no permanent copy retained
- Consult IP attorney before launch

---

### Layer 8 — Graceful Degradation

When full analysis is not possible, the app degrades gracefully rather than failing:

| Mode | Triggers When | What User Gets |
|---|---|---|
| **Full Analysis** | Download + transcription + vision all succeed | Complete summary, steps, viral analysis, smart reminder |
| **Partial Analysis** | Download succeeds, vision fails | Transcript-based summary only; reminder still scheduled |
| **Link-Only Mode** | Download fails after 3 retries | URL saved, thumbnail from oEmbed, user-editable note field |
| **User-Provided Transcript** | User pastes transcript manually | Full analysis with user transcript; no video download attempted |

---

## 11. Data Models

### `users` table

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               VARCHAR(255) UNIQUE NOT NULL,
    display_name        VARCHAR(100),
    timezone            VARCHAR(50) DEFAULT 'UTC',
    notification_window_start TIME DEFAULT '08:00',
    notification_window_end   TIME DEFAULT '22:00',
    tier                VARCHAR(20) DEFAULT 'free' CHECK (tier IN ('free', 'pro', 'team')),
    stripe_customer_id  VARCHAR(255),
    monthly_usage_count INTEGER DEFAULT 0,
    usage_reset_at      TIMESTAMPTZ DEFAULT date_trunc('month', NOW()) + INTERVAL '1 month',
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### `content_items` table

```sql
CREATE TABLE content_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    cache_id            UUID REFERENCES content_cache(id),
    original_url        TEXT NOT NULL,
    platform            VARCHAR(50) NOT NULL CHECK (platform IN ('tiktok', 'instagram', 'youtube', 'twitter', 'other')),
    video_id            VARCHAR(255),
    title               VARCHAR(500),
    thumbnail_url       TEXT,
    content_type        VARCHAR(50) CHECK (content_type IN ('tutorial', 'product_demo', 'entertainment', 'news', 'other')),
    topic               TEXT,
    transcript          TEXT,
    analysis_result     JSONB,
    status              VARCHAR(30) DEFAULT 'pending' CHECK (status IN ('pending', 'processing', 'ready', 'failed', 'tried')),
    tried_at            TIMESTAMPTZ,
    user_note           TEXT,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_content_items_user_id ON content_items(user_id);
CREATE INDEX idx_content_items_status ON content_items(status);
CREATE INDEX idx_content_items_platform ON content_items(platform);
```

### `content_cache` table

```sql
CREATE TABLE content_cache (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    platform            VARCHAR(50) NOT NULL,
    video_id            VARCHAR(255) NOT NULL,
    url_hash            VARCHAR(64) NOT NULL,
    analysis_result     JSONB NOT NULL,
    transcript          TEXT,
    cache_hits          INTEGER DEFAULT 1,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    expires_at          TIMESTAMPTZ DEFAULT NOW() + INTERVAL '90 days',
    UNIQUE(platform, video_id)
);

CREATE INDEX idx_content_cache_platform_video ON content_cache(platform, video_id);
CREATE INDEX idx_content_cache_expires ON content_cache(expires_at);
```

### `reminders` table

```sql
CREATE TABLE reminders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id     UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    scheduled_for       TIMESTAMPTZ NOT NULL,
    delivered_at        TIMESTAMPTZ,
    opened_at           TIMESTAMPTZ,
    message             TEXT NOT NULL,
    status              VARCHAR(20) DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'delivered', 'opened', 'dismissed', 'cancelled')),
    feedback            VARCHAR(10) CHECK (feedback IN ('helpful', 'not_helpful')),
    feedback_note       TEXT,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_reminders_scheduled ON reminders(scheduled_for) WHERE status = 'scheduled';
CREATE INDEX idx_reminders_user ON reminders(user_id);
```

### `download_jobs` table

```sql
CREATE TABLE download_jobs (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id     UUID NOT NULL REFERENCES content_items(id),
    original_url        TEXT NOT NULL,
    platform            VARCHAR(50) NOT NULL,
    status              VARCHAR(30) DEFAULT 'queued' CHECK (status IN ('queued', 'downloading', 'processing', 'complete', 'failed')),
    proxy_ip            VARCHAR(45),
    attempt_count       INTEGER DEFAULT 0,
    error_message       TEXT,
    s3_video_key        TEXT,
    s3_audio_key        TEXT,
    s3_frames_prefix    TEXT,
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_download_jobs_status ON download_jobs(status);
CREATE INDEX idx_download_jobs_content ON download_jobs(content_item_id);
```

---

## 12. Third-Party Integrations

| Service | Purpose | Priority | Cost Estimate |
|---|---|---|---|
| **OpenAI GPT-4o** | Master content analysis, reminder generation | P0 | ~$0.01–0.025/video |
| **OpenAI Whisper** | Audio transcription | P0 | ~$0.018/min of audio |
| **Google Gemini 1.5 Flash** | Frame analysis (cost-optimized alternative to GPT-4o Vision) | P1 | ~$0.002/frame batch |
| **yt-dlp** | Video download (open source, self-hosted) | P0 | Infrastructure cost only |
| **Bright Data / Oxylabs** | Residential proxy pool for downloads | P0 | ~$3–7/GB |
| **AWS S3** | Transient video/audio/frame storage | P0 | ~$0.023/GB/month |
| **AWS ECS / Fargate** | Serverless container runtime for workers | P0 | ~$0.04/vCPU-hour |
| **Redis / Upstash** | Job queue (BullMQ), rate limiting, caching | P0 | ~$10–50/month |
| **PostgreSQL / Supabase** | Primary relational database | P0 | ~$25–100/month |
| **Firebase / OneSignal** | Push notification delivery | P0 | Free tier covers MVP |
| **YouTube Data API v3** | Video metadata, captions (official) | P1 | Free quota (10K units/day) |
| **TikTok Display API** | TikTok public video metadata (official) | P1 | Requires app approval |
| **Stripe** | Payment processing, subscription management | P1 | 2.9% + 30¢/transaction |
| **PostHog** | Product analytics, funnel tracking | P1 | Free up to 1M events/month |
| **Sentry** | Error tracking, performance monitoring | P1 | Free tier covers MVP |

---

## 13. Privacy & Legal Considerations

### Data Minimization Policy

Notificus is designed with data minimization as a first-class constraint:

| Data Type | Retention Policy | Enforcement |
|---|---|---|
| Raw video file | Deleted within 24 hours of download | S3 lifecycle policy (24hr TTL) |
| Audio file | Deleted immediately after transcription | Worker deletes file after Whisper API call |
| Video frames | Deleted immediately after vision analysis | Worker deletes after GPT-4o Vision call |
| Transcript text | Stored in database for user access | User can delete via account settings |
| Analysis JSON | Stored indefinitely (user's content) | User can delete via account settings |
| Push notification tokens | Stored while user is active | Deleted 30 days after account deletion |

### Privacy Policy Requirements

The privacy policy must disclose:
- What data is collected (email, URLs shared, analysis results)
- What data is transient (video/audio files, < 24 hours)
- Third-party services receiving data (OpenAI, AWS, OneSignal)
- User rights: access, portability, deletion
- Data retention periods
- Contact for privacy inquiries (DPA if EU-based)

### GDPR / CCPA Compliance

- **GDPR (EU):** Lawful basis for processing is "performance of contract" (user signed up to get analysis). Right to deletion, right to access, right to portability must be implemented in-app.
- **CCPA (California):** Must provide "Do Not Sell My Personal Information" mechanism. No personal data is sold, but this must be stated explicitly.
- **Cookie / Tracking:** If web dashboard is added in V2, full cookie consent mechanism required for EU users.

### ToS Requirements

The Notificus Terms of Service must:
- State that users may only share links to public content or content they own
- Clarify that Notificus does not store or redistribute video content
- Include DMCA takedown procedure
- Prohibit use for scraping or competitive intelligence against the platforms
- Disclaim warranty regarding AI-generated summaries (accuracy not guaranteed)

### Platform Terms Risk Acknowledgment

> ⚠️ **This is a known, accepted risk.** TikTok, Instagram, and YouTube prohibit scraping in their Terms of Service. This is mitigated by architecture isolation (Layer 1) and graceful degradation (Layer 8), but the risk cannot be eliminated entirely. The team acknowledges this and has structured the product to minimize legal and operational exposure.

---

## 14. Monetization Strategy

### Pricing Tiers

| Tier | Name | Price | Key Limits | Target Persona |
|---|---|---|---|---|
| **Free** | Curious | $0/month | 10 videos/month, basic summary, 1 reminder/item | Learners, casual users |
| **Pro** | Builder | $8/month | Unlimited videos, viral analysis, export, multi-reminder sequence | Builders, developers |
| **Team** | Strategist | $29/month/seat | All Pro + team library, API access, analytics dashboard, priority processing | Marketing teams, agencies |

### Revenue Projections

| Milestone | Free Users | Pro Users | Team Seats | MRR |
|---|---|---|---|---|
| Month 6 | 2,000 | 100 | 10 | $1,090 |
| Month 9 | 5,000 | 300 | 30 | $3,270 |
| Month 12 | 10,000 | 700 | 80 | $7,920 |
| Month 18 | 25,000 | 2,000 | 300 | $24,700 |
| Month 24 | 60,000 | 6,000 | 1,000 | $77,000 |

*Assumptions: 5–8% free-to-pro conversion; 1–2% team conversion; 3% monthly churn on Pro*

---

## 15. Go-To-Market Strategy

### Phase 0: Pre-Launch Validation (Weeks 1–4)

- Post problem description on **r/productivity**, **r/ChatGPT**, **r/SideProject** — validate demand before building
- Launch a **waitlist landing page** (one-page site with email capture and the tagline "Stop Saving. Start Doing.")
- Build a **Telegram bot MVP** (share a TikTok link → bot replies with AI summary) — zero app needed, tests the core pipeline
- Target: 500 waitlist signups, 50 Telegram bot active users

### Phase 1: Closed Beta (Weeks 5–12)

- Invite first 100 users from waitlist
- Focus on **The Curious Builder** persona only (AI tools niche)
- Collect qualitative feedback via weekly Loom calls
- Iterate on reminder quality and content analysis accuracy
- Measure: reminder open rate, "I tried this" conversion

### Phase 2: Public Launch (Weeks 13–20)

- **Product Hunt launch** — target Top 5 of the day
- **Twitter/X thread** from founder: "I built a tool that turns saved TikToks into actions. Here's how."
- **App Store Optimization:** keywords — "TikTok reminder", "AI summary app", "save and do"
- Press outreach: The Hustle, Morning Brew, Indie Hackers newsletter
- Target: 5,000 downloads in launch month

### Phase 3: Growth (Month 6+)

- **SEO content:** "How to actually use the AI tools you save on TikTok" long-form articles
- **YouTube tutorials:** screencasts showing Notificus workflow
- **Partnership with creator tools** (e.g., Beehiiv newsletters, Linktree)
- **B2B outreach:** pitch to marketing agencies as "viral content analysis tool for teams"
- **Referral program:** "Get 1 free month for every user you refer"

---

## 16. Milestones & Phasing

### Phase 1: Foundation (Weeks 1–6)

- [ ] Set up repository, monorepo structure, CI/CD pipeline
- [ ] Initialize PostgreSQL schema (all tables)
- [ ] Build yt-dlp + ffmpeg Docker container (safety-isolated)
- [ ] Integrate OpenAI Whisper for audio transcription
- [ ] Build basic GPT-4o analysis pipeline with JSON schema output
- [ ] Set up BullMQ job queue with Redis
- [ ] Implement residential proxy integration (Bright Data)
- [ ] Basic API endpoint: `POST /jobs` (accept URL, enqueue job)
- [ ] Deploy to AWS ECS Fargate

### Phase 2: Mobile MVP (Weeks 7–12)

- [ ] Initialize React Native + Expo project
- [ ] Build iOS Share Extension (accept URLs)
- [ ] Build Android Intent Receiver (accept `text/plain`)
- [ ] Build onboarding flow (3 screens + notification permission)
- [ ] Build content library screen (list view)
- [ ] Build content detail screen (summary + steps + viral analysis)
- [ ] Integrate OneSignal push notifications
- [ ] Connect to backend API (auth, submit URL, fetch results)
- [ ] Internal TestFlight / Play Store Internal Track release

### Phase 3: Beta (Weeks 13–16)

- [ ] Implement Stripe billing (Free + Pro tiers)
- [ ] Implement usage limits for Free tier
- [ ] Add "I tried this" feedback mechanism
- [ ] Polish onboarding UX based on user feedback
- [ ] Fix top bugs from beta testers
- [ ] App Store / Play Store submission

### Phase 4: Launch (Weeks 17–20)

- [ ] App Store / Play Store approval
- [ ] Launch landing page (waitlist → product)
- [ ] Product Hunt submission
- [ ] Founder Twitter/X thread
- [ ] Press outreach
- [ ] Monitor error rates, reminder delivery rates, conversion funnel

### Phase 5: Growth (Month 6+)

- [ ] V2 feature development (multi-reminder, editable schedule)
- [ ] Team tier implementation
- [ ] SEO content program
- [ ] B2B sales outreach
- [ ] Referral program
- [ ] Explore TikTok Display API partnership

---

## 17. Risks & Mitigations

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| **Platform IP bans** (TikTok/Instagram block our download IPs) | High | High | Residential proxy rotation (Layer 2), API-first approach (Layer 5), graceful degradation (Layer 8) |
| **App Store rejection** (Apple rejects due to download functionality) | Medium | High | All download logic is backend-only (Layer 1); app contains zero platform interaction |
| **Legal C&D from TikTok/Instagram/Meta** | Low-Medium | High | Data minimization (no stored video), legal positioning (Layer 7), LLC structure, IP attorney consultation |
| **yt-dlp breakage** (platform changes break extractor) | High | Medium | Monitor yt-dlp releases, contribute fixes, maintain API-first fallback, fallback to user upload |
| **Low reminder open rates** (notifications ignored) | Medium | High | AI-generated contextual messages, user-controlled timing, snooze feature in V2, A/B test message copy |
| **Behavior change resistance** (users don't adopt "share to app" habit) | Medium | High | Friction reduction, onboarding habit formation, Telegram bot as low-friction alternative |
| **High AI costs at scale** | Medium | Medium | Cost optimization (Gemini for frames, cache deduplication), per-tier limits, cost alert monitoring |
| **Well-funded competitor enters space** | Low | High | Move fast, build community moat, focus on niche (AI tools) before broadening |
| **Notification fatigue** (users disable notifications) | Medium | High | Smart scheduling, feedback loop, maximum 1 reminder/item in V1, opt-in reminder sequences |
| **OpenAI API outage/pricing change** | Medium | Medium | Fallback to Anthropic Claude, Gemini; monitor OpenAI status; multi-provider abstraction layer |

---

## 18. Open Questions

### Technical

- [ ] **Self-host Whisper vs. API?** At scale, self-hosted Whisper on GPU (AWS g4dn) may be ~10x cheaper. What's the breakeven user count? *(Estimate: ~500 active users/month)*
- [ ] **Proxy provider selection:** Bright Data vs. Oxylabs vs. Smartproxy — need to compare pricing, geo coverage, and TikTok/Instagram success rate with each
- [ ] **React Native vs. Flutter:** React Native + Expo chosen for JavaScript ecosystem fit, but Flutter has better native performance for share extensions — final decision needed before Week 7

### Product

- [ ] **WhatsApp bot as V0:** Is a WhatsApp Business API bot a viable MVP instead of Telegram? Better adoption in non-English markets.
- [ ] **Long-form YouTube support:** Videos > 15 minutes require chapter-level analysis. Is this V1 or V2? Processing cost and time increase significantly.
- [ ] **Editable reminders:** Users will want to change reminder timing. How much complexity does this add to V1? Could be a simple "Remind me in 3 days" CTA on the notification.

### Business

- [ ] **TikTok Display API partnership:** Is it feasible to apply for TikTok's official Display API to eliminate yt-dlp dependency for TikTok? What's the approval timeline and eligibility?
- [ ] **LLC incorporation:** US LLC (Delaware) recommended for investor optionality. Timing: before or after first paying customer?
- [ ] **CAC target:** What is an acceptable Customer Acquisition Cost given $8/month ARPU and ~3% monthly churn? *(LTV ≈ $267 at 3% churn; CAC < $50 is healthy)*

---

## Appendix A — AI Analysis Prompt Template

```
SYSTEM:
You are an expert content analyst specializing in short-form social media video content.
You will receive a transcript and visual context from a short video (typically 15–180 seconds).
Your job is to classify the content, extract actionable insights, and generate a personalized reminder message.

Always respond with valid JSON matching the exact schema provided.
Do not include any text outside the JSON object.

USER:
Analyze the following video content and return a JSON object.

Platform: {platform}
Caption/Hashtags: {caption}

Transcript:
{transcript}

Visual Context (from frame analysis):
{visual_context}

Return a JSON object with this exact schema:
{
  "content_type": "tutorial" | "product_demo" | "entertainment" | "news" | "other",
  "topic": "string — one-line description of what the video is about",
  "tools_mentioned": ["array", "of", "tool", "names", "or", "concepts"],
  "difficulty_level": "beginner" | "intermediate" | "advanced" | "not_applicable",
  "getting_started_steps": [
    // Array of 3–5 concrete action steps. Only populate for tutorial/product_demo.
    // Each step should be completable in < 30 minutes.
    // Empty array [] for entertainment/news/other.
    "Step 1: ...",
    "Step 2: ...",
    "Step 3: ..."
  ],
  "time_to_try_estimate": "string — e.g., '10 minutes', '1 hour', 'not applicable'",
  "viral_analysis": {
    // Always populate this field, regardless of content_type.
    "hook": "string — describe the opening hook (first 3 seconds)",
    "emotion_triggered": "string — primary emotion: curiosity / awe / humor / anger / inspiration / fear / other",
    "visual_pattern": "string — describe the visual style contributing to virality",
    "why_it_spread": "string — 1-2 sentence analysis of the spread mechanism"
  },
  "reminder_message": "string — a personalized, actionable push notification message (max 120 chars). For tutorials: mention the specific tool and first step. For viral: mention the content strategy insight.",
  "suggested_reminder_delay_days": 1 | 3 | 7
  // Use 1 for high-urgency tutorials (trending tools), 3 for moderate-effort tasks, 7 for complex/long tasks.
}
```

---

## Appendix B — Tech Stack Summary

| Layer | Technology | Rationale |
|---|---|---|
| **Mobile App** | React Native + Expo | Cross-platform iOS/Android from single codebase; strong ecosystem; Expo EAS for builds |
| **iOS Share Extension** | Swift (native) | Share extensions must be native iOS targets; Expo cannot build these directly |
| **Android Intent Receiver** | Kotlin (native module) | Android intents require native Kotlin/Java activity declarations |
| **API Server** | Node.js + Fastify | High throughput, low latency, strong TypeScript support; Fastify is faster than Express |
| **Job Queue** | BullMQ + Redis | Reliable job processing with retries, delays, rate limiting; Redis-backed for durability |
| **Primary Database** | PostgreSQL / Supabase | ACID compliance, JSONB for flexible analysis storage; Supabase for rapid setup |
| **Cache / Rate Limiting** | Redis / Upstash | Low-latency lookups; Upstash for serverless-friendly Redis |
| **Video Download** | yt-dlp + ffmpeg in Docker | Supports 1,000+ platforms; ffmpeg for media extraction; Docker for isolation |
| **Audio Transcription** | OpenAI Whisper (`whisper-1`) | Best-in-class accuracy; multilingual support; competitive pricing |
| **Frame Analysis** | GPT-4o Vision / Gemini 1.5 Flash | GPT-4o for accuracy; Gemini Flash as cost-optimized alternative |
| **Master Analysis** | GPT-4o | Best reasoning quality for structured JSON output with complex schema |
| **Object Storage** | AWS S3 | Industry standard; lifecycle policies for automatic file deletion |
| **Container Runtime** | AWS ECS Fargate | Serverless containers; auto-scaling; no EC2 management overhead |
| **Proxy Network** | Bright Data / Smartproxy | Largest residential IP pools; reliable geo-targeting |
| **Push Notifications** | OneSignal | Cross-platform FCM/APNs abstraction; generous free tier; analytics built in |
| **Payments** | Stripe | Industry standard; subscription billing; strong mobile SDK |
| **Product Analytics** | PostHog | Open source option; event tracking; funnel analysis; user session recording |
| **Error Tracking** | Sentry + Datadog | Sentry for application errors; Datadog for infrastructure metrics |
| **CI/CD** | GitHub Actions | Native GitHub integration; free for public repos; matrix builds for iOS/Android |

---

## Appendix C — How the Share Sheet Works

### The Core Answer: No Sign-Up Required

Your app appears in the OS share sheet automatically once installed. Neither Apple nor Google requires you to register with TikTok, Instagram, or any other platform. The share sheet is entirely controlled by the operating system.

### Android: Intent Filter

When a user shares from TikTok, Instagram, or any other app on Android, the OS looks for installed apps that have declared they can receive that type of content. You declare this in your `AndroidManifest.xml`:

```xml
<!-- AndroidManifest.xml -->
<activity
    android:name=".ShareReceiverActivity"
    android:label="Save to Notificus"
    android:exported="true">

    <!-- Accept shared URLs / text links -->
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>

    <!-- Accept shared video files -->
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="video/*" />
    </intent-filter>

</activity>
```

The moment this is in your APK and the user installs the app, Android automatically lists "Notificus" in every share sheet across TikTok, Chrome, YouTube, and any other app.

### iOS: Share Extension

On iOS, you add a Share Extension as a separate build target in Xcode. The extension runs in its own process and declares which content types it accepts via `Info.plist`:

```xml
<!-- Share Extension Info.plist -->
<key>NSExtensionAttributes</key>
<dict>
    <key>NSExtensionActivationRule</key>
    <dict>
        <!-- Accept web URLs (shared links from TikTok, Instagram, Safari) -->
        <key>NSExtensionActivationSupportsWebURLWithMaxCount</key>
        <integer>1</integer>

        <!-- Accept video files (shared .mp4 from Files or other apps) -->
        <key>NSExtensionActivationSupportsMovieWithMaxCount</key>
        <integer>1</integer>

        <!-- Accept plain text (copied links) -->
        <key>NSExtensionActivationSupportsText</key>
        <true/>
    </dict>
</dict>
```

iOS will then include the Notificus Share Extension in every share sheet that contains a matching content type.

### What the App Receives Per Platform

| User Action | What Notificus Receives | Video Available? |
|---|---|---|
| Tap Share in TikTok → Notificus | URL string (e.g. `https://vm.tiktok.com/XXXXX`) | ❌ URL only — backend fetches |
| Tap Share in Instagram Reels → Notificus | URL string (e.g. `https://www.instagram.com/reel/XXXXX`) | ❌ URL only — backend fetches |
| Tap Share in YouTube Shorts → Notificus | URL string (e.g. `https://youtube.com/shorts/XXXXX`) | ❌ URL only — backend fetches |
| Tap Share in Twitter/X → Notificus | URL string (e.g. `https://twitter.com/user/status/XXX`) | ❌ URL only — backend fetches |
| Share a downloaded video file from Files app → Notificus | Actual `.mp4` file binary | ✅ File available directly |
| Copy TikTok link → paste into Notificus | URL string | ❌ URL only — backend fetches |

**Key insight:** In almost all real-world share flows from social apps, you receive a URL, not the video file. This is why the backend yt-dlp pipeline is essential — the app just captures the intent, the backend does the heavy lifting.

### Why This Matters Legally and Operationally

- The app contains zero platform-specific download code (App Store safe)
- The OS controls what appears in the share sheet (no platform permission needed)
- The user is always in control of what they share to Notificus
- The "share to app" pattern is identical to sharing to WhatsApp, Slack, or Notes

---

*End of Document — Notificus PRD v1.0*
