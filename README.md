# Overseer

**An AI app for college students that puts classes, gym, food, money and goals in one place, with one coach that can see all of it.**

Live at **[getoverseer.app](https://getoverseer.app)** (free to start).

[![Overseer demo](demo.jpg)](https://getoverseer.app)

> The source code is private. This repo is a public overview of the project.

## Why I built it

Most students juggle a separate app for every part of their life: one for workouts, one for calories, one for classes, one for money. None of them talk to each other, so no app can tell you that your worst gym weeks line up with exam weeks. Overseer puts everything in one place and gives you a single AI coach that sees the whole picture.

I started it during my summer 2026 bioinformatics internship at Vizlitics and kept building it into a full product.

## What it does

| Area | Features |
|---|---|
| **Study** | Upload slides, notes and homework (PDF, PowerPoint, Word, photos). Get a topic map, interactive lessons, flashcards, practice tests graded with partial credit, and a day-by-day exam plan. Classes and exams pulled from Google Calendar and Canvas. |
| **Gym and running** | Workout logger with progressive-overload suggestions, rest timer and 1RM goals. Marathon training plan synced with Strava runs. Garmin health metrics. |
| **Food and physique** | Macro and calorie tracking, carb-cycling targets, weigh-in trends and weekly reviews. |
| **Money** | Net worth, budget, subscriptions and income tracking. |
| **Goals and habits** | Daily goals with streaks, water, supplements and other daily habits. |
| **Career** | Internship and research pipeline, AI-drafted outreach emails and resume tailoring checked against your real resume. |
| **AI coach** | One chat that reads a summary of every module, gives a daily briefing, and can update your plans and logs when you ask. |

## How it's built

- **Frontend:** HTML, CSS and JavaScript, installable as a PWA (offline support, push notifications)
- **iOS app:** Capacitor wrapper with native share, camera, haptics and push notifications
- **Backend:** serverless API on Cloudflare Workers
- **Database and auth:** Supabase (Postgres with per-user rows, email, Google and Apple sign-in, optional two-factor)
- **AI:** Anthropic Claude API, with a cheaper model tier for background tasks and per-user spending caps
- **Payments:** Stripe on the web, Apple in-app purchases on iOS
- **Integrations:** Google Calendar and Gmail, Strava, Garmin, Canvas calendar feed

Built with AI-assisted development (Claude Code). About 1,000 commits since June 2026.

## Contact

Shrey Kumar · [LinkedIn](https://www.linkedin.com/in/shreytkumar) · shreytkumar@gmail.com
