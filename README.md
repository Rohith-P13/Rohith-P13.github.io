# Portfolio — setup and maintenance

Everything is one file: `index.html`. No build step, no framework, no dependencies to install.

---

## 1. Put it online (GitHub Pages — free, permanent)

1. Create a GitHub account if you don't have one.
2. Create a new **public** repository named exactly `yourusername.github.io` (use your real username — this exact name is what gives you the clean URL).
3. Upload `index.html`, `README.md` and the `assets` folder. On the repo page: **Add file → Upload files → drag them in → Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait 1–2 minutes. Your site is live at `https://yourusername.github.io`.

Every time you commit a change, the site updates itself within a minute.

**Later, if you want a custom domain** (~₹800/year from Namecheap or Cloudflare): buy it, add a `CNAME` file to the repo containing just your domain, and point the DNS at GitHub. Settings → Pages walks you through it. Optional — the `.github.io` URL is perfectly respectable.

---

## 2. Fill in your details

Open `index.html` in any text editor (VS Code is free and will colour the code for you). Search for `EDIT ME` — there are seven of them, and they cover:

| Where | What to change |
|---|---|
| `<title>` and `<meta description>` | Shows in the browser tab and in Google results |
| Top bar | Your name |
| Hero | Name, one-line positioning, current role, degree years |
| Path | Your timeline entries — add or delete `.tl-item` blocks freely |
| Research interests | Rewrite all three questions in your own words |
| Toolkit | Your real tools and honest levels |
| Contact | Email, LinkedIn, GitHub |

---

## 3. Add a project

Scroll to the `PROJECTS` array in the `<script>` block near the bottom. Copy one entry, paste it, change the values:

```js
{
  id: 'unique-name',        // any short string, must be unique
  track: 'air',             // 'air' = aerospace | 'ai' = physical AI | 'venture'
  year: '2025',
  title: 'What it is',
  role: 'Solo project',     // or 'Structures lead, team of 5'
  summary: 'One sentence a recruiter can skim.',
  metrics: [ {value:'-14%', label:'cruise drag'} ],
  tools: ['ANSYS Fluent','Python'],
  media: { kind:'image', src:'assets/images/thing.webp' },
  problem: '...', approach: '...', contribution: '...',
  results: '...', learned: '...',
  gallery: ['assets/images/a.webp','assets/images/b.webp']
}
```

The card on the homepage and the full case study behind it are both generated from this one block. The filter chips update automatically.

**A note on the fields.** `summary` and `metrics` are what a recruiter reads in eight seconds. `problem / approach / contribution / results / learned` is what a professor reads — it's the shape of a paper, deliberately. `contribution` matters most on team projects: state plainly what was yours. `learned` is the one people skip, and it's the one that signals research maturity, so don't.

---

## 4. Images

Put them in `assets/images/`.

- Compress first at **squoosh.app** or **tinypng.com** — both free, both run in the browser
- Export as **WebP**, target **under 300 KB** each
- Aim for about 1600px on the long edge; anything larger is wasted

Card thumbnails look best at 16:10. Gallery images are cropped to 4:3.

---

## 5. Video

Don't host video files in the repo — GitHub caps files at 100 MB and it'll make the page crawl.

**Preferred: unlisted YouTube.**

1. Upload to YouTube, set visibility to **Unlisted** (not Private — unlisted still embeds, and won't appear in search or on your channel)
2. Copy the ID from the URL: `youtube.com/watch?v=**dQw4w9WgXcQ**`
3. Use it: `media: { kind:'youtube', id:'dQw4w9WgXcQ' }`

The page only shows a thumbnail until someone clicks, so an embedded video costs you nothing in load time. It uses `youtube-nocookie.com`, so no tracking until playback.

**For short silent clips** — a simulation loop, a mechanism moving — a self-hosted MP4 is nicer:

- Compress with **HandBrake** (free, desktop): Web Optimized preset, target under 5 MB
- `media: { kind:'video', src:'assets/video/clip.mp4', poster:'assets/images/thumb.webp' }`

---

## 6. Your CV

Export as PDF, name it `cv.pdf`, drop it in `assets/`. Both the hero button and the contact section already link to it. Name the file plainly — `cv.pdf`, not `CV_final_v3_updated.pdf`.

---

## 7. Before you share it

- Open it on your phone. Most people who open your link will be on one.
- Click every link. Dead links on a portfolio read worse than a missing section.
- Set up **Google Scholar** and **ORCID** even with nothing published — ORCID takes four minutes and it's the identifier every application form asks for.
- Ask one engineer and one non-engineer to read it. The engineer catches the technical hand-waving; the non-engineer catches where you've assumed knowledge.

---

## Design notes

Three colours, and each one means something: ultramarine for aerospace, teal for physical AI, ochre for ventures. They run consistently through the filter chips, card borders and section rules, so the three tracks stay legible as three tracks rather than one undifferentiated pile. Type is IBM Plex throughout — Condensed for headlines, Sans for reading, Mono for anything that behaves like data. The background grid and the hero plot are the same idea: your career, drawn as a curve with a dashed section for where it's headed.

If you add a fourth track later, define a new colour variable in `:root`, add it to `TRACKS` in the script, and add a chip in the legend. Three places.
