# MASARAK — Career Path App

MASARAK helps computing students and early-career professionals in Saudi Arabia explore career paths, understand skill gaps, build learning plans, review CVs, browse job listings, and practise interviews.

## Main features

- Career paths and role-specific skills, certifications, and learning plans
- CV upload, review, and analysis after user consent
- Job listings and readiness guidance
- Bilingual interview practice and interview history
- Optional account sync through Supabase
- Protected Node.js API for CV, jobs, interviews, and administration

## Run locally

Requirements: Node.js and npm.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and `server/.env.example` to `server/.env`. Add only the service credentials you have configured; never commit real `.env` files.

3. Start the app and local API:

   ```bash
   npm start
   ```

For the web app, use `npm run web`. Some features require Supabase and external service credentials configured in the environment files.

## Checks

```bash
npm run lint
npx tsc --noEmit
npm run test:cv-server
npm run test:edge-email-hook
```
