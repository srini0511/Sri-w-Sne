# Srinivasan &amp; Sneha — Wedding Invitation Website

A single-page wedding invitation site, inspired by a South Indian temple aesthetic —
gopuram silhouettes, a hand-drawn kolam motif, gradient backgrounds, and soft
scroll animations. No RSVP form — it's a pure announcement/invite page.

## What's inside

```
index.html          → the whole page
assets/style.css     → all styling (colors, layout, animation)
assets/script.js     → countdown timer, scroll reveals, mobile menu
assets/couple.png    → your photo
```

## 1. Host it on GitHub Pages (free)

1. Create a new repository on GitHub (e.g. `srinivasan-weds-sneha`). Keep it **Public** —
   GitHub Pages on the free plan only serves public repos.
2. Upload these three items to the repo root: `index.html`, the `assets` folder.
   - Easiest way: on the repo page, click **Add file → Upload files**, drag everything in,
     then commit.
3. Go to **Settings → Pages** (left sidebar).
4. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Click **Save**.
5. Wait about a minute, then refresh — GitHub will show your live link, usually:
   `https://<your-username>.github.io/srinivasan-weds-sneha/`
6. Share that link on WhatsApp — it unfurls with the couple photo thanks to the
   Open Graph tags already in `index.html`.

## 2. Things you may want to tweak

All of these are plain text/numbers inside `index.html` — open it in any text editor
(even GitHub's own web editor, pencil icon on the file) and search for:

| What | Where to look |
|---|---|
| Ceremony time (currently 10:00 AM) | search `10:00 AM onwards` in the Venue section, **and** `2026-07-19T10:00:00+05:30` near the top of `assets/script.js` (this drives the live countdown — both should match) |
| Parents' names / blessing line | the `.invocation` section — add a line if you'd like to credit both families |
| "Good to Know" cards (hashtag, attire, parking) | near the bottom — edit freely or delete a `.know-card` block entirely |
| Couple note paragraph | inside `<div class="couple-copy">` |
| Colours | top of `assets/style.css`, the `:root` block — change the hex values for maroon/gold to retheme everything in one place |

## 3. Notes

- No RSVP section was included, as requested — it's a clean announcement page.
- The map embed and "Get Directions" button both point to the Urban Greens address
  already filled in; no API key needed.
- Animations respect `prefers-reduced-motion`, so guests who've turned off motion
  on their device get a calmer, static version automatically.
- Everything is plain HTML/CSS/JS — no build step, no dependencies to install.
