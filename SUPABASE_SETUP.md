# Supabase Setup Guide

Your Kitchen Pilot app is now configured to use Supabase for authentication and data storage! Follow these steps to complete the setup:

## Step 1: Create a Supabase Project

1. Go to [Supabase](https://supabase.com)
2. Click "Start your project" or "New project"
3. Sign in with GitHub (recommended)
4. Create a new organization and project
5. Choose a name (e.g., "Kitchen Pilot")
6. Select your region (closest to your users)
7. Click "Create new project"

## Step 2: Get Your Supabase Credentials

1. Go to **Project Settings** > **API**
2. Copy:
   - **Project URL** (SUPABASE_URL)
   - **anon public** key (SUPABASE_ANON_KEY)

## Step 3: Create Database Table

1. Go to **SQL Editor** in the left sidebar
2. Click **New Query**
3. Paste this SQL:

```sql
CREATE TABLE public.user_data (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID NOT NULL UNIQUE REFERENCES auth.users(id) ON DELETE CASCADE,
  ingredients JSONB DEFAULT '[]'::jsonb,
  recipes JSONB DEFAULT '[]'::jsonb,
  sales JSONB DEFAULT '[]'::jsonb,
  currency TEXT DEFAULT 'USD',
  company_name TEXT DEFAULT '',
  onboarded BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Create RLS policies
ALTER TABLE public.user_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can only access their own data"
  ON public.user_data
  FOR ALL
  USING (auth.uid() = user_id);
```

4. Click **Run**

## Step 4: Update Your Supabase Config

### For Web App:

1. Open `/kitchen-pilot/services/supabase.ts`
2. Replace the placeholder values:

```typescript
const SUPABASE_URL = "https://YOUR_PROJECT_ID.supabase.co";
const SUPABASE_ANON_KEY = "YOUR_ANON_KEY";
```

3. Update `/kitchen-pilot/services/storage.ts` to use Supabase:

Replace:
```typescript
import { getAppData, addIngredient, addRecipe, recordSale } from './services/storage';
```

With:
```typescript
import * as api from './services/supabase-api';
export const getAppData = api.getAppData;
export const addIngredient = api.addIngredient;
export const addRecipe = api.addRecipe;
export const recordSale = api.recordSale;
```

4. Update authentication imports in `App.tsx`:

Replace:
```typescript
import { onAuthChange, logOut, AuthUser } from './services/auth';
```

With:
```typescript
import { onAuthChange, logOut, AuthUser } from './services/supabase-auth';
```

### For Mobile App:

1. Install Supabase SDK:
```bash
npm install @supabase/supabase-js
```

2. Create `/KitchenPilotMobile/services/supabase.ts` (same as web)

3. Create `/KitchenPilotMobile/services/supabase-auth.ts` (same as web)

4. Create `/KitchenPilotMobile/services/supabase-api.ts` (same as web)

5. Update your app files to import from supabase services

## Step 5: Test Your Setup

### Web:
```bash
cd /Users/bishayer/Downloads/kitchen-pilot
npm run dev
```

### Mobile:
```bash
cd /Users/bishayer/Downloads/KitchenPilotMobile
npm start
```

Both should show a login screen. Create an account and test the app!

## Features Available

✅ **User Authentication** - Email/password with Supabase Auth
✅ **PostgreSQL Database** - Powerful relational database
✅ **Real-time Updates** - Listen to database changes in real-time (optional)
✅ **Row-Level Security** - Users can only access their own data
✅ **Multi-Device Access** - Same data across web and mobile

## Advantages of Supabase

- PostgreSQL-based (powerful SQL)
- Open source
- Better for relational data
- Real-time subscriptions
- Storage for files
- Built-in auth UI (optional)

## Troubleshooting

- **Auth errors**: Make sure you copied the correct ANON_KEY
- **Permission denied**: Check Row-Level Security policies
- **Data not saving**: Verify the `user_data` table was created correctly
- **Connection refused**: Verify SUPABASE_URL is correct

## Next Steps

- Enable social auth (Google, GitHub, etc.)
- Set up email confirmations
- Enable real-time subscriptions
- Add file uploads for recipes/photos
- Deploy to production

Happy cooking! 🍳☁️

