<div align="center">

# Hi, I'm Tuan Tran 👋

### Senior Full-Stack Engineer | AI Engineer

Building scalable, high-performance, and <b>AI-powered</b> web applications for startups and international teams.

<p>
  <a href="https://portfolio-tuantran.vercel.app"><img src="https://img.shields.io/badge/Portfolio-View_my_work-111317?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:tmtuanyd@gmail.com"><img src="https://img.shields.io/badge/Email-tmtuanyd%40gmail.com-1d4ed8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/tuan-tran-71ba90191"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open_to-Roles_%26_Projects-16a34a?style=for-the-badge" alt="Open to roles and projects" />
</p>

</div>

---

## About Me

I'm a **Senior Full-Stack Engineer and AI Engineer**. I build web products with **React, Next.js, TypeScript, Node.js, and PostgreSQL**, and the AI features inside them: **document search (RAG), agents with typed tools, and MCP servers**.

Over **7 years**, I've built SaaS, marketplace, enterprise, and Web3 products for clients in **Australia, New Zealand, Europe, and the US**. Since 2025 I've owned products end to end, from the database and API to the interface, including AI features on the **OpenAI API** that run in production.

📂 **See my work:** the repositories pinned below have public code and live demos, and [my portfolio](https://portfolio-tuantran.vercel.app) shows more projects, including client work.

I work across the whole product: data models, APIs, authentication, payments, third-party integrations, and interfaces that are fast and accessible.

### Highlights

* 🤖 Shipped production AI features: GPT-4o document extraction and AI content moderation
* 🔎 Built contract search, in a personal project, that finds 83% of the passages lawyers marked, against 59% for basic vector search ([how it was measured](https://github.com/tmtuanyd/clausebook#measured))
* 🌍 Delivered products for clients in Australia, New Zealand, Europe, and the US
* 🏗️ Designed a 230+ route API under one auth contract, shared by web and mobile apps
* 📦 Ran the migration of 2,928 insurance policies and more than 230,000 files
* 🔌 Brought about 20 outside services, such as Spotify, YouTube, and eBay, behind one Express and GraphQL API
* ⚡ Cut ~1.4 MB of first-load JavaScript and enforce bundle budgets in CI
* ♿ Brought core product flows to WCAG AA accessibility
* 🔐 Built role-based access control and two-factor authentication across multi-portal SaaS
* 💳 Integrated Stripe checkout, subscriptions, and webhooks
* 🧪 Keep releases safe with unit, integration, and end-to-end tests
* 👥 Mentor developers and work directly with founders

---

## 🤖 AI Engineering

<p>
  <img src="https://img.shields.io/badge/OpenAI_API-GPT--4o-111317?style=for-the-badge" alt="OpenAI API, GPT-4o" />
  <img src="https://img.shields.io/badge/Claude_Code-AI--first_workflow-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Claude_API-Agents%2C_RAG_%26_MCP-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude API: agents, RAG and MCP" />
  <img src="https://img.shields.io/badge/Cursor-Daily_driver-111317?style=for-the-badge&logo=cursor&logoColor=white" alt="Cursor" />
</p>

**AI features I've shipped to production**

* 🧾 **Document AI (InsureVault):** GPT-4o vision reads scanned valuation forms and creates inventory items as structured JSON, replacing manual data entry
* 🎥 **AI video moderation (ReelWork):** screens every candidate video with OpenAI; I added an incident mode that keeps reels flowing through an OpenAI outage, alerts when a video cannot be screened, and moved the moderation and rating calls onto one shared OpenAI client
* 🛍️ **AI shopping assistant (multi-brand e-commerce):** multi-chat assistant with message retry and reply feedback, plus search by image
* 💬 **AI assistant chat (Web3 app):** OpenAI Assistants chat inside a Solana bridge app

**AI systems I've built in the open (personal projects)**

* 📑 **RAG with checked quotes ([Clausebook](https://github.com/tmtuanyd/clausebook)):** hybrid search with pgvector and reranking over contracts. The server compares every quote with the source PDF and withholds a statement without a real one. Python, FastAPI, Claude, MCP
* 🧮 **Invoice review agent ([Tallyroom](https://github.com/tmtuanyd/tallyroom)):** typed tools read invoices and check them against orders and deliveries. Code decides the numbers, and only a person can approve
* 💬 **Sales assistant ([Counterhand](https://github.com/tmtuanyd/counterhand)):** answers customers from the shop's catalogue, stops any reply with a price that no tool returned, and hands over to the team
* 🎯 **Research agent ([Throughline](https://github.com/tmtuanyd/throughline)):** chooses its own steps from nine tools, and every claim must cite evidence the agent has read

**How I build with AI**

* ⚙️ **AI-first delivery with guardrails:** I work with Claude Code and Cursor every day, and I built hooks that block a commit or PR until a claim-by-claim review checklist is complete, plus a reviewer agent that checks changes without the author's context
* 🛡️ **Fail-safe by design:** fallback modes and degraded-mode alerts, so an AI provider outage does not block the product
* 📊 **Measured, not guessed:** evaluation sets that score search and answers, with the results and their limits published
* 📐 **Structured output and prompt design:** prompts that return structured JSON the app can use directly

---

## How I Can Help

**For teams hiring:** a senior engineer who can own a feature from database to UI, raise the quality bar (reviews, tests, performance and accessibility budgets), and work across time zones.

**For founders and clients:** I can take a product from idea to production:

* 🚀 MVPs and SaaS platforms built on Next.js, Supabase, and PostgreSQL
* 🧩 Admin dashboards, multi-role portals, and internal tools
* 🤖 AI features on the OpenAI and Claude APIs: document extraction, search over your own documents, assistants, and agents
* 💳 Payments, subscriptions, and billing with Stripe
* ⚡ Performance, accessibility, and SEO audits and fixes for existing React and Next.js apps

---

## Tech Stack

### AI

* **Models and APIs:** Claude API, Claude Agent SDK, OpenAI API (GPT-4o vision, moderation, Assistants)
* **Techniques:** RAG, hybrid search and reranking, tool calling, structured output, evaluation
* **Tools:** pgvector, MCP, Python, FastAPI, Claude Code, Cursor

### Frontend

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,redux,tailwind,materialui,threejs,html,css" alt="React, Next.js, TypeScript, JavaScript, Redux, Tailwind CSS, Material UI, Three.js, HTML, CSS" />
</p>

### Backend & Database

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,postgres,supabase,mongodb,redis,prisma,graphql,py,fastapi" alt="Node.js, NestJS, Express, PostgreSQL, Supabase, MongoDB, Redis, Prisma, GraphQL, Python, FastAPI" />
</p>

### Cloud & Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=aws,docker,cloudflare,firebase,vercel,githubactions" alt="AWS, Docker, Cloudflare, Firebase, Vercel, GitHub Actions" />
</p>

### Testing & Tools

<p>
  <img src="https://skillicons.dev/icons?i=jest,vitest,git,github,figma,postman,vscode" alt="Jest, Vitest, Git, GitHub, Figma, Postman, VS Code" />
</p>

### Additional Technologies

* Fastify, REST APIs, OpenAPI
* Stripe, PayPal
* Zustand, TanStack Query, Drizzle ORM
* Playwright, React Testing Library, Cucumber
* Resend, Twilio, Firebase Cloud Messaging
* AWS S3, Lambda, MediaConvert
* Google Maps Platform, Mapbox
* Contentful, Payload CMS
* Sentry, PostHog, Google Analytics 4, Google Tag Manager, Facebook Pixel

---

## Industry Experience

### 🛡️ Insurance & InsurTech

* Multi-tenant insurance SaaS with admin, client, broker, photographer, and insurer portals
* Policy management, renewals, and automated reminders
* Claims-ready documentation of valuables and assets
* AI extraction of scanned valuation forms into structured data
* Role-based access control and two-factor authentication

### 🧑‍🍳 Marketplaces & Hiring

* Video-first hiring marketplace for the hospitality industry
* Candidate profiles, messaging, shift posting, and rostering
* AI moderation of user-generated video that keeps running through AI provider outages

### ☁️ SaaS Platforms

* Multi-tenant applications and admin portals
* Dashboards and analytics
* User, role, and permission management
* Subscription-based products

### 📸 Digital Asset Management

* Photo and video management platforms
* Large file uploads to AWS S3 with presigned URLs
* Video processing with AWS MediaConvert
* Thumbnails, image delivery, and PDF generation

### 💳 Payments & E-commerce

* Stripe and PayPal checkout, subscriptions, and webhooks
* Promo codes, discounts, and invoices
* Multi-brand storefronts, carts, and order history

### 📍 Maps & Location

* Interactive maps
* Geolocation
* Address autocomplete
* Location-based features
* Google Maps and Mapbox integrations

### 📊 Analytics & Marketing

* Google Analytics 4 and Google Tag Manager
* Facebook Pixel
* User behavior and conversion tracking
* Product analytics with PostHog

### 🗂️ Data & Enterprise Tools

* Data-transformation UI for Snowflake
* Drag-and-drop workflow editors
* Questionnaire and recommendation builders

---

## Engineering Focus

I care about building software that is:

* 🧱 **Maintainable**: clean architecture and reusable components
* 🚀 **Performant**: fast loads, small bundles, and Core Web Vitals tracked in production
* 🔒 **Secure**: proper authentication, authorization, and data access
* ♿ **Accessible**: WCAG AA as a default, not an afterthought
* 🧪 **Reliable**: tested, reviewed, and production-ready
* 🤝 **Collaborative**: clear communication within distributed teams

---

## Let's Connect

I'm open to **senior full-stack, frontend, and AI engineering roles** and to **freelance projects** with startups and product teams.

📧 **Email:** [tmtuanyd@gmail.com](mailto:tmtuanyd@gmail.com)

💼 **LinkedIn:** [linkedin.com/in/tuan-tran-71ba90191](https://www.linkedin.com/in/tuan-tran-71ba90191)

🌐 **Portfolio:** [portfolio-tuantran.vercel.app](https://portfolio-tuantran.vercel.app)

---

<div align="center">

### Thanks for visiting! 👋

*"Building reliable software, and AI that can show its proof."*

</div>
