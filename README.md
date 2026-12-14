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
- English copy should sound like a working UX designer, plain and direct. Avoid AI-sounding titles such as "One shop, three tabs". Write Chinese copy in natural, direct language and use concrete examples of how the game or interface works.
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
| Loader versions: `print` (default, instant camera), `sheet`, `doors`, `flip`, `type`, `count`, `mark`, and cute ones `toro` (cat walks the bar), `jelly` (squishy bar with a face), `stack` (blocks with eyes). Chosen by `?intro=` or `localStorage.intro`; a temporary picker (`.ldpick`) on the left of the index replays them. Remove the picker once one is chosen. | `function loader`, `ldEnd`, `loaderStudy`, `ldX`, `ldReplay`, `LD_MODES` |
| Routing | hash: `#marker` = index, `#about` = About, `#w-<slug>` = a case page (slug = `u` field) |
| About page (statement + portrait `img/about/me.jpg`, Experience/Education rows with a logo tile each (`img/about/logo-*.png`: CREATE favicon crop, NetEase 網易 mark, Riot fist, Berkeley seal, NYU torch; from Wikipedia/Wikimedia and the orgs' own sites) and a colour sweep on hover; same white background and top bar as the home page, Toolkit chips, "Outside of work" tiles with a tappable Toro, big closing line + Email button) | markup `class="ab"`, styles `.ab-*` `.b-*` `.ab-list .lg`, script builds `.ab-kit` chips and the Toro tap |
| Aotenjo case (custom code) | `function AOT`, `AOT_ZH`, `wireAOT` |
| Generic case template | `function GCASE(p, n, o)` and helpers `gP gH gUL gImg gGrid gBA gTabs gCards gOpts gNote gLoop gPh` |
| Case registry | `const CASES={…}` (circus, frag, …) then `CASES.feather=`, `CASES.party=`, `CASES.feelo=`, `CASES.riso=`; Chinese versions in `CASES_ZH` |
| Case accent colour | in the router: `({circus:"var(--c5)",frag:"var(--c1)",…})[p.cs]` |

### Project object (`P`) fields

`t` title, `tz` Chinese title, `g` / `gz` genre line, `d` / `dz` short description, `k` Solo/Team, `ch` category key, `plat` / `pz` platform, `u` URL slug, `link` external link, `img` cover, `web`, `cs` case key (matches `CASES.<cs>`, or `1` for Aotenjo).

### `GCASE` options object

`d` image folder under `img/`, `cta` button text (empty = no button), `endH` end heading, `tag`, `sub`, `meta` [[label,value]], `secs` = list of `[id, navLabel, kicker, h2, bodyHTML]`.
Images: `gImg(dir, file, alt, caption)` → `img/<dir>/<file>.jpg`. Each case also needs `img/<dir>/cover.jpg`.

## Current project order

Featured (UI/UX case studies): FragPunk, Aotenjo, And Then We Go Party At The Shore, Circus Mania, Feather Land.
Experiments (creative coding): Riso Aquarium.
Objects (product design): Feelograph.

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

1. Check all case pages at phone width.
2. Confirm the party page's "Team: Capstone team · Margo" line with the owner.


Block buddies loader (`stack`): one block per home highlight and skill tag, coloured to match. Blocks are lined up in the left-to-right order of their targets (`ldOrder`) so paths never cross; two steps via the Web Animations API: (1) each block, still square, settles at the left end of its word (vertical leads, sideways follows); (2) it stretches right into the highlight. Home text and tag colours stay hidden (`.d-intro.pre` / `.hide`) from the start of this loader until the blocks land. When it ends, `ldMorph()` flies each block onto its target, then the real highlights snap on and the blocks fade.
Toolkit chips use Simple Icons SVGs (CC0) in `img/tools/`, drawn as CSS masks in the ink colour on a Morandi square.
Top bar on home and About: Home · About me · Contact. During the block loader handoff the home text stays transparent (`.d-intro.pre`) until the colours land, then fades up.
Home <-> About switch: one lilac panel (`.pw`) rises, the view swaps under it in `show()`, then it lifts away. Case pages keep their own single-colour wipe (`.cw`).
Toro tile: 3D card (perspective tilt follows the pointer on desktop); the cutout sits at translateZ(60px) and is taller than the tile so its head steps out over the top edge, in front of a white inner frame.
About headline (Direction A, chosen by the user): how she works, from first wireframe to the shipped build; the paragraph points to FragPunk and class game demos. "From China · Based in Berkeley, CA" sits as a small line beside the About me label. The headline must not repeat the home intro (name, game & UX designer, NYU, Berkeley). Education (user-confirmed): UC Berkeley Master of Design 2026–2027 · NYU Tisch undergraduate, Game Design 2023–2026 · Tufts University 2022 (no degree given, so none is shown).
Case overview: `GCASE` takes an optional `ov` ({n,h,s,img:{sectionId:image},col:{category:colour}}) and renders a card grid under the cover, one card per section that has an image, linking to it. Used by FragPunk (7 features). Section jumps go through `aoGo()`, which loads the lazy screenshots above the target and re-corrects the scroll until the section stays put.
Image check (Dec 13): Aotenjo regular-stage table uses final-hud (teal; bg-normal.jpg is actually a red table and is unused), Collections columns are ordered so before/after line up; Party: rps-sel.jpg is the Sphinx asking, riddle.jpg is the hovered answer, riddle-ans.jpg is unrelated and unused; Feather hatching order is hatch-1, hatch-3, hatch-2.
Riso: `gCut` (one cut-out on a colour block) and `gShelf` (cut-outs side by side on one band) use img/riso/cut-*.webp, cut from the renders' flat background.
Home: Riso and Feelograph share one section, `ch:"side"` ("Beyond games").
Loader (Block buddies): the italic letter swap pauses until the loader is done and the intro text no longer drops 6px while hidden, so the blocks land exactly where the highlights end up.
Aotenjo screen map: `aoMap(z)` draws the redesigned screen hierarchy as a tree under the audit (leaf groups sit in a row). Built only from screens shown in the case; tags mark new and merged views.
Launch prep: fonts (Geist, Instrument Serif italic; Latin + Latin Extended only, OFL) live in fonts/ with fonts/fonts.css, and Lenis in js/lenis.min.js, so the page loads no Google Fonts or unpkg (both unreliable in mainland China). The loader is always Block buddies; `?intro=<mode>` previews another, `?loaders` shows the old picker.

## Feelograph rebuilt from raw assets (Dec 13)
- Images come from the Figma file "plant" (slides 1–5, 16–21), exported through the Plugin API in the browser, resized to 2000 px, then saved here at 1600 px.
- Board screenshots are gone. Problem and audience are text cards; mood board, journey, pipeline, sketches and prints are `gGrid` with the new `fit` / `fit cv` option (4:3 frames, contain or cover). Precedent cameras and the three views use `gShelf` cut-outs; the hero and print-out shots use `gCut`.
- Left out on purpose: the "testing" photos on the Figma slides are Gemini-generated, so they are not shown as user testing. The SAM mountain example is only 152 px in the source.
- Aotenjo: the three gameplay clips moved from Turn loop to Shipped. Added Steam screenshots shot-5 (scoring) and shot-6 (Collections hub). All four Steam description clips were already in use.

## MOSS case (Dec 14)
- Team project from the Figma file "Pre MOSS" (view-only for us), section "Final Deck · MOSS". Images were cropped from one 1× render of that section via the Figma connector, using layer positions from its metadata; they live in img/moss/.
- Card is in `P` with `cs:"moss"`, `ch:"side"`, colour `--c1`. Case is `CASES.moss` / `CASES_ZH.moss` (GCASE, `MS_="moss"`).
- Role: all four team members were designers with no split roles (confirmed by her, Dec 14).

## Dec 14: groups, covers, live tank, Party extras
- Home groups are now `ch:"game"` (Games · Game design and UI/UX), `"product"` (MOSS, Feelograph) and `"code"` (Riso Aquarium). P order follows the groups, which also sets page numbers and "Next case".
- Covers: every case has `card.jpg` (1200×900, used on the home cards, `p.img`) and `cover.jpg` (1600×1000, case hero), composed at those ratios so nothing important is cropped. Feelograph and Riso covers are cutouts on a flat colour.
- `tank/` is a trimmed copy of the riso-aquarium renderer (`tank3d.js`, `riso.js` from XinyueRen77/riso-aquarium, plus three.js r169 self-hosted in `tank/three/`). It runs the sample scene only, with shape and ink buttons, no zoom (so the page scroll is not captured) and no AI. The Riso case embeds it with `gTank()`; the iframe posts its height to the page.
- Party: `clip-1…6.mp4` are the Steam description clips (app 4461390). `a-*.webp` are animated loops and `cut-*.webp` props built from frame sequences in the Unity project (`Capstone_theatergame/Assets/Art/Characters`, `Switch_Heads`, `Animation/PlayingInstrument`, `Animation/RPS/BG`, `Billboards/Environmental`). `sketch.jpg` is `Assets/Art/LevelSketch.JPG`.
