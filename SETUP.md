# Setting up Friends (groups, leaderboard, notifications)

The app works fully without this. Friends needs a free Supabase project (about 10 minutes, no card).

## 1. Create the project
1. Sign up at supabase.com and create a new project (any name, pick a nearby region, save the database password).
2. **Authentication → Providers (or Sign In / Providers) → turn on "Allow anonymous sign-ins".** Nobody has to enter an email; each browser gets a private identity.

## 2. Create the database
1. **SQL Editor → New query**, paste all of `supabase/schema.sql`, press **Run**.
2. It is safe to run again later.

## 3. Connect the app
1. **Project Settings → API**: copy the **Project URL** and the **anon / publishable key**.
2. Put them in `config.js`:
   ```js
   window.GT_CONFIG = { supabaseUrl: 'https://xxxx.supabase.co', supabaseKey: 'eyJ...', vapidKey: '' };
   ```
   The anon key is designed to be public. Row Level Security and the database functions protect the data.
3. Upload everything to your GitHub Pages repo, including `config.js`, `supabase.min.js` and the `supabase/` folder.

Open the Friends tab: create a group, then share the invite link. When friends open it they enter a name and join automatically.

## 4. What you get without push
In-app notifications arrive live while the app is open (red badge on Friends plus a toast): "X finished a workout" and "X out-lifted you on bench press". They are also listed under **For you** next time you open the app.

## 5. Optional: notifications when the app is closed
Needs the Supabase CLI and Node.
1. Generate keys: `npx web-push generate-vapid-keys`
2. Put the **public** key in `config.js` as `vapidKey`.
3. Set secrets and deploy:
   ```
   supabase secrets set VAPID_PUBLIC_KEY=... VAPID_PRIVATE_KEY=... VAPID_SUBJECT=mailto:you@example.com WEBHOOK_SECRET=pick-a-long-random-string
   supabase functions deploy send-push --no-verify-jwt
   ```
4. **Database → Webhooks → Create**: table `notifications`, event **Insert**, type Supabase Edge Function (or HTTP request to the function URL), add header `x-webhook-secret` with the same secret.
5. In the app, Friends → turn on push notifications.

iPhone: push only works once the app is added to the Home Screen (iOS 16.4 or later). Never share the private VAPID key or put it in `config.js`.

## Good to know
- Identity is tied to the browser's storage. Clearing site data creates a new identity (rejoin with the code).
- Anyone with the group code can join. Members see your name, workouts and best lifts.
- GitHub Pages free hosting needs a public repo. That is fine, as no secrets are in it.
- Free Supabase projects pause after a week of inactivity; unpause from the dashboard.
