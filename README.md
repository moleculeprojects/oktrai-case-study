# OktrAI — AI video production platform

**Live:** https://oktrai.com
**Role:** Founder and lead engineer, 2024–present — product direction, architecture, engineering, deployment, and day-to-day operation.
**Stack:** TypeScript · PostgreSQL · Generative AI · Payment integration · SaaS architecture

## The problem

Producing structured video content is slow, manual work: scripting, generating assets, assembling, and publishing are separate steps in separate tools. Creators and businesses either pay agency rates, spend hours per video, or do not publish video at all.

## What I built

An AI video studio that turns any idea into a finished, published video through a 6-step pipeline I designed and built: Title → Script → Voice → Visuals → Edit → Publish — with a script editor that checks retention and story coherence before any visual is generated.

Formats: film (fixed cast, shot like a film), explainer, product ad (exact price + chat-to-buy end card), podcast (two hosts, chapters, captions) and twin video (the user's own face and voice, no filming); characters keep the same face and voice across episodes.

Platform depth: template learning from any video/channel link, Clipper (long video → captioned shorts), transcript extractor, live-as-character streaming. Credit monetisation at ₦23,000 / $16 per 1,000 credits; card, bank transfer, USSD and USDT/USDC payments; publishing to TikTok, YouTube, Instagram and Facebook.

## Architecture

- TypeScript application layer covering the product UI, account management, and the generation workflow
- PostgreSQL as the system of record for accounts, credit balances, and content and publishing state — credits are money, so they need transactional storage
- Generative AI services integrated behind the platform's own staged workflow (request, generation, production, publishing), with a script check before visual generation
- Payment integration handling top-ups in naira and in dollars against the same credit balance

## Key engineering decisions

- **Credits in a transactional database.** A credit balance is a ledger problem. Storing it in PostgreSQL means a top-up, a deduction, and a refund can be made atomic, auditable, and reconcilable against payment records.
- **A staged pipeline, not a one-shot generation call.** Splitting generation into stages means work is checked early (script coherence before visual spend) and each stage produces a reviewable output.
- **One product, two currencies.** Nigerian users pay in naira and international users in dollars, against one credit system, instead of a dollar-only price that excludes the home market.
- **Production operation is part of the build.** I deploy, monitor, and operate this platform myself; the decisions above come from running it live.

## What I would do next

- Standalone domain and infrastructure separation per product, so each platform reads as an independent product
- Deeper evaluation and cost tracking on the generation pipeline, applying the machine learning and LLM engineering practice I am deepening through product work
- Public API surface for the publishing workflow, so other tools can build on the platform

## About this repository

This is a case-study repository: the production codebase is proprietary and is not published here. The live product is the proof: https://oktrai.com
