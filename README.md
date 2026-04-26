# Online Booking Management

A full-featured booking and listing platform built with **Next.js 13 (App Router)**, **TypeScript**, and **Tailwind CSS** — covering stays, experiences, flights, and more, with authentication, multi-language support, dark mode, an interactive map, and a complete checkout flow.

[![Next.js](https://img.shields.io/badge/Next.js-13.4-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![NextAuth.js](https://img.shields.io/badge/NextAuth.js-4.23-000000?logo=auth0&logoColor=white)](https://next-auth.js.org/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-10-EF008F?logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![Sass](https://img.shields.io/badge/Sass-1.62-CC6699?logo=sass&logoColor=white)](https://sass-lang.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [What I Learned](#what-i-learned)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Screenshots](#screenshots)
- [License](#license)

---

## Overview

This project is a production-grade reservation and listing web app. It combines a modern Next.js App Router architecture with a polished, animation-rich UI that feels closer to a finished product than a starter template. Users can browse listings, filter by category, view interactive maps, pick dates, sign in, manage their profile, save favorites, and complete a checkout flow — all with seamless dark/light theming and multi-language support.

I built this to push my full-stack skills beyond CRUD apps: handling **server vs. client components**, **route groups**, **dynamic catch-all routes**, **third-party SDK integration**, and the kind of small-but-tricky UX details that separate a demo from a real product.

---

## Tech Stack

### Core Framework

| Library | Version | Purpose |
| --- | --- | --- |
| **Next.js** | 13.4 | App Router, server components, file-based routing |
| **React** | 18.2 | UI library with concurrent features |
| **TypeScript** | 5.0 | Static typing across the entire codebase |

### Styling

| Library | Version | Purpose |
| --- | --- | --- |
| **Tailwind CSS** | 3.3 | Utility-first styling |
| **Sass / SCSS** | 1.62 | Custom theme variables, font-faces, and component-scoped styles |
| **@tailwindcss/forms** | 0.5 | Sensible defaults for form inputs |
| **@tailwindcss/typography** | 0.5 | Beautiful prose styling for blog content |
| **@tailwindcss/aspect-ratio** | 0.4 | Responsive aspect-ratio control |
| **PostCSS + Autoprefixer** | 8.4 / 10.4 | CSS pipeline and vendor prefixing |

### UI & Interaction

| Library | Version | Purpose |
| --- | --- | --- |
| **@headlessui/react** | 1.7 | Accessible, unstyled UI primitives (menus, dialogs, tabs, listboxes) |
| **@heroicons/react** | 2.0 | Icon set that pairs naturally with Tailwind |
| **framer-motion** | 10.12 | Page transitions, layout animations, and micro-interactions |
| **react-datepicker** | 4.11 | Range and single date pickers for bookings |
| **rc-slider** | 10.1 | Price range sliders for filters |
| **react-swipeable** | 7.0 | Touch gestures for the gallery and carousels |
| **react-use-keypress** | 1.3 | Keyboard navigation in modals and galleries |

### Maps, Auth & State

| Library | Version | Purpose |
| --- | --- | --- |
| **google-map-react** | 2.2 | Interactive Google Maps with custom React markers |
| **next-auth** | 4.23 | Authentication, session handling, and protected routes |
| **react-hooks-global-state** | 2.1 | Lightweight global state without Redux boilerplate |
| **react-use** | 17.4 | Curated collection of essential React hooks |

### Utilities

| Library | Version | Purpose |
| --- | --- | --- |
| **lodash** | 4.17 | Functional utilities for data shaping |
| **client-only / server-only** | 0.0.1 | Boundary markers for the App Router model |

### Tooling

| Library | Version | Purpose |
| --- | --- | --- |
| **ESLint** | 8.41 | Linting with the Next.js preset |
| **eslint-config-next** | 13.4 | Next.js-specific lint rules |

---

## Features

<details open>
<summary><strong>Click to expand the feature list</strong></summary>

### Authentication & Accounts
- Email/password sign-in and sign-up flows powered by **NextAuth.js**
- Authenticated user dashboard with multiple sub-pages
- Profile management page for editing personal details
- Password change page with input validation
- Billing page for managing payment methods
- Save lists / wishlists for bookmarking favorite listings
- Avatar dropdown with quick access to account actions and sign out

### Internationalization & Personalization
- Multi-language switcher in the header (with full and compact variants)
- Currency switcher for displaying prices in the user's preferred unit
- Persistent dark mode and light mode toggle with system preference detection
- Glassmorphism background effects that adapt to the active theme

### Listings & Discovery
- Multiple listing categories (stays, experiences, flights, and more)
- Grid, slider, and carousel layouts for browsing
- Detailed listing pages with image galleries, descriptions, amenities, and reviews
- Interactive **Google Map** view with custom markers showing listing locations
- Filters with price range sliders, category badges, and date constraints
- Author / host profile pages with their full listing portfolio

### Search & Booking
- Hero search form with separate flows per listing type (full-size and compact small-header variants)
- Date range and single-date pickers with custom day, header, and time renderers
- Guest selector with adjustable adults, children, and infants
- Modal-based date and guest selection on mobile
- Multi-step checkout flow with order summary
- Booking confirmation / pay-done page

### Notifications & Communication
- Notifications dropdown in the header with unread indicators
- Newsletter subscription section with email capture
- Contact page with a working form layout
- Comments and reviews on listing detail pages
- Five-star rating component used throughout

### Content & Blog
- Full blog section with multiple card layouts (featured, magazine, sidebar)
- Dynamic catch-all routing (`[...slug]`) for individual blog posts
- Sidebar widgets: categories, tags, recent posts, and ad slots
- Tailwind Typography plugin for clean, readable post bodies

### UI/UX Polish
- Smooth page transitions and layout animations via **Framer Motion**
- Image gallery modal with keyboard navigation, swipe support, and shared element transitions
- Mobile-first responsive design with a dedicated mobile navigation drawer
- Sticky headers, scroll-aware components, and intersection-observer animations
- Accessible components built on **Headless UI** (focus management, ARIA attributes, keyboard support)
- 30+ pages, 50+ reusable components, and a shared UI primitive library

</details>

---

## What I Learned

Beyond shipping features, this project was a deliberate exercise in leveling up. Here is what I picked up that I had not used before — or used at this depth — and how each one changed the way I build.

### Next.js 13 App Router

Coming from the `pages/` directory, the App Router was a genuine paradigm shift. I had to internalize:

- **Server vs. client components** and when each one is appropriate (`"use client"` directive boundaries).
- **Route groups** using `(folder)` syntax to organize routes without affecting URLs — a clean way to colocate related pages without nested layouts.
- **Nested and shared layouts** with `layout.tsx`, including a dedicated layout for the account section.
- **Dynamic catch-all routes** (`[...slug]`) for the blog, plus typed route params.
- **`client-only` and `server-only`** sentinel packages to enforce module boundaries at build time — a lesson in defensive architecture.

### Headless UI

This was my first deep dive into **truly headless components**. Headless UI taught me that accessibility (focus traps, escape-to-close, roving tabindex, ARIA) is not something you bolt on — it is a contract the component must own. I used it for:

- The mobile navigation drawer (`Dialog` + `Transition`)
- Multi-level dropdowns in the header (`Popover`, `Menu`)
- The language and currency switchers (`Listbox`)
- Tabs in the account section (`Tab.Group`)

Building on top of unstyled-but-accessible primitives is now my default approach.

### Framer Motion

I had used CSS transitions before, but **Framer Motion** unlocked a whole new vocabulary: shared layout animations, `AnimatePresence` for unmount transitions, gesture-driven motion, and physics-based springs. The image gallery modal — where the thumbnail morphs into a fullscreen image and back — would have been impractical without it. I also wrote reusable `animationVariants` to keep motion consistent across the app.

### Google Map React

Embedding **`google-map-react`** taught me how to wrap a third-party imperative SDK inside React's declarative model: rendering custom React components as map markers, syncing map state with the surrounding listing list, and handling lazy loading so the map does not block initial paint. Working with the Google Maps API also forced me to think carefully about API key management and request quotas.

### Sass and SCSS Alongside Tailwind

I used to think utility CSS made preprocessors obsolete. This project changed that. **Sass / SCSS** filled the gaps Tailwind cannot:

- `@font-face` declarations and themed font stacks in `__theme_font.scss`
- Custom keyframe animations and complex selectors that would be awkward as inline utilities
- Variables and mixins for design tokens that need to live outside Tailwind's config
- Vendor stylesheets (line-awesome, react-datepicker overrides) that play nicely with SCSS imports

The takeaway: **Tailwind for layout and quick iteration, SCSS for foundational styles and overrides**. They are complementary, not competing.

### NextAuth.js

Authentication used to feel intimidating. NextAuth abstracted the cryptography and session handling so I could focus on the user experience — login pages, protected routes, and an avatar dropdown wired to the active session. I learned to think in terms of **providers, callbacks, and JWT vs. database sessions**, knowledge that transfers to any auth system.

### TypeScript at Scale

Past projects had TypeScript "sprinkled in." This codebase is TS end-to-end, with shared `type.d.ts` files, typed prop contracts on every component, and typed data fixtures. I now reach for discriminated unions and generics naturally, and I caught dozens of bugs at compile time that would have shipped in a plain JS project.

### Component Architecture

Sustaining 50+ reusable components forced me to take naming and folder structure seriously. I now think in three layers:

1. **`shared/`** — primitives like `Button`, `Input`, `Avatar`, `Badge`
2. **`components/`** — composed feature components like cards, sliders, sections
3. **`app/(group)/`** — page-level compositions and route-specific UI

This separation made refactors painless and keeps imports predictable.

### Soft Skills

- **Reading documentation deeply** before reaching for Stack Overflow.
- **Designing for dark mode from day one** instead of bolting it on at the end.
- **Mobile-first thinking** — every component was built and tested on a phone-sized viewport before scaling up.
- **Performance hygiene** — code splitting, image optimization with `next/image`, and lazy loading non-critical UI.

---

## Project Structure

```
src/
├── app/                      # Next.js App Router pages and layouts
│   ├── (account-pages)/      # Authenticated user dashboard
│   ├── (client-components)/  # Header, hero search, dropdowns
│   ├── (server-components)/  # Server-rendered sections
│   ├── (home)/               # Home page variants
│   ├── (listing-detail)/     # Detail pages for each listing type
│   ├── (stay-listings)/      # Stay listing pages
│   ├── (experience-listings)/
│   ├── (flight-listings)/
│   ├── about/ blog/ contact/ checkout/ login/ signup/ ...
│   └── layout.tsx            # Root layout
├── components/               # Composed feature components
├── shared/                   # Reusable UI primitives
├── data/                     # Fixtures, navigation, taxonomies
├── hooks/                    # Custom React hooks
├── utils/                    # Helpers (animations, formatting, viewport)
├── styles/                   # SCSS theme files
├── fonts/                    # Self-hosted fonts (line-awesome, etc.)
└── images/                   # Static imagery
```

---

## Getting Started

### Prerequisites

- **Node.js** 18.x or later
- **npm** 9.x or later

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Online-Booking-Management.git
cd Online-Booking-Management

# 2. Install dependencies
npm install

# 3. Create your local environment file
cp .env.local.example .env.local
# then fill in the required values (Google Maps key, NextAuth secret, etc.)

# 4. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Create an optimized production build |
| `npm run start` | Run the production build locally |
| `npm run lint` | Run ESLint across the codebase |

---

## Screenshots

> _Add screenshots or a short demo GIF here once deployed._

<details>
<summary>Suggested shots to capture</summary>

- Home page (light and dark mode)
- Listing grid with filters
- Listing detail page with the image gallery modal open
- Map view with markers
- Account dashboard
- Mobile navigation drawer

</details>

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

> Built as a deep-dive into the modern React ecosystem — Next.js 13 App Router, Headless UI, Framer Motion, NextAuth, and the Google Maps SDK — to grow as a full-stack developer.
