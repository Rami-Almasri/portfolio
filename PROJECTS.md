# Rami Almasri — Project Notes

A senior-style breakdown of each project: what it is, the stack, and the **one thing**
that makes it non-trivial engineering (the "note" a hiring lead actually cares about).

> **Source code:** repositories are not linked from the portfolio. Client systems are private,
> and the personal projects are presented through their live demos instead.
---

## 1. FleetView — Fleet Operations Platform  ⭐ Production
**Source:** _Private — proprietary client system._
**Live Demo:** `demos/fleetview/index.html` — interactive workflow demo (synthetic data).
**Stack:** PHP 8.2 · Laravel 12 · Sanctum · spatie/laravel-permission · MySQL 8 · React 19 · React Router 7 · Tailwind 3 · Docker · Google Sheets API · Odoo 18 JSON-RPC

The in-house fleet operations platform for **Faster Cars**, a car-rental company in the UAE running several
hundred vehicles. It owns the operational life of every car — the fault, the garage, the cost, the custody
handovers, and whether the car is fit to rent — sitting between OfficeManager (contracts) and Odoo (the ledger).
It replaced a WhatsApp group.

- **Guarded workflow state machine:** every maintenance transition is validated, stamps who and when, and auto-notifies the next role. Out-of-sequence moves throw `WorkflowTransitionException` → HTTP 422.
- **Rental-is-king semantics:** "fenced" states keep a ticket open while the car stays rentable; an in-progress repair can be *paused* to release the car and *resumed* at exactly the stage it held, with full custody handover both ways.
- **Integration reconciliation:** OfficeManager REST sync with two deliberate timeout profiles (interactive vs. batch), Google Sheets import/export, Odoo JSON-RPC expense ledger.
- **Garage scorecard:** case-mix-adjusted vendor performance — fix rates, comeback rates, median and p90 turnaround.
- **Scale:** 134 tables · 493 API endpoints · 198 services · 110 models · 104 React pages · 96 Artisan commands.

> **Note:** The engineering judgement worth pointing at is what it refuses to claim. Every intelligence field declares itself Fact / Judgement / Derived, every page shows its Data Origin, and when an audit measured the predictive layer at only **1.08× lift**, those pages were retired rather than shipped.

---

## 2. STACK. — Interactive Restaurant Ordering Platform  ⭐ Flagship
**Stack:** Laravel 12 · PHP 8.2 · Sanctum · Reverb · MySQL · React 19 · TypeScript · Vite · Tailwind v4 · Motion · Zustand · Docker
**Live demo:** `demos/stack/` (the real React app with an in-browser API recorded from the Laravel backend)

Customers build their food layer by layer and watch it assemble; the backend owns every price, rule, stock count and order state.

- **Composition engine, not a hard-coded product:** steps with min/max selections, per-option prices and quantity limits, removable/reorderable flags, stack positions, excludes/requires rules, chef presets and combos — all database-driven.
- **One price, two engines:** the rules run in TypeScript for instant feedback and in PHP as the authority; both test suites execute the same `pricing-cases.json`. The browser never sends a price.
- **Atomic orders:** idempotency keys, row locks on order numbering, coupons and ingredient stock (no overselling), immutable per-item snapshots, a guarded status state machine.
- **SVG "turntable" visual:** procedural ingredient slices with angle-placed details; spring add/remove/reorder animations configured as data; reduced-motion aware; no WebGL.
- **Restaurant side:** realtime kitchen display, driver app, live tracking, admin analytics (most added/removed ingredients, builder funnel), composition editor with live preview, ingredient visual/animation editor, stock ledger, coupons, hours, zones, QR tables, audit log.
- **Quality:** 61 PHPUnit + 24 Vitest tests, strict TypeScript, EN/AR with full RTL, server-side SEO, GDPR-style export/delete.

## 3. FitCoach — Multi-Tenant Fitness Coaching & Gym SaaS  ⭐ Flagship
**Stack:** Laravel 12 · PHP 8.2 · Sanctum · spatie/laravel-permission (teams) · spatie/laravel-translatable · MySQL/MariaDB · React 18 · Vite · MUI 6 · React Query · react-hook-form · Recharts · dnd-kit
**Live demo:** `demos/fitcoach/` (the real React app with an in-browser API recorded from the Laravel backend; sign in as owner, coach or athlete)

A white-label platform gyms and coaches run their whole business on: Admin, Coach and Player portals plus a CMS-driven public website per gym, fully bilingual (EN/AR, RTL).

- **Training engine:** workout builder with supersets/circuits/EMOM and set fields that adapt to each exercise's tracking type; programs as phases → weeks → days with progression rules that only produce coach-reviewed suggestions; assignments snapshot each athlete's sessions.
- **Workout mode:** idempotent session start and set upserts (safe on flaky gym Wi-Fi), rest timer, substitutions within coach rules, PR detection (max weight / reps / e1RM / volume) only against a prior baseline.
- **Anatomy body map:** every SVG region has a DB identity (`body_region → muscle → exercise` with primary/secondary roles); the renderer is swappable for 3D via `model_identifier`.
- **Tenancy & authorization:** single-DB `gym_id` global scope that fails closed, tenant resolved before route-model binding, per-gym roles cloned from templates, permission-driven portals, server-side escalation checks.
- **Business side:** memberships with a guarded state machine, invoices with sequential numbering under row locks, idempotent manual payments, partial refunds, coupons, signed + de-duplicated Stripe webhooks, revenue/churn reports, gamification (points, levels, badges, challenges, opt-in leaderboards).
- **Scale:** ~130 tables · 689 API routes · 117 models · 337 React components · 218 feature tests (2,316 assertions).

> **Note:** "Nothing hard-coded" was treated as an architectural constraint, not a slogan: exercises, muscles, plans, prices, roles, notification texts, settings, feature flags and page content all come from the database and are editable per gym — which is what makes it sellable to more than one gym.

---

## 4. Aqar Syria — Smart Real-Estate SaaS  ⭐ Flagship
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel 12 · Blade · Alpine.js · GSAP/AOS · Chart.js · Leaflet · dompdf (ar-php) · Sanctum · SQLite→MySQL

Subscription SaaS that turns paper-based brokerages into data-driven platforms.
- **Intelligent matching:** buyers save preferences (location, type, price, rooms, area); the engine auto-filters listings and generates match notifications with a compatibility score.
- **Market analytics:** per-district average prices, 6-month price trends, supply/demand ratios.
- **Contract automation:** generates RTL Arabic rental/sale contract PDFs with expiry alerts.
- **Tiered subscriptions:** three plans controlling property limits and feature access.

> **Note:** Business logic lives in dedicated service classes (Matching, Analytics, Contract, Subscription) — not controllers. This is product architecture, not a CRUD demo.

---

## 5. Alboraq — Samsung Retail E-commerce (Arabic RTL)
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel 12 · React 19 · Vite · Tailwind · Framer Motion · Spatie Permission · Spatie Media Library · Sanctum

Full e-commerce platform for البراق للاتصالات, an authorized Samsung retailer in Syria.
- Product browsing, cart, orders, reviews, discount coupons.
- Three roles: admin / support / customer.
- Animated, responsive **Arabic RTL** interface.

> **Note:** Ships a real-time customer↔support **live chat** plus RBAC and media handling. Real-time + auth + RTL together is genuinely hard to get right.

---

## 6. Dr.pets — Pet-care Marketplace
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel 11 · React 18 · Vite · Tailwind · Framer Motion · React Router · Stripe · Sanctum

All-in-one pet-care platform: shop supplies, book vets/groomers, community.
- Decoupled Laravel API + React SPA (proxied dev at :5173 → :8000).
- Role-based access: admin / provider / viewer.

> **Note:** Stripe payments, a consistent `{ data, success, message }` API envelope, and a **demo-mode fallback** so the UI keeps working when the backend is offline.

---

## 7. Petit Monde — Children's Fashion Store
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel 12 · React 18 · Vite · Tailwind · Framer Motion · Spatie Permission · Axios

Children's-fashion storefront with a seeded, realistic catalog (4 categories, 16 products, 248 variants, 4 branches, 140 orders).
- Product variants, multi-branch inventory, employees.
- Admin analytics: top customers by spend, per-employee sales, branch performance.
- Four-role RBAC (admin / manager / employee / customer).

> **Note:** Models real retail complexity — variants and multi-branch inventory — not a single flat product table.

---

## 8. Soaply — Artisan Soap E-commerce
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel 11 (API) · React · MySQL · Sanctum · Context API · Axios · Tailwind

Mobile-first storefront for handmade soap with real-time search/filter and a Context-API cart.

> **Note:** Token-managed Axios interceptors handle auth transparently; MySQL schema optimized around products/categories/orders. Clean decoupled SPA.

---

## 9. Todo Fullstack — Fundamentals, done right
**Source:** _Not published._
**Live Demo:** local demo under `demos/`.
**Stack:** Laravel · React · Material UI · REST · MySQL · Axios

Full CRUD todo app with animated transitions, cleanly split into `backend-api` and `frontend-client`.

> **Note:** Proof the basics ship to a professional standard — REST conventions + polished MUI UI.

---

### Repos intentionally left off the portfolio
- **Ramadan** — early Laravel project, no custom README yet. *(Add a README + screenshots and it can join the grid.)*
- **test**, **test2** — scratch/learning repos. Recommend making them private so the profile reads clean.
