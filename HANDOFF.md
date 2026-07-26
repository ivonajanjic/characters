# Feud — Character Customization Prototype

Mobile-only clickable prototype for the family / character customization flow.
Single self-contained file. Open `index.html` on a phone, or drag it into a
browser (it boxes itself into a 390×844 phone frame on desktop).

```
CharacterCustomization/
├── index.html        ← the whole prototype (~1100 lines, no build step, no deps)
├── Assets/           ← Background, BlueBanner, EditButton, NameBadge, Dice, Heart, HomeSet
└── Characters/       ← 30 renders, 9 characters
```

Nothing is bundled or minified. Relative paths only, so the folder must stay together.

---

## Scope (decided, don't relitigate)

| Decision | Value |
|---|---|
| Purpose | Test the **customization interaction** only |
| Platform | Mobile-only, mobile-first |
| Skin tones | **3** (brief says 4–5 — deliberately ignored; 3 is what exists as renders) |
| Family size | **3** (the 4-character wireframe was flagged as cramped) |
| Collections / rarity / sorting | **Out.** Sorting UI was built then removed on request |
| Animations / poses | **Out** — game feature, skipped here |
| Design source | Figma "Character Customization UX". The Figma MCP has never connected in-session; Ivona supplies screenshots instead, which works well |

---

## Screen flow

```
boot → onboard-name → onboard-meet → hub ⇄ family ⇄ character
                                      └─ "Onboarding" button restarts the flow
```

- **onboard-name** — family in silhouette, name card, NEXT
- **onboard-meet** — navy MEET banner, family lit, RANDOMIZE / I LIKE THEM
- **hub** — HomeSet artwork, three buttons: FAMILY, ONBOARDING, BUILDER (stub)
- **family** — blue banner + name, 3 characters, name badges, BACK
- **character** — hero + side thumbnails, customization panel, roster, X

`hub` and `stage` are the only two `.screen` elements. Everything from
onboarding through character detail is **one screen** (`#stage`) driven by
`data-mode` — that's what makes the transitions continuous.

---

## The one architectural idea

**The three character `<img>`s are the same DOM elements in every mode.**
Only their box geometry changes; a FLIP animation (`transition()` in the
script) measures before/after rects and animates the delta away with
`transform` only.

Consequences worth remembering:

- The member box **is the render's own square canvas** in every state.
  That keeps scale uniform so nothing distorts mid-flight.
- Thumbnails **crop rather than shrink** — the box scales down uniformly
  while `clip-path` closes in on head-and-torso.
- `clip-path` also clips hit-testing. Each render is ~27% transparent
  margin per side, so `inset(0 22% 0 22%)` stops the boxes stealing taps
  from their neighbours. Useful side effect, keep it.
- Selecting a character is a **zoom**, not a cross-fade, because it is
  literally the same element moving.

Stagger is deliberate: the zoom lands first, UI arrives ~250ms later.
Delays sit on the *incoming* state only, so exits stay immediate.

---

## Asset conventions

Filenames drive everything. Character display names come from the filename
(`JANET`, `WHYKING`, `2FAST`) — the JOSIE/MIKE/SOPHIA names in the early
wireframes are **disregarded**. A character's name follows it when swapped
into a slot; manual renaming still overrides.

```
Name_0T.png        tone only          Jake, Janet, Chickita
Name_g_0T.png      gender + tone      GoodBunny, Whyking, Santa
Name.png           fully baked in     2Fast, Bagger, TaBoo
```

Roster is 9 characters / 30 files. TaBoo is the only locked one
(Santa was unlocked on request). Locked/in-use states live in `CHARS` +
`usedBy()`.

### Two sizing gotchas, both already solved

1. **Wide transparent margins.** `object-fit:contain` sized by column
   width renders the figures tiny. Fix: the member box is `85cqw` and the
   outer two columns are nudged inward so the widest poses (2Fast, Jake)
   clear the frame edge.

2. **`FOOT[]` — the standing-plane fix.** Every render has a different
   amount of empty space below the feet (1.0% Jake → 8.0% Chickita), and
   `contain` bottom-aligns the *image*, not the figure. Without correction
   the characters visibly float at different heights. `FOOT[]` holds a
   per-**file** offset measured from each alpha bounding box, applied as
   `translateY(var(--foot))`. Per-file, not per-character — Santa's f/m
   renders differ by 3.4% on their own.

   **If renders are re-exported, regenerate `FOOT[]`:**
   ```python
   from PIL import Image; import os
   for f in sorted(os.listdir('Characters')):
       im = Image.open('Characters/'+f).convert('RGBA'); H = im.size[1]
       print(f'"{f[:-4]}":{(H-im.split()[3].getbbox()[3])/H*100:.2f}')
   ```

Chickita is on a 361×625 canvas rather than the ~629² everything else
uses, so she reads slightly small and left of centre. Re-exporting her on
a matching canvas would fix it.

---

## Layout system

- `cqw` units throughout (`#phone` is `container-type:inline-size`), so
  1cqw = 1% of phone width. Works full-screen on mobile and boxed on desktop.
- Vertical positions are % of height; sizes are cqw. Values were measured
  off the comps.
- `--cast-top: min(39.5%, 97% - 116.6cqw)` clamps the family cluster
  (cast + badges + BACK) so it can't run off a short screen. Tall phones
  get 39.5%; short ones lift the whole group. Banner, podium and badges
  all derive from it.
- Long family names auto-shrink via `fitText()` — randomized names vary a
  lot ("THE FUMBLETHORPES" vs "THE PANICLES").

**Watch the aspect ratio.** The comps are ~0.57 (roughly iPhone SE
proportions); modern phones are ~0.46. Always check both — several bugs
only appeared on the short one.

---

## Onboarding silhouette

```css
filter: saturate(.70) contrast(.85) brightness(.26) hue-rotate(-8deg);
```

Approximates Ivona's Figma image-adjustment settings. **Order matters** —
`contrast()` below 1 pulls darks back toward mid-grey, so it must run
*before* `brightness()`, not after. Getting this backwards silently
undoes the darkening.

Image treatment options in general: CSS filters (runtime, animatable),
SVG `feColorMatrix`/`feComponentTransfer` (precise curves, still runtime),
or baked variants via Pillow.

---

## Landmine: `font` shorthand

Rules written as `font: 900 3cqw/1.2 inherit` are **invalid CSS** —
`inherit` can't appear inside a shorthand, so browsers drop the whole
declaration. Thirteen rules were affected and text silently rendered at
browser defaults for several rounds of "tuning" that did nothing.

All converted to longhand (`font-weight` / `font-size` / `line-height`).
**Don't reintroduce the shorthand-with-`inherit` pattern.**

---

## Verifying changes

Screenshots in the sandbox need a stub, because Chromium won't launch
and the apt mirror is blocked:

```bash
pip install playwright --break-system-packages
python3 -m playwright install chromium
# stub the one missing lib — headless Chromium links it but never calls it
printf 'unsigned long XDamageCreate(void*a,unsigned long b,int c){return 0;}
void XDamageDestroy(void*a,unsigned long b){}
int  XDamageQueryExtension(void*a,int*b,int*c){if(b)*b=0;if(c)*c=0;return 0;}
void XDamageSubtract(void*a,unsigned long b,unsigned long c,unsigned long d){}' > /tmp/stub/x.c
gcc -shared -fPIC -o /tmp/stub/libXdamage.so.1 /tmp/stub/x.c
LD_LIBRARY_PATH=/tmp/stub python3 shot.py    # launch with --no-sandbox
```

Worth doing on any layout change: screenshot at **390×844, 390×683 and
375×667**, and check the console for errors and 404s. Measuring rendered
pixels beat eyeballing repeatedly — both the filter strength and the
standing-plane bug were misdiagnosed by eye first.

---

## Open / known

- **Icons** — Dice and Heart are Ivona's assets; the pencil in the name
  card is still an inline SVG.
- **Typeface** — system stack (SF Pro on Apple) at weight 900. If the comp
  uses a specific face, it needs supplying.
- **Roster tiles** show real characters; the comp had empty greyboxes.
- **Roster scrolls** by ~20px at 9 characters. More characters will want a
  taller panel or a scroll affordance.
- **Uniform character scale** — the comps place and scale each character
  individually; the prototype uses one grid, so Janet reads slightly
  smaller than in the comp. Scale is capped by whatever keeps 2Fast inside
  the right frame edge.
- **Carousel vs roster** are two different mental models on one screen
  (carousel walks the 3 family slots; the grid swaps who fills the current
  slot). Fine at 3 — worth revisiting if family size grows to 4.
