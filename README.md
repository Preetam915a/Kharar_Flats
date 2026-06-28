# Kharar Tikana — Flat Finder Website

A simple website to help students find flats/PGs near Kharar colleges.
You're the only one who can add listings — students just browse, filter, and message owners on WhatsApp.

## Files in this folder

- `index.html` — the whole website (design, layout, and behavior). You normally don't need to touch this.
- `flats-data.json` — the list of flats. **This is the only file you need to edit regularly.**

## How to add, edit, or remove a flat

Open `flats-data.json` in any text editor (Notepad, VS Code, even Google Docs as plain text).
It's a list of flats. Each flat looks like this:

```json
{
  "id": 5,
  "title": "2BHK near Chandigarh University Gate",
  "area": "VPO Gharuan",
  "rent": 9000,
  "type": "2BHK",
  "furnishing": "Semi-Furnished",
  "preferredFor": "Boys",
  "distance": "5 min walk to CU main gate",
  "description": "Spacious 2BHK on first floor, separate kitchen, 24hr water, parking inside gate.",
  "ownerName": "Ramesh Sharma",
  "ownerPhone": "919876543210",
  "dateAdded": "2026-06-28",
  "photos": [
    "https://your-photo-link-1.jpg",
    "https://your-photo-link-2.jpg"
  ],
  "available": true
}
```

**To add a new flat:** copy one of the existing `{ ... }` blocks, paste it at the end of the list
(remember the comma between blocks), give it a new unique `id` number, and fill in the real details.

**To mark a flat as rented out:** change `"available": true` to `"available": false`.
It will stop showing on the site immediately, without deleting the listing (so you can flip it back later).

**To remove a flat completely:** delete its whole `{ ... }` block. Just make sure the commas between
the remaining blocks are still correct (no trailing comma after the very last `}`).

**Field notes:**
- `rent` — just the number, no ₹ symbol or commas (e.g. `9000`, not `"9,000"`).
- `ownerPhone` — always start with `91` (India's country code) followed by the 10-digit number, no spaces, no `+`. Example: `919876543210`.
- `type` — keep these short and consistent so filtering works well: `1RK`, `1BHK`, `2BHK`, `3BHK`, `Shared`, `PG`.
- `preferredFor` — `Boys`, `Girls`, `Family`, or `Anyone`.
- `dateAdded` — format `"YYYY-MM-DD"` (e.g. `"2026-06-28"`). Optional, but recommended: it powers the "New" badge (shown for 7 days) and the "Newest first" sort option. If using the admin panel, this is filled in automatically — you never have to type it yourself.
- `photos` — a list of image links. You can upload photos to free image hosts (like imgbb.com or Google Photos shared links) and paste the direct image link here.

## What's new on the site (beyond the basics)

- **Search bar** — students can type any keyword (area, building name, feature) and matching flats filter instantly.
- **Quick filter chips** — one-tap shortcuts for "Near CU Gate," "Near IET Bhaddal," "Under ₹5,000," "For Girls," "For Boys." Edit the `matchesChip()` function in `index.html` if you want to change what these chips search for.
- **Sort dropdown** — Newest first, Price low-to-high, Price high-to-low.
- **Save/favorite flats** — a heart icon on every card lets a student bookmark flats in their own browser (no login needed) and filter down to just their saved list with the "Saved" button.
- **"New" badge** — automatically shown on any flat added within the last 7 days, based on `dateAdded`.
- **"Open in Maps" link + Share button** — inside each flat's detail view, so students can see the location on Google Maps or share a listing to a WhatsApp group/friend.
- **Loading skeleton** — shows a placeholder shimmer while `flats-data.json` is loading, instead of a blank section.
- **Link previews** — sharing the site link in WhatsApp or social media now shows a proper title, description, and image instead of a blank preview.

After saving `flats-data.json`, just re-upload it to wherever the site is hosted (or overwrite the file
if you're using GitHub/Netlify) — no other steps needed. The website reads this file fresh every time
someone visits.

## How students use the site

1. They land on the site and see a sign-in form (name, phone, Gmail) before they can browse.
   This is how you collect every visitor's contact details, even ones who don't message an owner.
2. After signing in, they browse and filter flats by area, type, rent, and who it's preferred for.
3. Tapping "Chat on WhatsApp" on any flat opens WhatsApp with a message already filled in, addressed
   to that flat's owner.
4. If they don't find what they want, there's a contact form at the bottom that comes to you, plus a
   direct WhatsApp button to message you.

## Where visitor sign-ins and contact form messages go

Right now, both the sign-in form and the contact form save their data **inside the visitor's own browser**
(a feature called `localStorage`). This means:
- It works immediately, with no setup.
- But you, the site owner, can't see this data centrally — it only exists on each visitor's device.

**This is the one piece I'd recommend upgrading before you rely on it for real leads.** The simplest
fix that still needs no coding: connect both forms to a **Google Form** (which feeds into a Google Sheet
you can check anytime). I can wire that up for you — just say so and share your Google account email,
or tell me to create the Google Form structure and you can connect it yourself in Google Forms' UI.

## How to put this online (so students can actually visit it)

You need free web hosting since this is a static website (no server required). Easiest options:

- **Netlify** (netlify.com) — drag and drop this whole folder onto their "Deploy" page, get a live link in seconds.
- **GitHub Pages** — if you have or make a GitHub account, upload these files to a repository and turn on Pages in settings.
- **Vercel** (vercel.com) — similar drag-and-drop deploy.

All three are free for this kind of simple site. I'd recommend Netlify as the simplest for a non-coder —
just sign up, then drag the `kharar-flats` folder onto their dashboard.

## Before going live, update these placeholder details

- Your own WhatsApp number is currently set as `919876500000` in the "Contact me directly" button —
  search for that number in `index.html` and replace it with your real WhatsApp number.
- The sample flats (Ramesh Sharma, Sunita Devi, etc.) are placeholder examples — replace them in
  `flats-data.json` with your real listings before sharing the link.
