# apps.turtlecute.org

A wall of squares, one per app: the logo in front, the app's screens behind, a glass label on top.
Click a square for the close-up with downloads; the last square (the turtle) opens the links. Static, no
JavaScript of its own. The one third-party request is the Umami analytics script (s.turtlecute.org).

## Add an app

Make a folder in `apps/` with three files:

| File | What it is |
|---|---|
| `app.toml` | The data. Copy one from another app and change the values. |
| `icon.svg` | The app icon, 72×72 tile (`viewBox="18 18 72 72"`), the same as the `docs/logo.svg` files. |
| `shot.html` | A small HTML picture of the app, drawn for a square (the back of the tile and the close-up). Use the classes in `src/style.css` (`.ph` phone, `.win` window, `.row`, `.card`, `.bt`, `.sw` …) and the icons in `src/glyphs.svg` (`<svg class="g"><use href="#g-chev"/></svg>`). On a phone 1em is 14 sp, in a window 1em is 13 pt. A `<style>` block in this file moves into the page CSS; start its selectors with `#<folder>`. The build applies them to the close-up and to the back of the square. |

`app.toml` fields:

```toml
name = "Plico"
noun = "mail client"          # the kind of app, on the label
category = "CommunicationApplication"   # schema.org applicationCategory, for search engines
order = 1                     # place on the wall
size = "l"                    # optional: large square (default: medium)
color = "#3F51B5"             # underline, panel tint, picture background
backdrop = "#1E1E2E"          # optional: picture background, if not `color`
line = "Email for Android that arrives in seconds, without Google."   # the lead: what it is, one sentence
text = "Plico works with any email account that has IMAP ..."   # 1-2 sentences for a visitor who knows nothing
points = ["Blocks email trackers", "Spots fake senders and links", "Tiny: 4.2 MB"]   # optional: short pitches, a few words each
note = "Not made by …"         # optional: small print at the foot of the close-up
platforms = ["Android 15+"]        # in the label; the oldest version ("15+") goes on the button
license = "GPL-3.0"
repo = "Turtlecute33/Plico"
brew = "turtlecute33/tap/x"         # optional
zapstore = "app.plico"              # optional: Android package id; adds a Zapstore button

[[download]]                  # one block per platform
label = "Android"
repo = "Turtlecute33/Plico"
asset = '\.apk$'              # regex for the release asset name
```

The build gets the version, size and link of each download from the newest release that has a
matching asset (pre-releases too). `repo` can be a list: the first repo with a match wins (MegaGlass:
the new repo, then the archived one). When no release has a matching asset yet, the close-up shows
no button for it. An APK is not a download from this site: its button opens the GitHub release, next to
the Fonte button and the Zapstore button.

Each app with an Android download also gets a Fonte button, with no field in `app.toml`. It opens the add
page of Fonte (`fonte.turtlecute.org/add/#` and the repo of the Android download), and Fonte installs the
app and keeps it up to date. The button has the Fonte icon from the sprite, the same mark as the "Get it on
Fonte" badge in the app READMEs. Fonte itself gets no button.

## Build

```zsh
GITHUB_TOKEN=$(gh auth token) python3 build.py   # writes _site/
python3 build.py --offline                       # no network; links go to the releases page
```

Python 3.11 or later, standard library only. The GitHub Action builds on each push and once a day,
so a new app release shows on the site within a day.

## Notes

- Font: [Redaction](https://github.com/jeremymickel/Redaction) by MCKL, SIL OFL 1.1 (`fonts/OFL.txt`).
  The files are subset to Latin with `pyftsubset`.
- Names decode through the Redaction cuts (100, 50, 20, Regular) as a square comes into view.
  Do not put `text-wrap: pretty` on text that runs this animation: together they crash WebKit at
  phone widths.
- The wall packs large (6×6) and medium (3×3) squares on a 12-column grid; the wall label fills the
  last gap. With 12 apps, large squares at places 3, 5, 6, 11 and 12 (now Ombra, Fonte, Whoops, Automa
  and Nubo) leave no holes on desktop, tablet or phone. On desktop the count of medium squares (with the wall
  label) must be a multiple of 4. Check the wall after you add an app or change `size`.
- The header is for a visitor who does not know the apps: "Built by" and the `handle` (opens the about
  close-up), `lead` (the title) and `intro` (what the apps are, and what to do) in `site.toml`. The buttons
  in a close-up are only for getting the app; the full requirement and the file size are in the tooltip.
  The close-up has no line or table of facts: put what a new visitor must know in `line` and `text`. Explain
  a service that the app uses (Obscura, Filen, BTCPay Server) in plain words.
- Search: `title`, `description` and `tagline` in `site.toml` make the search result and the share
  card. The build also writes JSON-LD (the author and one `SoftwareApplication` for each app),
  `robots.txt`, `sitemap.xml` and `llms.txt`. `src/og.png` is the share image (1200×630) and shows
  the header; make it again when you add an app or change the header.
- Icons are inlined once as `<symbol>`s; the square and the close-up point to them with `<use>`. The UI
  icons for the pictures (`src/glyphs.svg`) go in the same sprite.
- Draw each picture from the real app: run it in the emulator with made-up data, or use the banner in
  its repo. Do not use personal data. A claim in `line` or `points` must have a source in the app repo.
- The text spacing uses three steps in `src/style.css`: `--s1` inside a group, `--s2` between parts of a
  group, `--s3` between groups.
- The wall label is a square like the apps: `src/turtle.svg` (a 24×10 pixel drawing with two leg frames)
  walks the front, and its close-up (`#about`) holds `role`, the `about` paragraphs and the `[links]` from
  `site.toml`. On touch screens one square
  turns every 3.5 s; the loop in `src/style.css` is 45.5 s for 13 squares. When you add an app, change
  the loop and the percentages in `turn-loop`.
- Animate `transform`, not `translate`, on an `<svg>`: Chromium keeps `translate` on the main thread.
- Analytics: Umami, no cookies. The script loads from `s.turtlecute.org`, a first-party alias on the Pangolin
  server for `umami.priorato.org`: ad blockers block `umami.*/script.js` (EasyPrivacy). Do not go back to
  `umami.priorato.org`. The script tag and the CSP are in
  `src/index.html`. `data-domains` stops counts from local builds. Click events (Umami → Events):

  | Event | Properties | Click on |
  |---|---|---|
  | `open-app` | `app` | a square on the wall |
  | `download` | `app`, `platform` | a download button in a close-up (Android: the GitHub release) |
  | `fonte` | `app` | the Fonte button in a close-up |
  | `zapstore` | `app` | the Zapstore button in a close-up |
  | `open-about` | | the turtle square, or "Built by" in the header |
  | `link` | `to` | a link in the about close-up |
