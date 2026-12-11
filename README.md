# UNDER THE HOOD — IT Discovery Live
Deploy-ready package. Nothing to build, nothing to install.

## Files
| File | Purpose |
|---|---|
| `index.html` | The entire app (single file, zero build) |
| `vercel.json` | Sends `no-cache` headers so student phones never load a stale copy mid-event |

## Deploy to Vercel — pick ONE

**Option A — Drag & drop (no CLI, ~60 seconds)**
1. Go to <https://vercel.com/new>
2. Drag this whole folder onto the page
3. Click **Deploy** → you get `https://<name>.vercel.app`

**Option B — CLI**
```bash
cd under-the-hood-vercel
npx vercel --prod
```
First run asks you to log in and confirm the project name. Accept the defaults.

**Option C — GitHub → Vercel (best if you want to edit later)**
```bash
git init && git add . && git commit -m "Under The Hood — IT Discovery Live"
git branch -M main
git remote add origin https://github.com/chandraprakashcp2007/IT_JALAL.git
git push -u origin main
```
Then on Vercel: **Add New → Project → Import** `IT_JALAL` → **Deploy**.
Every later `git push` redeploys automatically.

> Netlify also works: drag the folder onto <https://app.netlify.com/drop>.

## Day-of links
Replace `YOURSITE` with your deployed domain.

| Who | Link | PIN |
|---|---|---|
| Students (QR) | `https://YOURSITE/` | — |
| Projector laptop | `https://YOURSITE/#stage` | 2026 |
| Your phone (host) | `https://YOURSITE/#host` | 2026 |

Press **F11** on the projector laptop for fullscreen.
The older `?role=stage` / `?role=host` links still work too.

## Live multi-phone sync (100+ students)
Out of the box the app runs in **local mode**: it syncs tabs on one device only —
perfect for rehearsal, not for a hall full of phones.

For real phones, add Firebase (free):
1. Create a Firebase project, enable **Anonymous** auth and **Firestore**
   (region `asia-south1`).
2. Paste the Firestore security rules from `HOSTING_INSTRUCTIONS.txt`
   (change `"2026"` to your own secret PIN).
3. In `index.html`, find `const FIREBASE_CONFIG = null;` and replace `null`
   with the config object Firebase gives you.
4. Redeploy.

**Change the PIN before the event.** Search `index.html` for `DEFAULT_LOCAL_PIN`
and set your own — and make it match the PIN inside the Firestore rules.

## Changes made to the original
- **QR code now generates offline.** The original fetched the QR image from
  `api.qrserver.com`. If hall Wi-Fi blocked that host, the lobby screen showed a
  broken image. The encoder is now inlined — no network call, no dependency.
- **Role links also work as `#host` / `#stage`**, not just `?role=`. Query strings
  get stripped by some embeds and link previewers; the hash survives. Both forms
  are accepted, so existing links and printed QR codes keep working.
- **Removed the blocking `alert()`** on a Firestore write rejection. A modal
  dialog freezes the host remote mid-session; it is now an inline warning that
  clears itself after 5 seconds.
