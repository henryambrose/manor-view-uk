# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev        # start Next.js dev server (localhost:3000)
pnpm build      # production build
pnpm lint       # ESLint
```

This project uses `pnpm`. There are no tests.

## Architecture

Single-page marketing site for Manor View Care Home, built with Next.js 16 App Router. The entire site is one route: `app/page.tsx` composed of section components rendered top-to-bottom, plus a floating `<ThemeSwitcher>` and a page-level `LocalBusiness` JSON-LD block for SEO.

**Page structure (`app/page.tsx`):**
1. `<ThemeSwitcher>` — fixed-position floating control (bottom-right), not part of document flow
2. `<Hero>` — full-bleed hero with nav, headline, and CTAs (includes `<BrochureDownload>`)
3. `<AwardMarquee>` — infinite-scrolling award strip
4. `<Locations>` — care home listing cards
5. `<Testimonials>` — resident/family quote cards
6. `<Gallery>` — image gallery
7. `<Contact>` — contact details card (email, phone, address) with CQC rating image
8. Inline `<footer>`

**SEO/metadata:**
- `app/layout.tsx` defines full `Metadata` (OpenGraph, Twitter card, canonical, robots) and `Viewport`, not just fonts
- `app/robots.ts` and `app/sitemap.ts` are Next.js metadata route handlers (not static files) — disallow `/api/`
- `app/page.tsx` injects a `LocalBusiness` JSON-LD `<script>` with the care home's address, phone, and email — keep this in sync with `Contact` if business details change

**Scroll animation system:**
- `hooks/use-in-view.ts` — thin `IntersectionObserver` hook that fires once when an element enters the viewport (threshold 15%, root margin −10% bottom)
- `components/reveal.tsx` — client component wrapping content in `.reveal` / `.is-visible` CSS classes with a staggered delay via the `index` prop (120ms per step)
- The `.reveal` / `.is-visible` transitions are defined in `app/globals.css` (not Tailwind utilities) and are disabled under `prefers-reduced-motion`

**Styling and runtime theming:**
- Tailwind CSS v4 with the `@theme inline` block in `globals.css` — design tokens live there, not in a `tailwind.config`
- Base palette is warm editorial (creams, soft pinks, muted greens) expressed in `oklch()`. Semantic colors (`--background`, `--primary`, etc.) are defined in `:root` inside `globals.css`
- `components/theme-switcher.tsx` lets visitors swap the entire palette at runtime: it holds a hardcoded array of theme variants (Cream, Purple, Navy, Sage, Rose, Slate), each a full set of the same CSS custom properties, and overwrites them on `document.documentElement.style` on click. When editing semantic color tokens in `globals.css`, check whether `THEMES` in `theme-switcher.tsx` needs the matching update
- Fonts: `Geist Sans` (body), `Geist Mono` (mono), `Fraunces` (headings/serif) — loaded via `next/font/google` in `app/layout.tsx`; accessed in CSS as `font-sans`, `font-mono`, `font-serif`, `font-heading`
- Two custom CSS animations: `animate-ken-burns` (slow zoom on hero image) and `animate-marquee` (infinite horizontal scroll on award strip)

**Component library:**
- `components/ui/button.tsx` — built on `@base-ui/react` (not Radix), styled with `cva`. This is the only UI primitive component; shadcn is present as a dev dependency but only its CSS layer (`shadcn/tailwind.css`) is imported
- `lib/utils.ts` — standard `cn()` helper (`clsx` + `tailwind-merge`)

**Brochure lead capture (email-gated download):**
- `components/brochure-download.tsx` is a client component that posts the visitor's email to `app/api/brochure-lead/route.ts`, which emails it to the manager via Resend
- The PDF download unlocks regardless of whether the email send succeeds — a delivery failure must never block access to the brochure
- Requires `RESEND_API_KEY` env var; `BROCHURE_LEAD_FROM_EMAIL` optionally overrides the default `onboarding@resend.dev` sender
- The brochure file itself is `public/Manor View Care Home Brochure.pdf`

**Next.js config (`next.config.mjs`):**
- TypeScript build errors are ignored (`ignoreBuildErrors: true`)
- Images are unoptimized (no Next.js image optimization pipeline)

**Data:** All content (care home names/locations, testimonials, awards, gallery images) is hardcoded as constants at the top of each component file — there is no CMS, API, or database. The brochure-lead route is the only server-side logic in the app.

**Analytics:** `@vercel/analytics` injected in the root layout, production-only.
