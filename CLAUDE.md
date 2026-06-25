# ChoirAI — CLAUDE.md

## Project
Free AI music tutor for chorus classes and underserved schools.
Target users: high school students on Chromebooks, music teachers.
Built for Baltimore City schools that have lost music programs due to funding cuts.

## Stack
- Vanilla JS + HTML/CSS (no framework — must work on school Chromebooks with no install)
- pitchy library for real-time pitch detection via Web Audio API
- Anthropic Claude API (claude-haiku-4-5 for speed, sonnet for feedback quality)
- Thin Vercel serverless function to proxy API calls (never expose API key to frontend)
- Deployed on Vercel free tier

## Hard constraints
- Zero student logins or accounts (FERPA/COPPA compliance)
- Must work in Chrome on a Chromebook with no extensions installed
- Page must load in under 3 seconds on a slow school network
- Never expose API key to the frontend under any circumstances

## Design principles
- Big tap targets (students may use touchscreens)
- High contrast (cheap school monitors)
- Teacher shares via a single URL — zero setup required for students
- Plain English everywhere — no music jargon for beginners

## V1 features (build these first)
- Real-time pitch detection and visualization
- AI-generated solfège and pitch-matching exercises
- Plain-English AI coaching feedback after each attempt
- Teacher share-link system (class code in URL, no login)
- Session summary screen (accuracy score, time practiced)

## Current focus
Pitch detection + exercise loop first. UI polish second.
