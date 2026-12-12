# Affiliate Shop

Affiliate product showcase and coupon catalog built with Next.js App Router, TypeScript, Tailwind CSS v4, Framer Motion, and Supabase/Firebase integration.

**Live:** [leducisme.cv/shop](https://leducisme.cv/shop) · **Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Framer Motion, Supabase, Firebase · **Author:** [Lê Đức](https://leducisme.cv)

---

## Features

- **Real-Time Catalog Filtering** — Instant product search and category tab filtering.
- **Conversion UI** — Highlighted hot-deal badges, one-click discount code copy, and Framer Motion transitions.
- **Responsive Layout** — Mobile list layout scaling into a multi-column desktop grid.
- **Managed Product Catalog** — Backed by Supabase (`products` table with public read RLS policy) and Firebase support.

## Local Development

```bash
npm install
npm run dev      # Start Next.js dev server on http://localhost:3000
npm run build    # Build production bundle
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Environment & Database Setup

Configure `.env.local` with your Supabase project credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

Create a `products` table in Supabase (`id`, `name`, `image_url`, `affiliate_link`, `category`, `price`, `old_price`, `discount_code`, `is_hot`, `created_at`) with Row Level Security enabled for public `SELECT` access.