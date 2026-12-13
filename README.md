# Xinyue Ren — portfolio site

A minimal UX / game-UX portfolio meant to replace xinyueren.carrd.co.
It is one static page (`index.html`) plus images in `img/`. There is no build step and no framework. The only outside script is Lenis (smooth scroll), loaded from unpkg.

This README is also the **handoff note**: any person or AI picking this up on another device should read it first.

## Run it

```bash
python3 -m http.server 8765
```

Open http://localhost:8765/. Opening the file directly also mostly works, but some image `decode()` calls behave better over http.

Live preview (private to the owner): Claude artifact `5466a915-25a9-4df1-b23d-ccfd0f5c8f0c`.

## Design rules (from the owner, keep these)

- Small dot cursor, smooth motion (Lenis), **square corners everywhere** (`.pv,.pv *{border-radius:0!important}`).
- Morandi highlight colours only: CSS vars `--c0`…`--c7` (line ~141).
- **No texture, grain or noise.**
- Clicking a project opens its case study page.
- English copy should sound like a working UX designer, plain and direct. Avoid AI-sounding titles such as "One shop, three tabs". The Chinese copy currently reads like machine translation; the owner said to leave it for now.
- Use sharp, real images. Don't use crops of presentation slides. **Don't invent facts** (roles, numbers, results). If something isn't known, ask.
- Don't use "Chapter one / 第一章" wording for categories.

## Structure of `index.html`

Everything lives in one file: CSS at the top, markup, then one big `<script>`.

| What | Where (search for) |
|---|---|
| Colour vars | `--c0:` |
| Language (EN / 中文) | `let LANG` — stored in `localStorage.lang`; switching reloads the page. `tr(en, zh)` helper. Static text uses `data-zh="…"` attributes. |
| Project list | `const P=[` — one object per project (see fields below) |
| Category headings | `const ch=` — `[label, name, key]`, e.g. `["Featured","UI/UX case studies","case"]`. Rendered as `label · name`. |
| Index layouts | `const TOCS=` — `cards` (default), `list` ("Contents"), `chapters` (shown as "Sections") |
| Index builder | `function buildTOC` |
| Scroll "fly-in" intro (thumbnails on a curved strip fly into the card grid; inspired by joshuabaker.com) | `function flyBuild`, `function flyTick` |
| Loader (flipbook of all project covers, slowing down, featured last; then breaks into Morandi tiles that fall; click or any key skips) | `function loader`, `ldEnd` |
| Routing | hash: `#marker` = index, `#w-<slug>` = a case page (slug = `u` field) |
| Aotenjo case (custom code) | `function AOT`, `AOT_ZH`, `wireAOT` |
| Fragpunk case (custom code) | `const CL`, `STEPS`, etc. |
| Generic case template | `function GCASE(p, n, o)` and helpers `gP gH gUL gImg gGrid gBA gTabs gCards gOpts gNote gLoop gPh` |
| Case registry | `const CASES={…}` (circus, frag, …) then `CASES.feather=`, `CASES.party=`, `CASES.feelo=`, `CASES.riso=`; Chinese versions in `CASES_ZH` (party/feelo/riso currently reuse the English) |
| Case accent colour | in the router: `({circus:"var(--c5)",frag:"var(--c1)",…})[p.cs]` |

### Project object (`P`) fields

`t` title, `tz` Chinese title, `g` / `gz` genre line, `d` / `dz` short description, `k` Solo/Team, `ch` category key, `plat` / `pz` platform, `u` URL slug, `link` external link, `img` cover, `c` colours, `m` motif, `web`, `cs` case key (matches `CASES.<cs>`; omit for no case page).

### `GCASE` options object

`d` image folder under `img/`, `cta` button text (empty = no button), `endH` end heading, `tag`, `sub`, `meta` [[label,value]], `glance` [[big,small]], `secs` = list of `[id, navLabel, kicker, h2, bodyHTML]`.
Images: `gImg(dir, file, alt, caption)` → `img/<dir>/<file>.jpg`. Each case also needs `img/<dir>/cover.jpg`.

## Current project order

Featured (UI/UX case studies): Fragpunk, Aotenjo, And Then We Go Party At The Shore, Circus Mania, Feather Land.
Experiments (creative coding): Riso Aquarium.
Objects (product design): Feelograph.
Games · Solo and Games · Team: the older game projects.

## Image sources (for future edits)

- `img/party/` — `ss1–7` Steam screenshots (app 4461390). `opt-*`, `rps*`, `riddle*` are UI frames from the Capstone Figma file. `ui-*` are boards made from the Unity project's raw UI art (`Capstone_theatergame/Assets/Art/UI`).
- `img/feelo/` — from the "Xinyue portfolio" Figma file (Feelograph frames).
- `img/riso/` — full-resolution canvas captures of riso-aquarium.vercel.app (repo XinyueRen77/riso-aquarium).
- Other folders were exported earlier from the owner's Figma files and project builds.

## Facts about "And Then We Go Party At The Shore" (海边终幕旅行)

- Steam: https://store.steampowered.com/app/4461390/ (developer Margo, coming soon).
- Capstone team project. Unity 6, Yarn Spinner. **Audience: PC players 16+ who like theatrical / art games. It is NOT a children's game.**
- The owner's role, as stated on their earlier slide: game design, interaction design, narrative, visual design.

## Open to-dos

1. The Chinese body text for the party, Feelograph and Riso cases (they show English in 中文 mode).
2. Check all case pages at phone width.
3. Confirm the party page's "Team: Capstone team · Margo" line with the owner.
4. Optional: rewrite the Chinese copy so it doesn't read like machine translation.
5. Optional: decide whether to keep the "Games · Solo / Team" sections.
