<div align="center">

# 👋 Hi, I'm Md Amannullah

### 🚀 Founder & CEO, Moti Group | AI/ML Engineer | Full-Stack & Backend Systems Architect

Building production-grade AI systems, RAG pipelines and scalable software products, end to end.

<p align="center">
  <a href="https://themotigroup.in/" target="_blank">
    <img src="https://img.shields.io/badge/MOTI_GROUP-Official_Website-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://amannullah.themotigroup.in/" target="_blank">
    <img src="https://img.shields.io/badge/PORTFOLIO-View_Portfolio-000000?style=for-the-badge&logo=cloudflare&logoColor=white" />
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.motigroup.motimate" target="_blank">
    <img src="https://img.shields.io/badge/GOOGLE_PLAY-Get_MotiMate-34A853?style=for-the-badge&logo=googleplay&logoColor=white" />
  </a>
</p>

<img src="https://readme-typing-svg.herokuapp.com?font=Poppins&weight=600&size=25&pause=1000&color=38BDF8&center=true&vCenter=true&width=950&lines=Founder+%26+CEO%2C+Moti+Group;Building+MotiMate+%E2%80%94+AI-Powered+Learning+Platform;Multi-LLM+Orchestration+%7C+Semantic+Routing+%7C+RAG;FastAPI+%7C+Flutter+%7C+PostgreSQL+%7C+Redis;Enterprise+RBAC+%26+Secure+System+Architecture" />

</div>

---

## 🚀 About Me

Self-taught developer (coding since 2021) and B.E. CSE (AI & ML) student at AVS Engineering College, Salem. I don't just use AI tools, I engineer the infrastructure behind them: LLM orchestration, retrieval pipelines, secure backends, payments and admin systems.

- 🎓 B.E. Computer Science & Engineering (AI & ML), AVS Engineering College, 2025–2029
- 🏢 Founder & CEO of Moti Group, a bootstrapped, one-person company (MSME / UDYAM registered, D-U-N-S® verified)
- 📱 Sole architect, developer and tester of **MotiMate**, Moti Group's flagship product, live on Google Play
- 🧠 Multi-provider LLM orchestration · semantic routing · RAG · Redis-powered performance
- ☁️ Full stack: Flutter, FastAPI, PostgreSQL, React, Cloudflare
- 💡 Focused on product engineering, system architecture and security-first design

---

## 🏢 About Moti Group

> *"Building Intelligent Solutions For Every Industry."*

Moti Group is a fully online technology company based in India, incubated and registered as an MSME in June 2026. There is no team, investor or outside funding behind it: one founder, one company, one product in the hands of real users.

**Vision:** engineer intelligent software that measurably improves learning, productivity and everyday digital experiences, across every sector it can serve.

**Current focus**
- AI-powered applications (RAG, multi-LLM orchestration)
- Enterprise access-control and backend systems
- Mobile-first products (Flutter)
- Cloud and automation infrastructure

---

## 📱 Flagship Product: MotiMate

**An AI-powered adaptive learning platform for students, parents and institutions.** One shared, multi-tenant backend powers three role-based apps: a **Student app**, a **Parent app** and an **Institution app** (schools, colleges, universities), all controlled from a custom **enterprise admin suite**. Designed, built, tested and managed entirely by me, from schema design to release.

### 🎓 For Students
- 🤖 **Context-aware AI Tutor:** understands text, voice, photos, PDFs and Word files, knows the student's course, scores and weak topics, and remembers them across sessions (RAG with FAISS + Sentence-Transformers, OCR, Whisper speech-to-text, symbolic maths)
- 📝 **AI tests with instant marking:** MCQ, written answers graded with partial credit, and coding questions executed in a sandbox (Python, Java, C/C++), with LLM-based grading and a deterministic fallback
- 🎯 **Career Guidance, Communication Skills and Interview Preparation:** semester-wise roadmaps and video answers scored on pace, eye contact, confidence, relevance and structure
- 🖼️ **AI Presentation Maker:** turns a topic into a downloadable slide deck
- 📚 Smart notes, a 14-language translator, and a progress hub with performance charts, streaks, study recommendations and downloadable reports
- 🌐 The app speaks **11 languages**

### 🏫 For Institutions & 👨‍👩‍👧 Parents
- Classes, bulk student onboarding, faculty and duty roles, attendance, institution-scheduled tests with grading, shared notes, and a doubt matrix that shows which topics are hardest
- Role-scoped views for Principal, Vice Principal, HOD and Teacher; student transfers, succession planning and safe account-exit handover
- Secure **online exam engine:** server-authoritative time, anti-cheat controls, crash-safe checkpointing and a Redis-first submission pipeline
- Parent app with passwordless sign-in, child progress and attendance, multi-child switching, guardian and consent management, teacher messaging and an AI-generated weekly insight digest

### 🧠 AI Engine
- 🔀 **Multi-provider LLM failover:** Groq (primary), Together.ai, Fireworks.ai and Ollama, with ready adapters for Azure OpenAI, Google Gemini and Anthropic; round-robin load balancing, automatic key rotation, rolling rate-limit tracking and circuit breakers
- 🧭 **Semantic routing:** every question is classified by intent and sent to the best model pool (general, maths/science or code), heuristic first with a small LLM fallback
- 💰 Cost control through answer caching, per-plan token quotas and daily AI budgets
- 🎛️ Live provider and model control from the admin panel, with no redeploy

### ⚡ Performance & Reliability
- Redis caching with TTL and instant invalidation, plus a **write-behind queue** that batches records into PostgreSQL
- Durable fallback chain (Redis → PostgreSQL queue → local spool), dead-letter handling and **idempotent writes**, so nothing is lost and retries never duplicate
- Connection pooling, rate limiting, row-level locking and background schedulers

### 💬 Real-Time Chat & Safety
- WebSocket messaging with consent-based DMs, college groups and private groups, replies, reactions, delivery and seen receipts, voice notes and media
- Moderation, reports, bans with an **appeal workflow**, and a parental approval gate for adult-to-child messaging
- Server-side chat records with a compressed **cold archive (Cloudflare R2)**, legal holds and **audited chat investigations**

### 💳 Billing & Monetization
- Plans, add-ons, emergency boost packs, institution bundles, coupons, referrals and free trials
- **Razorpay** payments with HMAC-verified webhooks, idempotent processing, **GST invoices**, instalments, bank transfer, refunds and self-healing payment reconciliation
- Server-side entitlements and signed responses to protect paid features

### 🪪 Identity, Compliance & Legal
- **ID-card verification** (Tesseract OCR + LLM extraction + fuzzy matching with confidence scoring and a human-review queue), annual Principal KYC and DigiLocker support
- Guardian consent aligned with India's **DPDP Act**, data export, account deletion with recovery window, and a public deletion portal
- **Versioned legal terms** with scroll-to-accept and server-side acceptance records for every user and guardian

### 🔐 Enterprise Admin Suite
- 5-tier RBAC hierarchy with cascading permissions, mandatory **TOTP MFA**, break-glass recovery, just-in-time access and CIDR IP allowlisting
- Maker-checker approval engine with SLA tracking, mandatory justification for sensitive actions, full audit trail, configuration snapshots and **one-click rollback**
- Control centres for AI, commerce, releases (version gating, regional rollout, feature flags, server-driven UI), communication studios, moderation, support and investor statistics
- Protected production build (minified and obfuscated) with tamper guards

### 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Mobile Apps | Flutter, Dart (11-language localization, FCM push, encrypted on-device storage) |
| Backend APIs | Python, FastAPI, SQLAlchemy, WebSockets |
| Database & Cache | PostgreSQL, Alembic migrations, Redis (cache, streams, queues), Cloudflare R2 cold archive |
| AI / LLM | Groq, Together.ai, Fireworks.ai, Ollama, Azure OpenAI / Gemini / Anthropic adapters, semantic routing, RAG, FAISS, Sentence-Transformers |
| Multimodal AI | Tesseract OCR, Whisper, SymPy, python-pptx, ReportLab |
| Payments | Razorpay, GST invoicing, HMAC-verified webhooks |
| Security | JWT, bcrypt, OTP, TOTP MFA, IP allowlisting, rate limiting, signed responses |
| Messaging | Firebase Cloud Messaging, email and SMS template studios, APScheduler |
| Admin Panel | Modular JavaScript, multi-tier theming, protected production build |
| Infra & Tooling | Cloudflare, Docker, AWS, Git/GitHub, Google Play Console |

---

## 🛠️ Tech Ecosystem

### Languages
<p>
<img src="https://skillicons.dev/icons?i=python,dart,javascript,typescript,java,cpp,c,html,css" />
</p>

### Frontend & Mobile
<p>
<img src="https://skillicons.dev/icons?i=react,nextjs,flutter,tailwind,vite" />
</p>

### Backend & AI/ML
<p>
<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,pytorch,tensorflow" />
</p>

### Databases
<p>
<img src="https://skillicons.dev/icons?i=postgresql,mysql,mongodb,redis" />
</p>

### Cloud & DevOps
<p>
<img src="https://skillicons.dev/icons?i=cloudflare,aws,firebase,docker,git,github,vscode" />
</p>

---

## 📊 GitHub Analytics

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=mdamannullahh&show_icons=true&theme=github_dark&hide_border=true"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mdamannullahh&layout=compact&theme=github_dark&hide_border=true"/>
</p>

<p align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=mdamannullahh&theme=github-compact&hide_border=true"/>
</p>

---

## 🌐 Connect With Me

<p align="center">
<a href="https://www.linkedin.com/in/mdamannullahh/">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://instagram.com/md_amannullahh">
<img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/>
</a>
<a href="https://twitter.com/md_amannullahh">
<img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white"/>
</a>
<a href="mailto:amannullah@themotigroup.in">
<img src="https://img.shields.io/badge/Email-amannullah@themotigroup.in-2563EB?style=for-the-badge&logo=maildotru&logoColor=white"/>
</a>
</p>

---

# 👀 Profile Visitors

<p align="center">
<img src="https://komarev.com/ghpvc/?username=mdamannullahh&label=Profile+Views&color=0ea5e9&style=for-the-badge"/>
</p>

---

<div align="center">

## 🚀 Founder & CEO, Moti Group

### Architecting AI Systems • Engineering at Scale • Solving Real Problems

*"Where you start does not decide what you build. Start anyway, and keep building."*

</div>
