# Terrava — starter website (v0.1)

A responsive Next.js + TypeScript starting point for the Terrava reptile-keeper community.

## What's included
- Responsive community landing/feed interface
- Species community discovery section
- Sample discussion cards and care-guide promotion
- Basic metadata, TypeScript configuration and ESLint setup

## Run locally
1. Install Node.js 20.9 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev`.
4. Open http://localhost:3000.

## Important current limitations
This is the first front-end scaffold. Login, database-backed posts, image uploads, animal profiles, moderation, and real care guides are not connected yet. The sample posts are placeholder content and must be replaced before launch. Do not collect real user data until authentication, database policies, privacy disclosures and moderation are implemented.

## Next build steps
1. Create a GitHub repository and push this project.
2. Create separate Supabase development and production projects.
3. Add Supabase client configuration and SQL migrations with Row Level Security.
4. Implement authentication and profile creation.
5. Replace sample feed content with database-backed posts and reporting/blocking tools.
