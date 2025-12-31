# VideoBooker Setup Guide

This guide will help you get VideoBooker running on your local machine.

## Prerequisites

- Node.js 20+ and npm
- Docker (for MongoDB and Redis)
- Google Cloud Console account (for OAuth)
- Airtable account (for data storage)

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Variables

Environment files have been created from templates. You need to configure the following credentials:

#### Web App (`apps/web/.env.local`)

**Required for Google OAuth:**
- `GOOGLE_CLIENT_ID` - Get from [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
- `GOOGLE_CLIENT_SECRET` - Get from [Google Cloud Console](https://console.cloud.google.com/apis/credentials)

**Required for Airtable:**
- `AIRTABLE_API_KEY` - Get from [Airtable Account](https://airtable.com/account)
- `AIRTABLE_BASE_ID` - Your Airtable base ID

**Already configured:**
- `NEXTAUTH_SECRET` - ✓ Generated
- `NEXTAUTH_URL` - ✓ Set to http://localhost:3000
- `NEXT_PUBLIC_API_URL` - ✓ Set to http://localhost:4000

#### API Server (`services/api/.env.local`)

**Already configured:**
- `PORT` - ✓ Set to 4000
- `MONGO_URL` - ✓ Set to mongodb://localhost:27017/videobooker
- `JWT_SECRET` - ✓ Generated
- `LOG_LEVEL` - ✓ Set to info

#### Workers (`services/workers/.env.local`)

**Already configured:**
- `MONGO_URL` - ✓ Set to mongodb://localhost:27017/videobooker
- `REDIS_URL` - ✓ Set to redis://localhost:6379
- `LOG_LEVEL` - ✓ Set to info

### 3. Set Up Google OAuth (Required)

1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Create a new project or select an existing one
3. Enable the Google+ API
4. Create OAuth 2.0 credentials:
   - Application type: Web application
   - Authorized redirect URIs: `http://localhost:3000/api/auth/callback/google`
5. Copy the Client ID and Client Secret to `apps/web/.env.local`

### 4. Set Up Airtable (Required)

1. Go to [Airtable](https://airtable.com)
2. Create a new base or use an existing one
3. Create a table named "Users" with the following fields:
   - email (Single line text)
   - name (Single line text)
   - image (URL)
   - emailVerified (Date)
4. Get your API key from [Airtable Account](https://airtable.com/account)
5. Get your Base ID from the URL when viewing your base (starts with "app")
6. Copy these to `apps/web/.env.local`

### 5. Start Services

#### Option A: Start Everything with Docker (Recommended)

```bash
# Start MongoDB
npm run db:up

# In separate terminals:
npm run dev        # Start web app (http://localhost:3000)
npm run dev:api    # Start API server (http://localhost:4000)
```

#### Option B: Start Individual Services

```bash
# Terminal 1: Web App
npm run dev

# Terminal 2: API Server
npm run dev:api

# Terminal 3: Workers (optional)
npm run dev:workers
```

### 6. Verify Setup

- Web app: http://localhost:3000
- API health check: http://localhost:4000/health

## Development Commands

```bash
npm run lint              # Lint all workspaces
npm run typecheck         # Type check all workspaces
npm run test              # Run all tests
npm run test:e2e          # Run E2E tests
npm run build             # Build all workspaces
npm run db:seed           # Seed database with test data
```

## Workspace Scripts

Run workspace-specific commands:

```bash
# Web app
npm run dev --workspace=@videobooker/web
npm run build --workspace=@videobooker/web

# API
npm run dev --workspace=@videobooker/api
npm run test --workspace=@videobooker/api

# Workers
npm run dev --workspace=@videobooker/workers
```

## Troubleshooting

### Port Already in Use

If port 3000 or 4000 is already in use:
- Change `NEXTAUTH_URL` in `apps/web/.env.local`
- Change `PORT` in `services/api/.env.local`
- Update `NEXT_PUBLIC_API_URL` in `apps/web/.env.local` to match

### MongoDB Connection Issues

Make sure MongoDB is running:
```bash
npm run db:up
```

Check if it's running:
```bash
docker ps | grep mongo
```

### Google OAuth Errors

- Verify redirect URI matches exactly: `http://localhost:3000/api/auth/callback/google`
- Make sure Google+ API is enabled in your project
- Check that credentials are copied correctly (no extra spaces)

### Airtable Connection Issues

- Verify API key is valid
- Ensure Base ID starts with "app"
- Check that Users table exists in your base

## Next Steps

Once the app is running:

1. Visit http://localhost:3000
2. Sign in with Google
3. Complete the onboarding flow
4. Start creating video projects!

See `tasks.txt` for the current feature roadmap and implementation status.
