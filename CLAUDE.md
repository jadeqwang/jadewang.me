# CLAUDE.md

Notes for Claude Code working on **jadewang.me**: a one-page music site for the artist Jade Q Wang and her album-in-progress *Rare Earth*.

## Shape of the project

- Static site served by GitHub Pages from `main` (root). **No build step, no framework, no package.json.** Keep it that way unless the owner asks otherwise.
- `index.html` holds all content except lyrics. `lyrics/index.html` (served at `/lyrics/`) has the words to the released songs; it shares `site.css`, the header and the footer, and is linked from the closing row of the tracklist (`.track-lyrics`) and from the footer (not the nav, which has no room at 390px). `assets/css/site.css` holds all styles. `assets/js/site.js` is progressive enhancement only, so the page must still work without it.
- Paths are root-absolute (`/assets/...`) because the site is served at the domain root. Preview with `python3 -m http.server` from the repo root, not by opening the file directly.
- `CNAME` contains `jadewang.me`. Don't delete it.
- Short links (redirect pages, `noindex`): `/s/` → Spotify artist page (printed on a sticker QR code, so never change or remove it); `/y/` → YouTube playlist "Jade Wang music videos" (`PLYfyMosbqseI`), starting at whichever video is first in that playlist, currently Chaos Monkey (`y5LVLYV0izo`).

## Design system (match it; don't introduce new colors or fonts)

The palette comes from the album artwork and matches the printed MOO card.

| Token | Value | Use |
|---|---|---|
| `--navy` | `#0c2a50` | page ground (matches the header art's sky) |
| `--navy-2` | `#163a68` | panels on navy |
| `--cream` | `#f5e6c9` | text on navy; light section ground |
| `--blue` | `#8fb7e3` | labels on navy |
| `--orange` | `#f47a28` | primary button and status dot only; never as text on cream (fails contrast) |
| `--muted` | `#4b5d76` | secondary text on cream |

- **Display type:** Archivo at `font-stretch: 125%`, weight 800, uppercase for headings (`.display`).
- **Labels and UI:** DM Mono, uppercase, letter-spaced (`.kicker`, `.label`, buttons, nav).
- **Body:** Archivo at normal width.
- Chinese characters (e.g. 望明月) fall back to system CJK fonts via the `--sans` and `--mono` stacks. Song titles put the Chinese name in parentheses, e.g. "Moongazing (望明月)".
- Square corners (2px) on buttons; 12px radius only on the media embeds.

## Content facts (don't invent others)

- Artist: Jade Q Wang. Spotify artist `7vnTuvlsowMY5XmkqCdc84`, "Rare Earth (album)" playlist `7i22u5oEuRglDkWD7JoBW7` (the Listen player embeds it), YouTube `@JadeQWang`, X `@qiqing`, RedNote "Qiqing" (profile `678957e1000000000a03ded5`, footer link only; the nav has no room at 390px).
- *Rare Earth* is an album released one song at a time. There's no album release date, so don't add one.
- Songs, in release order (Spotify track / YouTube video): Rare Earth (alt pop `42m7clPxBmOoHmdSFTCLIb`, Spotify only; techno remix, the popular version, `3o6YBqvXcNFlbVY5TlZDpd` / `xk2WN7TQn88`), Orbital Sunrise (`1ovDSfnoA9JPNdYeWgjdYo` / `GKVOH-Tjd2U`), Moongazing (望明月) (`5iaRwTBBWpLqXfElAgSNIY` / `_j_IVgA-pf8`), Rewind (Spotify pending / `BU4htU-Rrog`), Hold Fire (`pCrO5CFEGuk`), Chaos Monkey (`2FnpOeOLiJqPtAmUUDQf1R` / `y5LVLYV0izo`), Proof (in the works), Second Law (in the works), Merge (in the works), The Vibe Coding Song (一笔一画) (in the works), Halys (in the works).
- Tracklist rows link to YouTube ("Watch →"), one link per song; Spotify is covered by the playlist player and the Follow button.
- Watch pages, shown in "Made for the songs": moongazing.cc (animated video; its International Moonbase uses only real technologies and science experiments, unlike film moonbases) and orbitalsunrise.cc (Leonov's spacewalk and the Voskhod-2 landing; the on-screen equations match what he was computing, from a trajectory reconstruction using mission logs, his memoirs, a weather model and other primary sources), and holdfire.cc (film in production; a deep dive into 34 nuclear near-misses, built on the song's Fibonacci count). Cards follow release order and their kicker numbers match the tracklist. Not every song gets one, so only add a card when one exists.
- The Watch box embeds the YouTube playlist "Jade Wang music videos" (`PLYfyMosbqseI`) and starts at its first video, so reordering the playlist on YouTube changes what plays; no site change needed.
- Open TODO: add Rewind to the Spotify playlist once it's live there (no site change needed).

## Common tasks

- **Every new song release:** update `/y/index.html` so it starts at the video that is now first in the "Jade Wang music videos" playlist. Swap the `v=` video ID in all four places (meta refresh, canonical, `location.replace`, the fallback link) and keep `&list=PLYfyMosbqseI`. The short link must always open the first video in the playlist.
- **Tracklist changes:** edit the `<ol class="tracklist">`; status classes are documented in the HTML comment above it and in README.md. Released songs link both the title and "Watch →" to the YouTube video.
- **Lyrics changes:** edit `lyrics/index.html`. Each song is an `<article class="song">` whose words sit between `LYRICS START: Song` / `LYRICS END: Song` comments: one `<p class="stanza">` per stanza, one `<span class="line">` per line, words verbatim, no section labels (Verse, Chorus), `lang="zh-Hans"` on Chinese. Only released songs, in release order, numbered as in the tracklist; a new song also needs a row in the song index at the top. English translations (Moongazing's Chinese lines, Chaos Monkey's rap, 一通百通 and 听话) are the `class="line gloss"` lines.
- **New or replaced images:** export both `.webp` and `.jpg` (quality ~82) into `assets/img/`, keep `width`/`height` attributes accurate, and use `loading="lazy"` for anything below the hero.
- **Link preview image:** `assets/img/og-image.jpg` is 1200×630. If the name or tagline changes, regenerate it to match.

## Before committing

- Check both pages (`/` and `/lyrics/`) at 1440px and 390px wide. There should be no horizontal scroll, and the nav fits on one row at 390.
- Keep tap targets at least 44px tall and text contrast at least 4.5:1.
- Keep the HTML valid (e.g. `npx html-validate index.html lyrics/index.html`).
