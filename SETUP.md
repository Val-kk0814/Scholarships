# Setup (about 10 minutes)

## 1. Supabase
1. supabase.com → your project → **SQL Editor** → New query → paste & run:
```sql
create table scholarships (
  id uuid primary key,
  user_id uuid not null default auth.uid() references auth.users on delete cascade,
  data jsonb not null,
  updated_at timestamptz default now()
);
alter table scholarships enable row level security;
create policy "own rows" on scholarships for all
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
alter publication supabase_realtime add table scholarships;
```
2. **Project Settings → API**: copy the **Project URL** and the **anon public** key (safe to put in the app; the policy above keeps your data private).
3. Open `index.html`, paste them into `SB_URL` and `SB_KEY` near the top of the script.
4. **Authentication → Providers → Email**: on. (For easiest sign-up, turn off "Confirm email".)
5. **Authentication → URL Configuration**: set Site URL to your GitHub Pages URL.

## 2. GitHub Pages
1. New repo → upload all files in this folder (index.html, manifest.json, sw.js, 3 icons).
2. **Settings → Pages** → Source: *Deploy from a branch* → `main` / root → Save.
3. Visit `https://YOURNAME.github.io/REPO/` after a minute.

## 3. Install on each device
- **iPhone/iPad (Safari):** Share → Add to Home Screen
- **Android/laptop (Chrome/Edge):** install icon in the address bar, or menu → Install app

Sign in with the same email + password on every device and it syncs live.
