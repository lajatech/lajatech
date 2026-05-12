# Azany Car Blog — Full Project Context for AI Assistants

> **Share this file** with any AI code assistant at session start to give it complete context
> about the product, design system, architecture, and phased implementation plan.
> Last updated: May 2026 | Version 1.0

---

## Table of Contents

1. [Product Summary](#1-product-summary)
2. [User Roles & Permissions](#2-user-roles--permissions)
3. [Tech Stack](#3-tech-stack)
4. [Design System — Tokens & Theme](#4-design-system--tokens--theme)
5. [Project Structure (Recommended)](#5-project-structure-recommended)
6. [Feature Inventory (F0–F10)](#6-feature-inventory-f0f10)
7. [Data Models](#7-data-models)
8. [Phased Implementation Plan](#8-phased-implementation-plan)
9. [Key Engineering Rules](#9-key-engineering-rules)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Glossary](#11-glossary)

---

## 1. Product Summary

**Azany Car Blog** is a globally accessible, nationally scoped car marketplace connecting verified buyers with licensed dealerships. Listings are localised to the user's home country by default.

**What the platform does:**
- Time-bound auction/bidding on vehicle listings
- Post-bid inspection scheduling (bridges digital auction → physical transaction)
- AI-powered personalised vehicle recommendations
- Dealer self-service listing management with admin moderation

**What the platform does NOT do (V1):**
- No payment processing — all financial transactions are off-platform between buyer and dealer
- No integration with national motor registries for VIN validation (algorithmic check only)
- No native mobile app (web-first; native app is Phase 2)
- No physical inspection management — only the scheduling handshake

**KPIs (Year 1):**
| Metric | Target |
|---|---|
| Registered Dealers | 500 across 10 countries |
| Active Listings | 5,000+ live at any time |
| Registered Buyers | 50,000+ |
| Bid-to-Inspection Conversion | >60% of won bids |
| Listing Approval Rate | >85% first-time approval |
| AI Recommendation CTR | >30% |
| Platform Uptime | 99.9% |

---

## 2. User Roles & Permissions

| Role | Description | Key Permissions |
|---|---|---|
| **Buyer** | Individual purchasing a vehicle | Browse, bid, save, watchlist, AI suggestions, messaging |
| **Dealer** | Licensed dealership / seller | Create/edit/delete listings, respond to bids, view analytics, manage inspection slots |
| **Admin** | Internal Azany staff | Moderate listings, manage users, view reports, configure fees |
| **Super Admin** | Senior operations staff | All Admin rights + system configuration, fee matrix, country management, feature flags |

**Auth rules:**
- Admin accounts cannot use SSO (Google) — email/password only
- Unverified email accounts cannot place bids, create listings, or access protected areas
- Dealers must be document-verified before listing privileges are granted
- Dealers with active listings cannot delete their account

---

## 3. Tech Stack

> These are the confirmed/recommended choices. Confirm with your team lead before deviating.

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Component Library | shadcn/ui |
| Font: Sans | Inter |
| Font: Serif | Source Serif 4 |
| Font: Mono | JetBrains Mono |
| State Management | Zustand (client) / React Query (server state) |
| Auth | NextAuth.js v5 (JWT, Google OAuth) |
| Database ORM | Prisma |
| Real-time | WebSockets (auction timers, notifications) |
| i18n | react-i18next |
| Email | Resend or similar transactional email provider |
| AI Engine | Third-party ML API or in-house (post-launch) |
| SEO | Next.js SSR/SSG for all listing pages; Schema.org structured data |
| Geo-IP | Third-party IP geolocation API |
| FX Rates | Third-party exchange rate API (daily refresh) |
| Accessibility | WCAG 2.1 Level AA |

---

## 4. Design System — Tokens & Theme

### 4.1 globals.css (full source)

Paste this verbatim into `src/app/globals.css` (or your project's global CSS entry):

```css
@import "tailwindcss";

@custom-variant dark (&:is(.dark *));

:root {
  --background: oklch(1.0000 0 0);
  --foreground: oklch(0.3211 0 0);
  --card: oklch(1.0000 0 0);
  --card-foreground: oklch(0.3211 0 0);
  --popover: oklch(1.0000 0 0);
  --popover-foreground: oklch(0.3211 0 0);
  --primary: oklch(0.4607 0.1817 260.5355);
  --primary-foreground: oklch(1.0000 0 0);
  --secondary: oklch(0.9670 0.0029 264.5419);
  --secondary-foreground: oklch(0.4461 0.0263 256.8018);
  --muted: oklch(0.9846 0.0017 247.8389);
  --muted-foreground: oklch(0.5510 0.0234 264.3637);
  --accent: oklch(0.9514 0.0250 236.8242);
  --accent-foreground: oklch(0.3791 0.1378 265.5222);
  --destructive: oklch(0.6368 0.2078 25.3313);
  --destructive-foreground: oklch(1.0000 0 0);
  --border: oklch(0.9276 0.0058 264.5313);
  --input: oklch(0.9276 0.0058 264.5313);
  --ring: oklch(0.6231 0.1880 259.8145);
  --chart-1: oklch(0.6231 0.1880 259.8145);
  --chart-2: oklch(0.5461 0.2152 262.8809);
  --chart-3: oklch(0.4882 0.2172 264.3763);
  --chart-4: oklch(0.4244 0.1809 265.6377);
  --chart-5: oklch(0.3791 0.1378 265.5222);
  --sidebar: oklch(1.0000 0 0);
  --sidebar-foreground: oklch(0.3211 0 0);
  --sidebar-primary: oklch(0.4607 0.1817 260.5355);
  --sidebar-primary-foreground: oklch(1.0000 0 0);
  --sidebar-accent: oklch(0.9514 0.0250 236.8242);
  --sidebar-accent-foreground: oklch(0.3791 0.1378 265.5222);
  --sidebar-border: oklch(0.9276 0.0058 264.5313);
  --sidebar-ring: oklch(0.6231 0.1880 259.8145);
  --font-sans: Inter, sans-serif;
  --font-serif: Source Serif 4, serif;
  --font-mono: JetBrains Mono, monospace;
  --radius: 0.375rem;
  --shadow-x: 0;
  --shadow-y: 1px;
  --shadow-blur: 3px;
  --shadow-spread: 0px;
  --shadow-opacity: 0.1;
  --shadow-color: oklch(0 0 0);
  --shadow-2xs: 0 1px 3px 0px hsl(0 0% 0% / 0.05);
  --shadow-xs: 0 1px 3px 0px hsl(0 0% 0% / 0.05);
  --shadow-sm: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 1px 2px -1px hsl(0 0% 0% / 0.10);
  --shadow: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 1px 2px -1px hsl(0 0% 0% / 0.10);
  --shadow-md: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 2px 4px -1px hsl(0 0% 0% / 0.10);
  --shadow-lg: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 4px 6px -1px hsl(0 0% 0% / 0.10);
  --shadow-xl: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 8px 10px -1px hsl(0 0% 0% / 0.10);
  --shadow-2xl: 0 1px 3px 0px hsl(0 0% 0% / 0.25);
  --tracking-normal: 0em;
  --spacing: 0.25rem;
}

.dark {
  --background: oklch(0.2046 0 0);
  --foreground: oklch(0.9219 0 0);
  --card: oklch(0.2686 0 0);
  --card-foreground: oklch(0.9219 0 0);
  --popover: oklch(0.2686 0 0);
  --popover-foreground: oklch(0.9219 0 0);
  --primary: oklch(0.6231 0.1880 259.8145);
  --primary-foreground: oklch(1.0000 0 0);
  --secondary: oklch(0.2686 0 0);
  --secondary-foreground: oklch(0.9219 0 0);
  --muted: oklch(0.2393 0 0);
  --muted-foreground: oklch(0.7155 0 0);
  --accent: oklch(0.3791 0.1378 265.5222);
  --accent-foreground: oklch(0.8823 0.0571 254.1284);
  --destructive: oklch(0.6368 0.2078 25.3313);
  --destructive-foreground: oklch(1.0000 0 0);
  --border: oklch(0.3715 0 0);
  --input: oklch(0.3715 0 0);
  --ring: oklch(0.6231 0.1880 259.8145);
  --chart-1: oklch(0.7137 0.1434 254.6240);
  --chart-2: oklch(0.6231 0.1880 259.8145);
  --chart-3: oklch(0.5461 0.2152 262.8809);
  --chart-4: oklch(0.4882 0.2172 264.3763);
  --chart-5: oklch(0.4244 0.1809 265.6377);
  --sidebar: oklch(0.2046 0 0);
  --sidebar-foreground: oklch(0.9219 0 0);
  --sidebar-primary: oklch(0.6231 0.1880 259.8145);
  --sidebar-primary-foreground: oklch(1.0000 0 0);
  --sidebar-accent: oklch(0.3791 0.1378 265.5222);
  --sidebar-accent-foreground: oklch(0.8823 0.0571 254.1284);
  --sidebar-border: oklch(0.3715 0 0);
  --sidebar-ring: oklch(0.6231 0.1880 259.8145);
  --font-sans: Inter, sans-serif;
  --font-serif: Source Serif 4, serif;
  --font-mono: JetBrains Mono, monospace;
  --radius: 0.375rem;
  --shadow-x: 0;
  --shadow-y: 1px;
  --shadow-blur: 3px;
  --shadow-spread: 0px;
  --shadow-opacity: 0.1;
  --shadow-color: oklch(0 0 0);
  --shadow-2xs: 0 1px 3px 0px hsl(0 0% 0% / 0.05);
  --shadow-xs: 0 1px 3px 0px hsl(0 0% 0% / 0.05);
  --shadow-sm: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 1px 2px -1px hsl(0 0% 0% / 0.10);
  --shadow: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 1px 2px -1px hsl(0 0% 0% / 0.10);
  --shadow-md: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 2px 4px -1px hsl(0 0% 0% / 0.10);
  --shadow-lg: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 4px 6px -1px hsl(0 0% 0% / 0.10);
  --shadow-xl: 0 1px 3px 0px hsl(0 0% 0% / 0.10), 0 8px 10px -1px hsl(0 0% 0% / 0.10);
  --shadow-2xl: 0 1px 3px 0px hsl(0 0% 0% / 0.25);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
  --color-chart-4: var(--chart-4);
  --color-chart-5: var(--chart-5);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);

  --font-sans: var(--font-sans);
  --font-mono: var(--font-mono);
  --font-serif: var(--font-serif);

  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);

  --shadow-2xs: var(--shadow-2xs);
  --shadow-xs: var(--shadow-xs);
  --shadow-sm: var(--shadow-sm);
  --shadow: var(--shadow);
  --shadow-md: var(--shadow-md);
  --shadow-lg: var(--shadow-lg);
  --shadow-xl: var(--shadow-xl);
  --shadow-2xl: var(--shadow-2xl);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

### 4.2 Token Reference (human-readable)

| Token | Light | Dark | Usage |
|---|---|---|---|
| `--background` | White | Near-black `#1a1a1a` equiv | Page background |
| `--foreground` | Dark grey | Off-white | Body text |
| `--card` | White | Slightly lifted dark | Card surfaces |
| `--primary` | Indigo-blue | Lighter indigo | Primary buttons, links, active states |
| `--primary-foreground` | White | White | Text on primary |
| `--secondary` | Very light indigo-grey | Dark card colour | Secondary buttons |
| `--muted` | Near-white | Slightly darker than bg | Muted backgrounds |
| `--muted-foreground` | Medium grey | Light grey | Placeholder, secondary text |
| `--accent` | Light sky blue | Deep indigo | Hover states, highlighted rows |
| `--destructive` | Red-orange | Red-orange | Delete, reject, error |
| `--border` | Light grey | Medium-dark grey | Borders, dividers |
| `--ring` | Medium indigo | Medium indigo | Focus rings |
| `--chart-1..5` | Blue gradient (dark→light) | Blue gradient (light→dark) | Data visualisation |
| `--sidebar-*` | Mirrors root | Mirrors dark | Sidebar nav |

### 4.3 Typography Scale

| Variable | Font | Use case |
|---|---|---|
| `--font-sans` | Inter | All UI text, labels, body |
| `--font-serif` | Source Serif 4 | Marketing headings, editorial content |
| `--font-mono` | JetBrains Mono | Code, VIN display, technical data |

### 4.4 Radius & Shadow Scale

- `--radius`: `0.375rem` — base, applied to cards, inputs, buttons
- `--radius-sm`: `calc(var(--radius) - 4px)` — badges, tags
- `--radius-xl`: `calc(var(--radius) + 4px)` — modals, sheets
- Shadows range from `--shadow-2xs` (near-flat) to `--shadow-2xl` (deep cards/modals)

### 4.5 Dark Mode

Dark mode is class-based (`.dark` on `<html>`). The custom variant is:

```css
@custom-variant dark (&:is(.dark *));
```

Always use semantic tokens (e.g., `bg-background`, `text-foreground`, `border-border`) — **never** hardcode `#hex` or `oklch()` values directly in components.

---

## 5. Project Structure (Recommended)

```
src/
├── app/
│   ├── (auth)/                  # Login, Register, Forgot Password, 2FA
│   ├── (buyer)/                 # Buyer-facing pages
│   │   ├── dashboard/
│   │   ├── listings/
│   │   │   └── [id]/
│   │   ├── bids/
│   │   ├── watchlist/
│   │   └── profile/
│   ├── (dealer)/                # Dealer portal
│   │   ├── dashboard/
│   │   ├── listings/
│   │   │   ├── new/
│   │   │   └── [id]/edit/
│   │   ├── bids/
│   │   ├── inspections/
│   │   └── settings/
│   ├── (admin)/                 # Admin & Super Admin
│   │   ├── dashboard/
│   │   ├── listings/moderation/
│   │   ├── users/
│   │   ├── dealers/
│   │   ├── fees/
│   │   ├── flags/
│   │   └── config/
│   ├── api/                     # Route handlers
│   │   ├── auth/
│   │   ├── listings/
│   │   ├── bids/
│   │   ├── inspections/
│   │   ├── notifications/
│   │   └── ai/
│   ├── globals.css
│   └── layout.tsx
├── components/
│   ├── ui/                      # shadcn/ui primitives (auto-generated)
│   ├── layout/                  # Navbar, Sidebar, Footer
│   ├── listings/                # ListingCard, ListingGallery, ListingForm
│   ├── bidding/                 # BidModal, BidHistory, AuctionTimer
│   ├── inspections/             # ScheduleModal, SlotPicker, StatusBadge
│   ├── notifications/           # NotificationBell, NotificationList
│   ├── ai/                      # ForYouPanel, AISearchBar, PriceAlert
│   ├── dashboard/               # StatsCard, ActivityFeed
│   └── shared/                  # CountrySelector, CurrencyDisplay, VerifiedBadge
├── lib/
│   ├── auth.ts                  # NextAuth config
│   ├── db.ts                    # Prisma client
│   ├── utils.ts                 # cn(), formatCurrency(), formatDate()
│   ├── validations/             # Zod schemas per feature
│   └── constants.ts             # Enums: ListingStatus, BidStatus, InspectionStatus
├── hooks/
│   ├── useAuctionTimer.ts
│   ├── useCountry.ts
│   └── useNotifications.ts
├── stores/                      # Zustand stores
│   ├── useAuthStore.ts
│   └── useUIStore.ts
└── types/
    └── index.ts                 # Shared TypeScript types
```

---

## 6. Feature Inventory (F0–F10)

### F0 — Authentication & Account Management

| Sub-feature | Description | Notes |
|---|---|---|
| F0.1 | Email registration for all roles | Password: 8+ chars, 1 uppercase, 1 number, 1 special char. Email verification required. Duplicate email detection. |
| F0.2 | Google SSO (Buyers & Dealers only) | OAuth 2.0. Auto-creates Azany account on first login. Links if email already exists. Admins excluded. |
| F0.3 | 2FA via Email OTP | Opt-in. 6-digit OTP, valid 10 min, single-use. Max 5 attempts then 30-min lockout. "New login detected" email on success. |
| F0.4 | Session management | JWT. Default: 7 days (Buyers), 24 hours (Admins). "Remember device" = 30 days. Multi-device concurrent sessions. Revocable from settings. |
| F0.5 | Password reset | Email link, expires 1 hour, single-use. Admin can trigger for any user. |
| F0.6 | Account deactivation & deletion | Soft delete (pause + hide). Hard delete: 14-day cooldown. Dealers with active listings blocked from deletion. |

**Status transitions for accounts:**
`Active → Deactivated (soft) → Pending Deletion (14 days) → Deleted`
`Active → Suspended (admin) → Reinstated or Permanently Deleted`

---

### F1 — Buyer Portal

| Sub-feature | Description | Notes |
|---|---|---|
| F1.1 | Buyer registration & onboarding | Country of residence set at signup (determines default listing geo). 3-screen onboarding: vehicle type, budget, fuel type, transmission. Skippable. |
| F1.2 | Vehicle search & discovery | Full-text search with autocomplete. Advanced filters: make, model, year, price, mileage, fuel, transmission, body, colour, condition, country. Default to buyer's country. "Browse Other Countries" toggle. Sort: relevance, price, newest, ending soon. Listing card: thumbnail, make/model/year, price range, auction end time, dealer, location. Pagination + infinite scroll (mobile = infinite). |
| F1.3 | Vehicle detail page | Gallery: up to 30 images (zoom + swipe). Video embed (YouTube/Vimeo). Full specs (VIN masked). Dealer card with rating + verified badge. Live bid counter + auction countdown. "Place Bid" (login-gated). "Save to Watchlist". "Share Listing". |
| F1.4 | Buyer profile & preferences | Personal info (name, country, phone, photo). Preferences panel (makes, budget, fuel, transmission, body). Bid history (active/won/lost). Saved searches with match alerts. Watchlist. |
| F1.5 | Buyer dashboard | Cards: Active Bids, Won Auctions, Pending Inspections, Saved Listings. Recent activity feed. AI Suggestions panel. Upcoming inspection calendar links. |

---

### F2 — Dealer Portal

| Sub-feature | Description | Notes |
|---|---|---|
| F2.1 | Dealer registration & verification | Fields: business name, registration number, country, contact person, email, phone, address. Docs: business cert, dealer licence, proof of address. Status: "Pending Verification" until admin approval. Verified badge on approval. Rejection with reasons + resubmit option. |
| F2.2 | Dealer dashboard | Cards: Active Listings, Pending Listings, Closed Listings, Active Bids, Won Bids awaiting inspection. Fee summary. Quick-create listing. Notification panel. Analytics: views, bids, watchlist saves, conversion. |
| F2.3 | Fee management | Fees set by admin (per country + vehicle price range). Dealers see fee preview before submitting listing. Invoices/receipts in Settings > Billing. Fee dispute via support ticket. |
| F2.4 | Dealer profile & branding | Logo, cover image, description, website, social links. Public profile lists all active listings + aggregate ratings. Buyers can follow dealer. |

---

### F3 — Listing Management

| Sub-feature | Description | Notes |
|---|---|---|
| F3.1 | Listing creation | **Required:** Make, Model, Year, Variant, VIN/Chassis, Odometer, Fuel type, Transmission, Body type, Condition, Starting bid, Auction duration (24h–30 days), Country (auto), 5–30 photos (JPEG/PNG/WEBP ≤10MB each), Description (min 100 chars). **Optional:** Video URL, service history, accident declaration, previous owners, reserve price, tags. |
| F3.2 | Listing guidelines | Real photos only (no stock/watermarks). 5 required angles (front, rear, driver side, passenger side, interior dashboard). Accurate description — misrepresentation = removal + potential suspension. No personal contact info in listings. No external platform links. Salvage/flood vehicles must be declared. |
| F3.3 | Submission & approval workflow | Dealer submits → Pending Review → Admin reviews (SLA: 24h) → Approved (timer starts) OR Rejected (reasons required). Admin can "Request More Info". Edits to key fields (price, VIN, photos) re-trigger approval. |
| F3.4 | Listing lifecycle | Draft → Pending Review → (More Info Requested) → Rejected → Live/Active → Auction Ended → Sold/Closed OR Expired. Admin can set "Removed". |

**Listing status enum:**
`DRAFT | PENDING_REVIEW | MORE_INFO_REQUESTED | REJECTED | LIVE | AUCTION_ENDED | SOLD | EXPIRED | REMOVED`

---

### F4 — Bidding System

| Sub-feature | Description | Notes |
|---|---|---|
| F4.1 | Placing a bid | Must be registered + email verified. Bid ≥ current highest + minimum increment. Increment: configurable per country (default 1% of current bid). Auto-bid (proxy): set max, system increments automatically. Bids are final — no cancellation. Confirmation modal before submit. No self-bidding. |
| F4.2 | Bid history & transparency | Public bid history with anonymised usernames (`Buyer_****23`). Live auction countdown (WebSocket synced). Anti-sniping: bid in last 5 min extends auction by 5 min. |
| F4.3 | Auction closing & winner | Highest bid wins at expiry. Reserve not met → "Reserve Not Met" status → dealer may relist or negotiate off-platform. Winner notified immediately (email + in-app). Losers notified with final price (anonymised). Winner has 48h to schedule inspection or win is forfeited to next-highest bidder. |
| F4.4 | Bid management for buyers | Active Bids dashboard: standing (leading/outbid), end time. Immediate outbid notifications (email + push). Per-listing price range alerts. |

---

### F5 — Inspection Scheduling

| Sub-feature | Description | Notes |
|---|---|---|
| F5.1 | Post-win inspection request | Winner sees "Schedule Inspection" CTA in dashboard + email. Buyer selects from dealer-provided slots. Dealer sets available windows (date, time, location) in dashboard. Buyer can propose alternative → dealer accepts/declines. Confirmed inspection generates `.ics` calendar invite for both. |
| F5.2 | Scheduling workflow | Auction ends → winner notified → buyer selects slot → dealer confirms → both get email + calendar invite → reminders at 24h and 2h before. |
| F5.3 | Inspection status tracking | `AWAITING_SCHEDULING → SLOT_REQUESTED → ALTERNATIVE_PROPOSED → CONFIRMED → COMPLETED / CANCELLED / FORFEITED` |

---

### F6 — AI Suggestions Engine

| Sub-feature | Description | Notes |
|---|---|---|
| F6.1 | Preference collection | **Explicit:** onboarding questionnaire, profile preferences panel, optional post-bid feedback tags. **Implicit:** listing dwell time + scroll depth, watchlist saves, bids placed, search queries + filters, external shares. |
| F6.2 | Suggestion algorithm | Runs across full live inventory (user's country or global based on settings). "For You" section on dashboard + homepage. Min 10 suggestions, paginated in batches of 10. Each has a relevance explanation tag. Refreshes every 6h or on major events. "Not Interested" dismissal trains model. |
| F6.3 | AI Search Assistant | Natural language input: `"A reliable SUV under $20,000 with low mileage in Lagos"`. AI parses → structured filters → results + brief explanation. Search history saved per user (re-runnable, deletable). |
| F6.4 | Price intelligence alerts | "Price Drop Alert" on any saved listing or search. AI monitors price movements → notifies buyer when vehicle enters budget. Weekly "Market Insights" digest email. |

---

### F7 — Notifications & Messaging

| Channel | Use cases |
|---|---|
| Email (transactional) | Registration, 2FA OTP, bid placed, outbid, auction won/lost, inspection confirmation, listing status changes |
| In-app notifications | All real-time events while user is active |
| Push notifications (mobile) | Outbid alerts, auction ending soon, inspection reminders |
| Weekly digest email | AI market insights + top listings for buyer |

**Rules:**
- Users can opt in/out per channel per event type (Settings > Notifications)
- Transactional emails (security, 2FA, auction wins) are **mandatory** and cannot be disabled
- Marketing digest emails must include one-click unsubscribe (CAN-SPAM / GDPR compliant)

**In-platform messaging:**
- Buyer initiates from listing page; dealer responds from Dealer Dashboard > Messages
- Threads are per-listing context
- Auto-moderation flags messages containing phone numbers, email addresses, or external URLs
- Admins can review flagged threads

---

### F8 — Admin Dashboard

| Sub-feature | Description | Notes |
|---|---|---|
| F8.1 | Overview & analytics | Live metrics: total users, active listings, live auctions, bids today. Trend charts. Country-level filters. Top dealers. Flagged items queue. |
| F8.2 | User & dealer management | Search/filter by name, email, country, date, status, role. View full profile + bid history. Actions: Approve/Reject Dealer, Suspend, Deactivate, Delete. Bulk actions + CSV export. Full audit log per action (admin ID + timestamp). |
| F8.3 | Listing moderation | Moderation queue sorted by oldest first. One-click Approve / Reject (with predefined reason taxonomy + free text) / Request More Info. Private admin notes per listing. Resubmissions flagged. SLA tracker: amber (approaching 24h) / red (breached). |
| F8.4 | Fee configuration (Super Admin) | Fee matrix: Country × Price Range × Fee Amount (fixed or %). Currency-specific amounts. Future-dated effective dates with dealer advance notice. Historical fee versioning + audit trail. |
| F8.5 | Content & flag moderation | Any user can flag listings, messages, or dealer profiles. Flags Queue: flag reason + reporter. Admin actions: Dismiss Flag, Remove Content, Warn User, Suspend User. Repeated-flagger pattern detection. |
| F8.6 | Platform configuration (Super Admin) | Enable/disable countries. Currency display per country. Bid increment settings per country. Auction duration limits per country. Maintenance mode toggle + user banner. Feature flags per country or globally (e.g., AI Assistant, Video listings). |
| F8.7 | Reporting & exports | CSV/PDF exports: user registrations, active listings, bid activity, fee revenue, moderation actions. Scheduled reports (weekly/monthly via email). Custom date range filtering. |

---

### F9 — Globalisation & Localisation

| Sub-feature | Description | Notes |
|---|---|---|
| F9.1 | Country detection & routing | Geo-IP on first visit → routes to localised experience. Country selector always visible in top nav. Home country stored in user profile. "Global Browse" toggle available. |
| F9.2 | Currency display | Prices in local currency of listing country. Indicative conversion in buyer's home currency (not contractual). FX rates updated daily. Locale-standard formatting (₦, £, $). |
| F9.3 | Language & i18n | English at launch. Infrastructure: react-i18next, externalised language files. Phase 2: French, Arabic, Portuguese, Spanish. Locale-aware date/time/number formatting. |

---

### F10 — Compliance, Safety & Moderation

| Sub-feature | Description | Notes |
|---|---|---|
| F10.1 | Dealer verification | Document verification before listing privileges. VIN check: ISO 3779 format algorithm (no national registry integration in V1). Duplicate VIN triggers admin alert. Re-verification on business detail changes. |
| F10.2 | Fraud prevention | Duplicate account detection (email + phone + IP). Bid manipulation detection (self-bidding via multiple accounts). Rate limiting on bid placement (anti-bot). IP-based suspicious activity → automatic temporary blocks. |
| F10.3 | Data privacy & GDPR | Privacy Policy + Terms accepted at registration. DSAR (data export) within 30 days. Deletion: personal data purged within 30 days (subject to legal retention). Cookie consent banner on first visit. All PII encrypted at rest (AES-256) and in transit (TLS 1.3+). |
| F10.4 | Content policy enforcement | Automated image scanning on upload: non-vehicle images, explicit content, watermarks, stock photo signatures. Keyword filters on descriptions and messages. Three-strikes for dealers: 1st = warning, 2nd = listing suspended, 3rd = account suspended pending review. |

---

## 7. Data Models

The following models are the core entities. Use these as the basis for your Prisma schema.

### User

```prisma
model User {
  id              String    @id @default(cuid())
  email           String    @unique
  emailVerified   DateTime?
  name            String?
  passwordHash    String?
  role            Role      @default(BUYER)
  countryCode     String
  profilePhoto    String?
  phone           String?
  twoFactorEnabled Boolean  @default(false)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  deletedAt       DateTime?
  suspendedAt     DateTime?
  suspendedUntil  DateTime?

  // Relations
  sessions        Session[]
  bids            Bid[]
  watchlist       WatchlistItem[]
  savedSearches   SavedSearch[]
  messages        Message[]
  notifications   Notification[]
  preferences     UserPreference?
  inspections     Inspection[]    @relation("BuyerInspections")
}

enum Role {
  BUYER
  DEALER
  ADMIN
  SUPER_ADMIN
}
```

### Dealer

```prisma
model Dealer {
  id                    String         @id @default(cuid())
  userId                String         @unique
  user                  User           @relation(fields: [userId], references: [id])
  businessName          String
  businessRegNumber     String
  countryCode           String
  contactPerson         String
  phone                 String
  address               String
  logoUrl               String?
  coverImageUrl         String?
  description           String?
  websiteUrl            String?
  verificationStatus    DealerStatus   @default(PENDING)
  verifiedAt            DateTime?
  rejectionReason       String?
  listings              Listing[]
  feeTier               String?
  createdAt             DateTime       @default(now())
}

enum DealerStatus {
  PENDING
  VERIFIED
  REJECTED
  SUSPENDED
}
```

### Listing

```prisma
model Listing {
  id              String        @id @default(cuid())
  dealerId        String
  dealer          Dealer        @relation(fields: [dealerId], references: [id])
  make            String
  model           String
  year            Int
  variant         String?
  vin             String
  odometer        Int?
  fuelType        FuelType
  transmission    Transmission
  bodyType        BodyType
  condition       Condition
  description     String
  startingBid     Decimal
  reservePrice    Decimal?
  auctionStart    DateTime?
  auctionEnd      DateTime?
  status          ListingStatus @default(DRAFT)
  countryCode     String
  photos          ListingPhoto[]
  videoUrl        String?
  tags            String[]
  serviceHistory  String?
  accidentHistory Boolean       @default(false)
  previousOwners  Int?
  adminNote       String?
  rejectionReason String?
  bids            Bid[]
  watchlistItems  WatchlistItem[]
  messages        Message[]
  flags           Flag[]
  inspection      Inspection?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
}

enum ListingStatus {
  DRAFT
  PENDING_REVIEW
  MORE_INFO_REQUESTED
  REJECTED
  LIVE
  AUCTION_ENDED
  SOLD
  EXPIRED
  REMOVED
}
```

### Bid

```prisma
model Bid {
  id          String   @id @default(cuid())
  listingId   String
  listing     Listing  @relation(fields: [listingId], references: [id])
  buyerId     String
  buyer       User     @relation(fields: [buyerId], references: [id])
  amount      Decimal
  maxAmount   Decimal? // proxy bid ceiling
  isProxy     Boolean  @default(false)
  isWinning   Boolean  @default(false)
  createdAt   DateTime @default(now())
}
```

### Inspection

```prisma
model Inspection {
  id              String           @id @default(cuid())
  listingId       String           @unique
  listing         Listing          @relation(fields: [listingId], references: [id])
  buyerId         String
  buyer           User             @relation("BuyerInspections", fields: [buyerId], references: [id])
  dealerId        String
  status          InspectionStatus @default(AWAITING_SCHEDULING)
  scheduledAt     DateTime?
  confirmedAt     DateTime?
  completedAt     DateTime?
  location        String?
  notes           String?
  createdAt       DateTime         @default(now())
}

enum InspectionStatus {
  AWAITING_SCHEDULING
  SLOT_REQUESTED
  ALTERNATIVE_PROPOSED
  CONFIRMED
  COMPLETED
  CANCELLED
  FORFEITED
}
```

### FeeMatrix

```prisma
model FeeMatrix {
  id              String   @id @default(cuid())
  countryCode     String
  minPrice        Decimal
  maxPrice        Decimal?
  feeAmount       Decimal
  feeType         FeeType  @default(FIXED)
  currencyCode    String
  effectiveFrom   DateTime
  createdBy       String
  createdAt       DateTime @default(now())
}

enum FeeType {
  FIXED
  PERCENTAGE
}
```

---

## 8. Phased Implementation Plan

### Phase 1 — Foundation & Auth (Weeks 1–3)

**Goal:** Running app with auth, routing, and design system wired up.

- [ ] Next.js 15 project init with TypeScript + Tailwind v4
- [ ] Apply `globals.css` design tokens (Section 4.1)
- [ ] Configure shadcn/ui components
- [ ] Set up Inter / Source Serif 4 / JetBrains Mono via `next/font`
- [ ] Prisma schema: User, Session models
- [ ] NextAuth.js v5: email/password + Google OAuth
- [ ] Email verification flow (F0.1)
- [ ] Password reset flow (F0.5)
- [ ] 2FA via Email OTP — opt-in (F0.3)
- [ ] Session management: JWT, expiry config, "Remember device" (F0.4)
- [ ] Account deactivation / deletion flows (F0.6)
- [ ] Role-based route protection middleware
- [ ] Dark mode toggle (class-based, persisted to localStorage)

**Deliverable:** Auth system fully functional for all 4 roles.

---

### Phase 2 — Buyer Portal & Listings Browse (Weeks 4–6)

**Goal:** Buyers can discover and view listings (read-only).

- [ ] Prisma schema: Listing, ListingPhoto, Dealer models
- [ ] Buyer registration + onboarding flow (F1.1)
- [ ] Vehicle search page with filters + sort (F1.2)
- [ ] Listing cards component
- [ ] Vehicle detail page: gallery, specs, dealer card (F1.3)
- [ ] Geo-IP country detection + country selector (F9.1)
- [ ] Currency display + FX API integration (F9.2)
- [ ] i18next setup with English locale (F9.3)
- [ ] Buyer profile page + preferences (F1.4)
- [ ] Buyer dashboard: stat cards + activity feed (F1.5)
- [ ] Watchlist (save/unsave listing) (F1.4)
- [ ] Saved searches (F1.4)

**Deliverable:** Buyers can fully browse the platform (listings are seeded/mocked at this stage).

---

### Phase 3 — Dealer Portal & Listing Management (Weeks 7–9)

**Goal:** Dealers can self-serve listings through the full lifecycle.

- [ ] Dealer registration + document upload (F2.1)
- [ ] Dealer verification status UI (pending/approved/rejected)
- [ ] Dealer dashboard: stat cards, notification panel, analytics (F2.2)
- [ ] Listing creation form — all required + optional fields (F3.1)
- [ ] Photo upload: multi-file, validation, preview (F3.1)
- [ ] Listing guidelines page (F3.2)
- [ ] Listing submission → Pending Review state (F3.3)
- [ ] Listing edit + resubmit flow (F3.3)
- [ ] Listing lifecycle status display (F3.4)
- [ ] Inspection slot management for dealers (F5.1)
- [ ] Dealer profile + branding page (F2.4)
- [ ] Fee preview during listing creation (F2.3)

**Deliverable:** Dealers can create, manage, and resubmit listings end-to-end.

---

### Phase 4 — Admin Dashboard & Moderation (Weeks 10–12)

**Goal:** Admins can moderate all content and manage users.

- [ ] Admin layout with sidebar navigation
- [ ] Admin overview: live metrics + trend charts (F8.1)
- [ ] Listing moderation queue (oldest first, SLA tracker) (F8.3)
- [ ] Listing detail view in queue: approve / reject / request info (F8.3)
- [ ] Predefined rejection reason taxonomy (configurable by Super Admin) (F8.3)
- [ ] Private admin notes per listing (F8.3)
- [ ] Dealer verification: approve / reject with reason (F8.2)
- [ ] User & dealer management: search, filter, suspend, delete (F8.2)
- [ ] Audit log per user/dealer account (F8.2)
- [ ] Content flag queue + actions (F8.5)
- [ ] Fee matrix editor (Super Admin) (F8.4)
- [ ] Platform configuration: countries, bid increments, feature flags (F8.6)
- [ ] Reports + exports: CSV/PDF, custom date range (F8.7)
- [ ] Scheduled reports config (F8.7)

**Deliverable:** Full admin control plane operational.

---

### Phase 5 — Bidding System (Weeks 13–15)

**Goal:** Live auction + bidding is fully functional.

- [ ] Prisma schema: Bid model
- [ ] Auction timer: WebSocket server + client sync (±1s accuracy) (F4.2)
- [ ] Bid placement UI: validation, confirmation modal (F4.1)
- [ ] Proxy/auto-bid logic (F4.1)
- [ ] Anti-sniping: extend auction by 5 min if bid in last 5 min (F4.2)
- [ ] Bid history: public, anonymised usernames (F4.2)
- [ ] Auction closing logic: winner determination (F4.3)
- [ ] Reserve price handling: "Reserve Not Met" flow (F4.3)
- [ ] Winner notification: email + in-app (F4.3)
- [ ] Loser notifications with final price (F4.3)
- [ ] 48h forfeit window + next-bidder escalation (F4.3)
- [ ] Active Bids dashboard for buyers (F4.4)
- [ ] Outbid notifications: email + push (F4.4)
- [ ] Self-bid prevention (F4.1)
- [ ] Bid rate limiting (F10.2)

**Deliverable:** Auction lifecycle works end-to-end including winner escalation.

---

### Phase 6 — Inspection Scheduling (Week 16)

**Goal:** Post-win inspection handshake is fully operational.

- [ ] Prisma schema: Inspection model
- [ ] "Schedule Inspection" CTA on winner dashboard + email (F5.1)
- [ ] Slot selection UI: buyer views dealer availability (F5.1)
- [ ] Alternative slot proposal flow (F5.1)
- [ ] Confirmation: `.ics` calendar invite generation for both parties (F5.1)
- [ ] Inspection status tracker (F5.3)
- [ ] Reminder notifications: 24h + 2h before appointment (F5.2)
- [ ] Forfeiture: 48h window enforcement + next-bidder notification (F5.3)

**Deliverable:** Complete inspection scheduling workflow operational.

---

### Phase 7 — Notifications, Messaging & Real-time (Weeks 17–18)

**Goal:** All communication channels wired up.

- [ ] In-app notification centre (bell icon, unread count, list) (F7.1)
- [ ] Email templates for all transactional events (F7.1)
- [ ] Push notification integration (F7.1)
- [ ] Weekly digest email: market insights (F7.1)
- [ ] Notification preferences per channel per event type (F7.2)
- [ ] Mandatory transactional email enforcement (no opt-out) (F7.2)
- [ ] CAN-SPAM / GDPR compliant unsubscribe for digests (F7.2)
- [ ] In-platform messaging: buyer → dealer per listing (F7.3)
- [ ] Auto-moderation of messages: flag contact info + external URLs (F7.3)
- [ ] Admin message review for flagged threads (F7.3)

**Deliverable:** Full notification and messaging system live.

---

### Phase 8 — AI Suggestions Engine (Weeks 19–21)

**Goal:** Personalised recommendation system active.

- [ ] Preference data model + collection on onboarding (F6.1)
- [ ] Behavioural signal logging: dwell time, scroll, watchlist, bids, searches (F6.1)
- [ ] Post-bid feedback tags (F6.1)
- [ ] "For You" section on buyer dashboard + homepage (F6.2)
- [ ] Relevance explanation tags on suggestions (F6.2)
- [ ] "Not Interested" dismissal + model feedback (F6.2)
- [ ] 6h suggestion refresh + event-triggered refresh (F6.2)
- [ ] AI Search Assistant: natural language → structured filters (F6.3)
- [ ] Search history: save, re-run, delete (F6.3)
- [ ] Price Drop Alerts on saved listings/searches (F6.4)
- [ ] Weekly Market Insights email (F6.4)

**Deliverable:** AI recommendation and search assistant operational.

---

### Phase 9 — Compliance, Security & Performance (Weeks 22–24)

**Goal:** Platform is secure, compliant, and performant.

- [ ] VIN format validation (ISO 3779 algorithm) (F10.1)
- [ ] Duplicate VIN detection + admin alert (F10.1)
- [ ] Duplicate account detection (email + phone + IP) (F10.2)
- [ ] Bid manipulation pattern detection (F10.2)
- [ ] IP-based suspicious activity monitoring + auto-block (F10.2)
- [ ] Automated image scanning on listing photo upload (F10.4)
- [ ] Keyword filter on descriptions and messages (F10.4)
- [ ] Three-strikes dealer policy enforcement (F10.4)
- [ ] Privacy Policy + Terms acceptance at registration (F10.3)
- [ ] DSAR: data export within 30 days (F10.3)
- [ ] Data deletion: PII purge within 30 days (F10.3)
- [ ] Cookie consent banner (F10.3)
- [ ] TLS 1.3 enforcement + AES-256 at rest (F10.3)
- [ ] SSR for all listing pages + Schema.org structured data (SEO)
- [ ] Performance audit: LCP < 2.5s on 4G, API p95 < 300ms
- [ ] WCAG 2.1 Level AA audit + fixes
- [ ] Penetration testing (third-party)

**Deliverable:** Production-ready, compliant platform.

---

## 9. Key Engineering Rules

Follow these on every task. They are not optional.

### Component authoring
- Use shadcn/ui primitives as the base — never reinvent `Button`, `Dialog`, `Input`, etc.
- Always use semantic colour tokens (`bg-primary`, `text-muted-foreground`, etc.) — never hardcode hex or oklch values in JSX/TSX.
- All components must work correctly in both light and dark mode.
- Use `cn()` from `lib/utils.ts` for conditional className merging.

### Forms
- All forms use **React Hook Form** + **Zod** validation.
- Validation schemas live in `lib/validations/`.
- Server-side validation must mirror client-side — never trust client data alone.

### Data fetching
- Use **React Query** (`@tanstack/react-query`) for all server state.
- Route handlers in `app/api/` handle mutation endpoints.
- Sensitive operations (bid placement, listing submission, admin actions) require JWT verification on the server.

### Security
- Never expose internal IDs in URLs where enumeration is a risk — use cuid or UUID.
- Bidder usernames are anonymised in public bid history (`Buyer_****23`).
- VIN/chassis numbers are masked on the listing detail page.
- No PII in error messages returned to clients.
- Rate-limit all write endpoints (bids, listing creation, OTP requests).

### Accessibility
- All interactive elements must be keyboard navigable.
- All images must have descriptive `alt` text.
- Auction timers must have `aria-live` regions for screen reader announcements.
- Forms must associate `<label>` with `<input>` correctly.

### Real-time
- Auction countdowns sync via WebSocket. The client displays the server-authoritative timer — never compute time from the client clock alone.
- Outbid notifications are delivered via WebSocket while the user is active; email/push as fallback.

### i18n
- All user-facing strings go through `t()` from react-i18next — no hardcoded English strings in JSX.
- Date, time, and number formatting uses `Intl` APIs with the user's locale.

### No payment data
- The platform must never collect, store, or transmit cardholder data. There is no payment gateway in V1.
- Fee invoices record amounts owed — not payment transactions.

---

## 10. Non-Functional Requirements

| Category | Requirement | Target |
|---|---|---|
| Performance | Largest Contentful Paint | < 2.5s on 4G mobile |
| Performance | API response time | < 300ms (p95) |
| Performance | Auction timer accuracy | ±1 second across all clients (WebSocket) |
| Scalability | Concurrent users | 50,000 at launch |
| Scalability | Active listing volume | 500,000 globally |
| Availability | Uptime SLA | 99.9% (≤ 8.7 hrs downtime/year) |
| Security | Encryption in transit | TLS 1.3 |
| Security | Encryption at rest | AES-256 |
| Security | Pen testing | Annual; critical patches within 24 hours |
| Accessibility | WCAG compliance | 2.1 Level AA |
| Mobile | Responsive design | Full feature parity on mobile web |
| SEO | Listing discoverability | SSR for all listing pages; Schema.org structured data |
| Backup | Automated backups | Daily; 30-day retention; RTO < 4 hours |

---

## 11. Glossary

| Term | Definition |
|---|---|
| Auction | Time-bound bidding event for a single vehicle listing |
| Bid | A buyer's monetary offer for a listed vehicle |
| Auto-bid / Proxy Bid | System-automated incremental bidding up to a buyer-defined maximum |
| Dealer | A registered and verified business entity that lists vehicles for sale |
| Buyer / User | A registered individual seeking to purchase a vehicle |
| Listing | A vehicle entry created by a dealer, subject to admin approval |
| Moderation Queue | Admin interface listing all content pending review |
| Reserve Price | Minimum price a dealer is willing to accept; not publicly disclosed |
| Inspection | Physical viewing and assessment of a vehicle by a buyer post-auction win |
| VIN | Vehicle Identification Number — unique 17-character identifier (ISO 3779) |
| 2FA | Two-Factor Authentication — secondary login verification via OTP |
| SSO | Single Sign-On — authentication via Google OAuth 2.0 |
| OTP | One-Time Password — single-use, time-limited authentication code |
| SLA | Service Level Agreement — committed performance standard |
| Geo-IP | Technique for inferring a user's geographic location from their IP address |
| i18n | Internationalisation — software design for multi-language support |
| LCP | Largest Contentful Paint — web performance metric for perceived load speed |
| GDPR | General Data Protection Regulation — EU data privacy regulation |
| DSAR | Data Subject Access Request — user's right to export their personal data |
| CTA | Call to Action — primary interactive element prompting user action |
| PII | Personally Identifiable Information |
| Anti-sniping | Rule extending auction by 5 min when a bid is placed in the last 5 min |
| Three-strikes | Dealer policy: warning → listing suspended → account suspended |
| Feature flag | Runtime toggle to enable/disable a feature per country or globally |

---

*Azany Car Blog — Internal Engineering Context Document v1.0 — Confidential*
*Derived from PRD v1.0 authored by Abdulmuiz Adelaja, Product Manager*
