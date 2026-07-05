# Setup Guide

## 1. Photos
Replace the 5 `REPLACE_WITH_LINK_*.jpg` placeholders in `index.html` (inside `galleryStage`) with
your image links. Google Drive links work if formatted as:
```
https://drive.google.com/uc?export=view&id=FILE_ID
```
If Drive blocks hotlinking on GitHub Pages, upload the photos into an `images/` folder in this
repo instead and point `src` to `images/photo1.jpg`.

## 2. Birthday message
Edit the text inside `<div id="birthdayMessage">...</div>` in `index.html`.

## 3. Quiz questions
Edit the `QUIZ_QUESTIONS` array near the top of the `<script>` in `index.html`. Each entry:
```js
{
  question: "Your question here",
  options: ["A", "B", "C", "D"],
  correct: 0   // index of the right option
}
```
Add or remove as many as you like.

## 4. Countdown date
Edit `TARGET_ISO` near the top of the `<script>` in `index.html`.

## 5. Supabase (optional — for storing quiz scores)
The page still works perfectly without this step; it just won't log quiz results anywhere.

**a. Create a Supabase project** at supabase.com (free tier is enough).

**b. Create the table** — in the Supabase SQL Editor, run:
```sql
create table quiz_results (
  id bigint generated always as identity primary key,
  player_name text,
  score int,
  total int,
  answers jsonb,
  completed_at timestamptz default now()
);

alter table quiz_results enable row level security;

-- Allow anyone with the public anon key to INSERT only.
-- No SELECT/UPDATE/DELETE policy is created, so nobody can read
-- or tamper with existing rows using the anon key.
create policy "Allow anonymous insert"
on quiz_results for insert
to anon
with check (true);
```

**c. Get your keys** — Project Settings → API → copy the "Project URL" and the
"anon public" key.

**d. Create `config.js`** in the repo root (copy `config.example.js` and rename it):
```js
window.APP_CONFIG = {
  SUPABASE_URL: "https://YOUR-PROJECT-ID.supabase.co",
  SUPABASE_ANON_KEY: "YOUR-ANON-PUBLIC-KEY"
};
```
`config.js` is already listed in `.gitignore`, so it won't be committed to the repo.

**Why the anon key is safe to ship in a static site:** GitHub Pages has no server, so any key in
the JS is technically visible to anyone who opens DevTools — this is true for *every* static site,
not just this one. Supabase's anon key is specifically designed for this: it's meaningless without
Row Level Security policies granting it permissions. The policy above only allows inserting new
rows — it can't read, edit, or delete anything, so even a fully public key can't be used to see
other people's data or mess with existing scores. The key you must never expose is the
**service_role** key — that one is never used in this project.

**e. If you want config.js auto-generated on deploy** (nice for a private repo + CI), add a GitHub
Actions workflow that writes `config.js` from repository secrets during the Pages build step
instead of committing it by hand. Ask me if you'd like that workflow file too.

## 6. Testing the countdown without waiting
Open the page, open DevTools console, and run:
```js
target = Date.now() + 3000;
```
or to jump straight to the reveal sequence:
```js
unlocked = true; goToStage(document.getElementById("lockScreen"), document.getElementById("spellGate1"));
```
