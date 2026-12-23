# Infinity – Real-Time AI Teaching Platform

Live demo: https://vm-app-eight.vercel.app

Infinity is a Learning Management System (LMS) where students create custom AI tutors ("Allies") and have real-time voice conversations with them on any topic. I built it to learn how AI voice agents, subscription billing and a full-stack app fit together.

## Features

- **Real-time AI voice tutoring** — pick a subject, topic, voice, and teaching style, then have a live spoken conversation with your ally, powered by Vapi. Sessions are time-boxed to the duration you configure.
- **Ally library** — browse, search, and filter allies by subject.
- **Bookmarking** — save allies for later from any card, with an optimistic-UI toggle.
- **My Journey dashboard** — a profile page showing the allies you've created, how many you've bookmarked, and your usage against your plan's ally limit.
- **Authentication** — sign-in/sign-up via Clerk.
- **Subscription billing** — Free / Core Student / Proactive Learner plans via Clerk Billing (Stripe), with real plan-based limits enforced on how many allies a user can create.
- **Rate-limited sessions** — voice sessions are capped at 5 starts per 10 minutes per user to guard against runaway API costs.
- **Persistent data** — allies and bookmarks are stored in Supabase (Postgres) with row-level access tied to the signed-in user.

## Credit and what I added

This started from JavaScript Mastery's tutorial, [Build and Deploy a LMS SaaS with Next.js, Supabase & Payments](https://jsmastery.com/module/build-and-deploy-a-lms-saas-with-next-js-supabase-payments/converso-intro). I followed it for the page layout, the tutor form, Clerk sign-in and billing setup, the Supabase connection and the library search. The starter design and icons are theirs.

I added these after the part of the tutorial I followed:

- **Voice sessions**, with a time limit based on the length you choose
- **Bookmarks**, with their own database table and access rules
- **My Journey**, which shows your tutors, bookmarks and how much of your plan you've used
- **Plan limits checked on the server**, so they can't be skipped from the browser
- **A limit of 5 voice sessions per 10 minutes** for each user, to control API costs

The tutorial has its own versions of some of these, such as voice sessions, bookmarks and My Journey.

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack, Server Actions)
- **Auth & Billing:** Clerk
- **Database:** Supabase (Postgres)
- **Voice AI:** Vapi
- **UI:** Tailwind CSS v4, Radix UI / shadcn components, React Hook Form + Zod
- **Deployment:** Vercel

## Status

This is a working, deployed project, not a finished commercial product. It's currently running on Vercel's free tier without a custom domain, so Clerk stays on a development instance (production instances require domain verification). Known gaps:

- No transcript or completed-session history log — "My Journey" shows created/bookmarked allies and plan usage, but not a record of past conversations.
- No custom loading/error UI — slow database queries just show a blank page rather than a skeleton.

## Getting Started

```bash
npm install
npm run dev
```

You'll need your own API keys for Clerk, Supabase, and Vapi in a `.env.local` file:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_DEFAULT_KEY=
NEXT_PUBLIC_VAPI_WEB_TOKEN=
```

You'll also need to run the SQL migration in `supabase/migrations/` against your Supabase project (SQL Editor → paste the file's contents → run) to create the `bookmarks` and `session_starts` tables, on top of whatever table already backs `allies`.
