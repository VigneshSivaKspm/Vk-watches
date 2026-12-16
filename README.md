# VK TIME — International Luxury Wristwatch E-Commerce Platform

> **"Time, Perfected."**  
> An original, production-oriented luxury wristwatch e-commerce platform engineered for the brand **VK TIME**.

---

## Brand Identity & Aesthetic Manifesto

VK TIME is grounded in architectural minimalism, pure materials, and horological integrity.

- **Monogram & Wordmark**: Original lowercase `vk` monogram with a tall vertical `k` stem and geometric lowercase `time` wordmark.
- **Design System**: Sophisticated luxury white theme using Pure White (`#FFFFFF`), Warm Ivory (`#FAF9F6`), Porcelain (`#F5F4F0`), Platinum Grey (`#E8E8E8`), Charcoal (`#262626`), and Champagne Gold accents (`#B49A73`).
- **Editorial Typography**: Cormorant Garamond for luxury serif headlines, Manrope for modern interfaces, and Inter for clean numerical specifications.
- **Precision Motion**: Centralized watch-inspired route transition registry (Assembly Reveal, Chronograph Sweep, Rotating Bezel, Macro Lens, Time Completed, etc.) alongside GSAP scroll-driven storytelling and ambient dial outlines.

---

## Artwork

All product, collection and journal imagery is original SVG generated from code, so no third-party photography or external image hosts are involved.

- Engine and designs: `apps/web/src/lib/watchArt/` (`engine.ts`, `designs.ts`, `scenes.ts`)
- Output: `apps/web/public/images/`
- Regenerate after editing a design: `npm run art`
- Apply catalogue or image path changes to the database: `npm run db:seed` (catalogue additions live in `apps/api/src/catalog.ts`)

To use real product photography later, replace the image paths on each product (Admin panel or seed data) with your own files.

---

## AI Concierge (Chatbot)

A chat assistant on every storefront page recommends watches and answers sizing, care, delivery and warranty questions.

- Set `GROQ_API_KEY` in `apps/api/.env`, then restart the API. The key is only used by the server.
- Optional: `GROQ_MODEL` picks the first model to try (default `openai/gpt-oss-120b`, falling back to `openai/gpt-oss-20b`).
- Server: `apps/api/src/controllers/chat.controller.ts` (`POST /api/chat`, streamed replies, per-visitor rate limit).
- Knowledge: `apps/api/src/services/chat.context.ts`. The catalogue is read from the database; **update the store facts there whenever a policy changes.**
- Widget: `apps/web/src/components/chat/`

---

## SEO: Sitemap and robots.txt

1. The domain is set in `apps/web/site.config.json` (`https://vktime.in`).
2. Run `npm run seo` (it also runs during `npm run build`). Run it again after adding watches, collections or articles.
3. Deploy, then submit `https://vktime.in/sitemap.xml` in Google Search Console.

Output: `apps/web/public/sitemap.xml` and `apps/web/public/robots.txt`. Both are generated, so change `scripts/generate-seo.ts` instead of editing them.

---

## Technology Stack

- **Frontend**:
  - React 18 & Vite
  - TypeScript (Strict)
  - Tailwind CSS with custom luxury tokens
  - React Router v6
  - Framer Motion & GSAP (ScrollTrigger)
  - Zustand for client-side state (Cart, Wishlist, Compare, Auth)
  - TanStack Query (React Query)
  - Lucide React luxury icons
- **Backend**:
  - Node.js & Express.js REST API
  - Prisma ORM with SQLite database (zero-setup local execution) and seamless PostgreSQL support
  - JWT Authentication & BCrypt password hashing
  - Role-based authorization (`SUPER_ADMIN`, `ADMIN`, `ORDER_MANAGER`, `CUSTOMER`)
- **Monorepo Architecture**:
  - `apps/web`: Storefront application & Integrated Admin Panel
  - `apps/api`: REST API, Prisma schema, controllers, and services
  - `packages/shared`: Shared TypeScript types, horological models, and contracts
  - `tests`: Automated commercial logic and verification tests

---

## Route Architecture

### Customer-Facing Storefront
- `/` — Cinematic Home (Hero, Collections, Featured Watches, Anatomy of Precision, Movements, Occasions, Gazette)
- `/shop` — All Watches (Multi-attribute filtering: Price, Gender, Movement, Collection, Sorting, Grid/List view)
- `/collections` — Watch Collections Gallery
- `/collections/:slug` — Individual Collection Showcase
- `/men` — Men's Watches (39mm – 42mm proportions)
- `/women` — Women's Watches (34mm – 38mm proportions)
- `/unisex` — Unisex Universal Fit Watches
- `/new-arrivals` — New Atelier Releases
- `/bestsellers` — Signature Bestselling Timepieces
- `/limited-edition` — Numbered Limited Editions
- `/watch/:slug` — Interactive Product Presentation (Macro gallery, Zoom, Fullscreen, SVG Specs, Variants)
- `/compare` — Interactive Model Comparison Matrix (Up to 4 watches, diff-only toggle)
- `/watch-finder` — 7-Step Personalised Watch Finder Quiz (Circular dial progress, match explanations)
- `/craftsmanship` — Calibre Craftsmanship & Horological Engineering
- `/journal` & `/journal/:slug` — The VK Gazette & Reading View
- `/size-guide` — Interactive Wrist Circumference Slider (in mm and cm with real-time sizing recommendations)
- `/watch-care` & `/warranty` — Watch Care Protocol & 5-Year Master Warranty
- `/contact` — Atelier Concierge Contact Form
- `/faq` — Frequently Addressed Horological Inquiries
- `/search` — Live Autocomplete & Search Results
- `/wishlist` — Client Saved Wishlist
- `/cart` — Acquisition Bag & Cost Breakdown
- `/checkout` — Encrypted Multi-Step Checkout (Address, Shipping, Payment options)
- `/order-success/:orderId` — Order Confirmation ("Time Completed" rotation into checkmark)
- `/track-order` — Real-Time Order Tracking & Milestone Timeline
- `/login`, `/register`, `/forgot-password` — Authentication
- `/account`, `/account/orders`, `/account/addresses`, `/account/settings` — Client Vault
- `/shipping-policy`, `/return-policy`, `/privacy-policy`, `/terms` — Commercial Policies
- `/404` — "Lost in Time" Clock-Inspired 404 Experience

### Administration Panel
- `/admin/login` — Administrator Security Terminal
- `/admin/dashboard` — Real Revenue, Order, Client, and Stock Metrics
- `/admin/products` & `/admin/products/new` — Catalog Management & Timepiece Registration
- `/admin/orders` — Order Fulfillment Ledger (Status updates, courier AWB assignment)
- `/admin/coupons` — Privilege Code Generator
- `/admin/settings` — Storefront Commercial Governance

---

## Getting Started

### 1. Prerequisites
- **Node.js**: v18+ (tested on v26+)
- **npm**: v9+ (standard npm workspaces supported out-of-the-box)

### 2. Installation
```bash
npm install
```

### 3. Environment Files
```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
```
In `apps/api/.env`, set `JWT_SECRET` (long random text) and `GROQ_API_KEY` (for the chatbot).

### 4. Database Initialization & Seeding
```bash
npm run db:push
npm run db:seed
```

### 5. Development Server
Starts both the Express API (port 4000) and Vite Storefront (port 5173) concurrently:
```bash
npm run dev
```

- **Storefront**: [http://localhost:5173](http://localhost:5173)
- **Admin Panel**: [http://localhost:5173/admin](http://localhost:5173/admin)
- **API Engine**: [http://localhost:4000/api](http://localhost:4000/api)

---

## Demonstration Credentials

| Role | Email | Password | Access Level |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `admin@vktime.com` | `Admin@VkTime2026` | Full Admin Console & Fulfillment |
| **Client** | `customer@vktime.com` | `Customer@123` | Client Portfolio & Saved Addresses |

*Quick-fill buttons are also provided on both the Customer Login and Admin Login screens.*

---

## Available Privilege Coupon Codes

- `WELCOMEVK` — 10% Welcome Privilege on any initial acquisition.
- `HOROLOGY5000` — Flat ₹5,000 privilege on timepieces above ₹40,000.

---

## Verification & Quality Assurance

Run the complete verification suite:
```bash
npm run test
npm run lint
npm run typecheck
npm run build
```

---

## Production Deployment

1. Set production environment variables in `apps/api/.env` (and `VITE_API_BASE_URL` in `apps/web/.env` before building):
   - `PORT=4000`
   - `NODE_ENV=production`
   - `JWT_SECRET=<strong-random-key>`
   - `DATABASE_URL=<postgresql://... or sqlite path>`
   - `CLIENT_URL=https://your-domain.com`
2. Build all workspaces:
   ```bash
   npm run build
   ```
3. Run the backend API server:
   ```bash
   npm run start --workspace=apps/api
   ```
4. Serve the static web build located at `apps/web/dist` via Nginx, Vercel, Netlify, or Cloudflare Pages.
#   V k - w a t c h e s  
 "# vk-watch" 
"# vk-watch" 
