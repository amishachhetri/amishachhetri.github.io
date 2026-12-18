# Amisha Chhetri: experiential marketing portfolio

A single-page, static website: plain HTML, CSS and JavaScript in `index.html`, with no build step and no framework. Open `index.html` in a browser to view it.

## Who it's for
Hiring managers and directors in experiential marketing, brand activation and community roles in New York. They will spend about two minutes on the site, so clarity beats cleverness.

## Concept
"The Venue": a New York glass tower drawn in architectural line art. Visitors click the door, ride an elevator (its button panel is the directory), and each floor is a project room with its own brand theme.

| Hash | Floor | Project | Theme class |
|---|---|---|---|
| (none) | Lobby | Intro, "Step inside" / "Skip the tour" | `.t-venue` |
| `#dance-floor` | 1 | Naach Columbus (founded dance community) | `.t-naach` |
| `#main-stage` | 2 | NAYMH youth mental-health conference + naymh.org | `.t-naymh` |
| `#pop-up` | 3 | Rare Beauty "Beyond the Unboxing" concept pop-up | `.t-rare` |
| `#after-party` | 4 | Spill the Drink party card game | `.t-spill` |
| `#rooftop` | R | About, experience, skills, contact | `.t-venue` |

## Files
- `index.html`: the whole site (markup, styles, scripts).
- `media/`: photos (webp), video clips (mp4) and their poster frames (jpg).
- `naymh/p01.webp` to `p29.webp`: NAYMH conference booklet pages, used by the flipbook.
- `naach.mp4`: workshop video behind the Naach stage.
- `thumb.png`: 1200x630 link-preview image.
- `Amisha-Chhetri-Resume.pdf`: resume.

## How the code is organized
- Rooms are `<section class="room">` elements; exactly one has `.on`. The elevator overlay is `#lift`. Key functions: `show(i)`, `ride(t)`, `callLift()`. Hash routing maps the hashes above to floors.
- Each floor has a case-study `<article class="page cs">` (role, timeline, team, tools, stats, challenge, idea, what I did, results, what I learned) and an interactive scene beside it.
- Theme colors live in CSS variables on the `.t-*` classes (`--bg`, `--ink`, `--gold`, `--rose`, `--display` and so on).
- Interactive pieces:
  - Floor 2: booklet flipbook plus full-screen reader (`#bview`), and the "Take your seat" conference experience (`#cday`).
  - Floor 3: four-stage pop-up journey (Arrive, Explore, Exchange, Leave), the heart advent calendar, and a camera photo booth.
  - Floor 4: a tap-to-deal card deck with eight categories.

## Rules to keep
- Child elements of rooms must use `visibility: inherit`, never `visible`, or they leak onto other floors.
- Never invent numbers, quotes or testimonials. Every stat on the site is real and came from Amisha.
- Keep the voice warm, specific and plain. No buzzwords.
- Check every change at laptop width (1440px) and phone width (390px).
- The photo booth's "Save my print" uses a Claude artifact feature when available and falls back to a normal browser download on any other host.

## Still to do
- Add testimonials when Amisha has them (none yet; don't add placeholders).
- Add the Naach Columbus website link once it's live.
- Deploy to Amisha's own domain.
