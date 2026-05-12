# Baby Shower Planner — GitHub Pages + Supabase

A static, single-file webapp. Hosted on GitHub Pages (free, always on), shared state in Supabase (free, realtime). No server to babysit.

## What you'll do (~15 min)

1. Create a Supabase project (free).
2. Run one SQL snippet to create the tables + enable realtime.
3. Paste two values into `index.html`.
4. Push to GitHub and turn on Pages.
5. Share the URL.

---

## 1. Create the Supabase project

1. Go to **https://supabase.com** → **Start your project** → sign in with GitHub.
2. **New project**:
   - Name: anything (e.g. `baby-shower-planner`)
   - Database password: anything (you won't need it)
   - Region: closest to you
   - Plan: **Free**
3. Wait ~1 min for it to provision.

## 2. Create the tables + enable realtime

In your project, left sidebar → **SQL Editor** → **New query** → paste this and click **Run**:

```sql
create table checks (
  key text primary key
);

create table customs (
  id text primary key,
  section_id text not null,
  name text not null,
  created_at timestamptz default now()
);

alter table checks enable row level security;
alter table customs enable row level security;

create policy "anyone can read checks"   on checks  for select using (true);
create policy "anyone can insert checks" on checks  for insert with check (true);
create policy "anyone can delete checks" on checks  for delete using (true);

create policy "anyone can read customs"   on customs for select using (true);
create policy "anyone can insert customs" on customs for insert with check (true);
create policy "anyone can delete customs" on customs for delete using (true);

alter publication supabase_realtime add table checks;
alter publication supabase_realtime add table customs;
```

(These RLS policies are fully open — anyone with the anon key can read/write. That's fine for a baby shower planner shared with friends. Don't use this for sensitive data.)

## 3. Paste your project URL + anon key into `index.html`

In Supabase, left sidebar → **Project Settings** (gear icon) → **API**. Copy:

- **Project URL** (looks like `https://abcdefghijk.supabase.co`)
- **anon public** key (a long `eyJ...` JWT)

Open `index.html` and find this block near the top of the `<script>`:

```js
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

Replace both values with the ones you copied. Save.

> The anon key is **safe to commit publicly** — it's designed to be sent to browsers. RLS policies are what protect your data.

## 4. Push to GitHub and enable Pages

```bash
cd baby-shower-planner-pages
git init
git add .
git commit -m "Baby shower planner"
```

On github.com → **New repository** → name it (e.g. `baby-shower-planner`) → public → **Create**. Then:

```bash
git remote add origin https://github.com/<your-username>/baby-shower-planner.git
git branch -M main
git push -u origin main
```

In the GitHub repo → **Settings** → **Pages** → under **Source** pick **Deploy from a branch** → Branch: **main**, Folder: **/ (root)** → **Save**.

Wait ~1 min. The page URL appears at the top of the Pages settings: `https://<your-username>.github.io/baby-shower-planner/`.

## 5. Share

Send that URL to your friends. Every tap on an item, every added/removed item syncs to everyone within ~200ms.

---

## Local preview (optional)

```bash
npx http-server baby-shower-planner-pages -p 3010
# → http://localhost:3010
```

## Resetting everything

If you want to clear all data and start over, in Supabase **SQL Editor**:

```sql
delete from checks;
delete from customs;
```

## Customizing the checklist

The breakfast/lunch/hall items are hard-coded in the `SECTIONS` array near the top of the `<script>` in `index.html`. Edit them, commit, push — GitHub Pages redeploys automatically.

If you change a `section.id` or reorder items, existing check state for those items won't carry over (the keys won't match anymore). Custom items added through the UI are safe.

## Cost

Free, period. Supabase free tier is enormous for a use case this size:
- 500 MB database (this app uses a few KB)
- 200 concurrent realtime connections
- 50 MAU
- Pauses after 1 week of zero activity — visit the dashboard to wake it back up.

GitHub Pages is free for public repos with no real limits at this scale.
