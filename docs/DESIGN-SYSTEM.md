# THUNK Design System Specification

*One consistent spec, distilled from six official design systems. Apple HIG is primary for usability and accessibility; the other five supply spacing, grid, type, and component discipline where HIG is silent. Where systems conflict, this document picks one rule, names the source, and records what was rejected and why. No conflicting scales are mixed.*

Status: pre-prototype (slow-cook phase). No interface exists yet, so nothing here has been "applied" — §11 is the audit checklist to run against every page and component at build time. Stack assumption: React Native / Expo + TypeScript, phone-first, iOS + Android. Units are density-independent points (pt/dp treated as one unit, written `pt`).

Sources studied (official, Dec 2026):
- Apple HIG — https://developer.apple.com/design/human-interface-guidelines
- Google Material 3 — https://m3.material.io
- Microsoft Fluent 2 — https://fluent2.microsoft.design
- IBM Carbon — https://carbondesignsystem.com
- Atlassian — https://atlassian.design
- Ant Design — https://ant.design

---

## 1. Comparison of the six systems

| Dimension | Apple HIG | Material 3 | Fluent 2 | IBM Carbon | Atlassian | Ant Design |
|---|---|---|---|---|---|---|
| Spacing base | none published | 8dp, nested 2/4/6/10 | 4px, exceptions 2/6/10 | 2/4/8 multiples | 8px (`space.100`) | 8 grid, tokens step 4 |
| Spacing ladder | — | 0–72, 4-increments | 0–56, 4-increments | 2,4,8,12,16,24,32,40,48,64,80,96,160 | 0,2,4,6,8,12,16,20,24,32,40,48,64,80 | 4,8,12,16 verified; rhythm 8/16/24 |
| Grid | safe areas, size classes | panes; 4 col compact, 8 medium | 12 col default, flexible | 2x grid: 4/8/16 col | 2/6/12 col | 24 col always |
| Phone margin/gutter | system safe area | 16 / pane spacer 24 | unspecified (×4) | 0 margin + 16 padding / 32 gutter | 16 / 12 | gutter 8 at xs |
| Breakpoints | compact/regular per axis | <600 / 600–839 / 840–1199 / 1200+ | 320/480/640/1024/1366/1920 | 320/672/1056/1312/1584 | 320/480/768/1024/1440/1768 | 576/768/992/1200/1600 |
| Body text | 17/22, min 11 | 16/24, 14/20, 12/16 | mobile 15–17; web 14/20 | productive 14, expressive 16 | 14/20, long-form 16 | 14/22, small 12, large 16 |
| Touch target | 44pt default, 28 floor | 48dp | 44 iOS/web, 48 Android | none verified | 24px (WCAG AA floor) | control height 32, large 40 |
| Radius | system shapes | 0/4/8/12/16/20/28/32/48/full | 0/2/4/8/12/circle | layering + 1px borders | 2/4/6/8/12/16/full | 2/4/6/8 |
| Elevation | materials/blur | 6 levels, tonal | 6 shadow steps 2–64 | gray layer steps | sunken/default/raised/overlay | shadow tokens |
| Motion | springs, Reduce Motion | 50–1000ms, emphasized easing | qualitative only | 70–700ms, productive/expressive | 50–600ms, exit < enter | 100/200/300ms |
| Contrast | 4.5:1 text, 3:1 large/bold/icons | 4.5:1 small, 3:1 large/graphics | 4.5:1, 3:1 large | WCAG AA 4.5/3/3 | — | AAA 7:1 claimed body |

Reading: five of six systems converge on an 8-unit rhythm with 4-unit half-steps; HIG publishes no spacing scale at all. Body text converges on 14–17 with a 12 floor (HIG minimum 11). Touch targets diverge dangerously (24–48) — HIG/Material/Fluent cluster at 44–48, Atlassian/Ant are desktop floors. Grids diverge most: 2, 4, 12, 16, and 24 columns all claim authority.

---

## 2. Conflict resolution — the decisions

### 2.1 Spacing: ONE scale, 8pt base with 4pt half-step

**Adopted:** a single scale, base unit 8pt, half-step 4pt. Every spacing value in THUNK is one of these tokens. Nothing else. (Sources: Atlassian 8px base, Material 8dp scale, Carbon 2/4/8 multiples, Ant 8-grid — the consensus of four systems; Fluent's 4px ramp is the same ladder read at finer grain.)

| Token | Value | Typical use |
|---|---|---|
| `space-0` | 0 | flush |
| `space-1` | 4 | icon–label gap, badge padding, hairline offsets |
| `space-2` | 8 | compact gaps, chip padding, list row internal |
| `space-3` | 12 | control padding, card title→body, target separation |
| `space-4` | 16 | screen margin (phone), card padding, section gaps |
| `space-5` | 20 | large control padding, sheet padding |
| `space-6` | 24 | screen margin (tablet), section separation |
| `space-7` | 32 | major section breaks |
| `space-8` | 40 | hero spacing |
| `space-9` | 48 | touch-target floor height, empty-state padding |
| `space-10` | 64 | onboarding breathing room |
| `space-11` | 80 | full-screen ritual moments only |

Rules:
- **Rejected:** 2/6/10 values (Fluent exceptions, Atlassian `space.025/.075`, Material nested units) except optical icon alignment inside a 48pt target, never as layout spacing. A 6pt gap is how scales rot.
- **Rejected:** Carbon's 96/160 and Fluent's stop-at-56 — phone screens need neither; 80 is the ceiling.
- Proximity = relatedness (Fluent, Atlassian, Ant all agree): related items `space-1`–`space-3` apart, groups `space-4`–`space-6`, sections `space-7`+.
- Spacing tokens do not change with screen size (Carbon); at larger breakpoints you jump steps, you don't invent values.

### 2.2 Grid: 4-column phone grid, Material window classes

**Adopted:** Material 3 window size classes as the responsive model (numeric, cross-platform, maps cleanly to React Native width), with HIG safe-area behavior layered on top (§3). Grid: **4 columns on phone, 8 on medium, 12 on expanded**; margin 16pt phone / 24pt medium+; gutter 16pt phone / 24pt medium+.

- **Rejected: Ant 24-column grid.** Designed for dense desktop admin (1440px canvas, ≤4 boxes across). On a 390pt phone each column is ~14pt — spans become arithmetic homework with no layout benefit. Its gutter formula (16+8n) survives inside our scale; the 24 columns do not.
- **Rejected: Carbon 16-column / 32pt gutter.** The 2x grid's 8pt mini-unit is adopted in spirit (our spacing base), but 16 columns and a 32pt gutter waste phone width; Carbon has no phone tier between 320 and 672. Its 4-column small grid + 16 padding is, however, exactly our phone grid.
- **Rejected: Atlassian 2-column mobile.** Too coarse for wardrobe/tournament card layouts; its 16 margin / 12 gutter is close to ours, gutter rounded up to 16 to stay on-scale.
- **Rejected: Fluent 12-column everywhere.** Fine on desktop, meaningless at 360pt; adopted only at expanded width.
- **Rejected: HIG size classes as the sole model.** Compact/regular is the right *behavior* (layout by available space, not device) but gives no numeric breakpoints for a cross-platform RN codebase. We use Material numbers, HIG behavior: same functionality at every size, only amount visible changes.

### 2.3 Typography: HIG scale, named tokens

**Adopted:** Apple HIG iOS text styles verbatim (primary reference; also the most legible mobile ramp — Material body 14 and Carbon/Atlassian/Ant 14 default are desktop-density compromises, rejected as primary body size). System font (SF Pro / Roboto) until a brand face is chosen; any custom face must implement Dynamic Type + Bold Text (HIG).

| Token | Size/leading | Weight | Use |
|---|---|---|---|
| `type-display` | 34/41 | Bold | THUNK wordmark moments, tier-up, tournament win |
| `type-title-1` | 28/34 | Bold | screen titles (Tavern, Wardrobe) |
| `type-title-2` | 22/28 | Bold | section headers, bracket rounds |
| `type-title-3` | 20/25 | Semibold | card titles, character names |
| `type-headline` | 17/22 | Semibold | list row titles, button labels |
| `type-body` | 17/22 | Regular | primary reading text |
| `type-callout` | 16/21 | Regular | secondary reading, shop descriptions |
| `type-subhead` | 15/20 | Regular | metadata, timestamps |
| `type-footnote` | 13/18 | Regular | captions under cards, wear state |
| `type-caption` | 12/16 | Regular | badges, fine print |
| `type-caption-2` | 11/13 | Regular | absolute floor — legal only, never gameplay |

Rules: minimum 11pt anywhere (HIG); nothing gameplay-critical below `type-footnote`. Weights Regular/Medium/Semibold/Bold only — no Light/Thin (HIG). Rating numbers, scores, prices, and timers use tabular figures (Ant). Sentence case; all-caps only for the wordmark and tier names (Fluent). Line length 40–60 characters for reading text (Material); Atlassian's 60–80 is desktop measure, rejected for phone.

### 2.4 Touch targets: 48pt floor

**Adopted:** minimum **48×48pt** for every interactive element (Material 48dp + Fluent Android 48; exceeds HIG 44 default, satisfying both platforms with one number). Visual glyph may be 24pt inside the target. Separation between targets ≥ `space-3` (12pt, HIG bezeled-control padding).
- **Rejected:** Atlassian 24px and Ant 32/40 control heights — desktop pointer floors, unsafe for thumbs mid-ritual. HIG's 28pt absolute minimum is an exception path we do not take.


---

## 3. Accessibility — HIG wins, no exceptions

These override every other system and every aesthetic preference, including the tavern palette.

- **Safe areas:** interactive/critical content inside system safe areas; backgrounds and lane artwork extend edge-to-edge under bars (HIG). Never hardcode status-bar/home-indicator heights — use safe-area insets (Material bar/safety rulers are the same idea).
- **Dynamic Type / text scaling:** support at least 200% enlargement (HIG). In RN: `allowFontScaling` on, no fixed-height text containers. At large sizes: stack horizontal pairs vertically, grow row heights, reduce grid columns (4→2→1), minimize truncation, keep hierarchy and reading order stable, scale meaningful icons with text. Prioritize: score/rating/instructions grow; transient damage-style numbers and tab labels may cap.
- **Contrast:** body text ≥4.5:1; large text (≥18pt, or bold any size) and icons/graphics ≥3:1; grouped control containers ≥3:1 vs background (HIG + Material + Carbon + Fluent all agree). Check every tavern-palette pairing in both dim and bright ambient assumptions; provide a higher-contrast variant under Increase Contrast. Never convey state by color alone — wear state, tier, and win/loss always pair color with icon, label, or shape.
- **Reduce Motion:** when on, replace zoom/scale/z-depth transitions with fades, tighten springs (less bounce), no peripheral/parallax motion, no blur transitions (HIG). Motherlode weather must have a reduced form: gentle light change + haptic, no shake, no flash. Support Dim Flashing Lights; nothing strobes, ever (Atlassian: never flash/oscillate).
- **VoiceOver / TalkBack:** every interactive and meaningful element gets an accessibility label; decorative artwork is excluded. Labels short, no control-type in the label ("Throw axe", not "Throw axe button" — trait announces type); state/value via traits/value, updated as state changes (HIG). Unique screen titles, accurate headings, reading order = visual order. The throw itself needs a non-gesture alternative (HIG: simple gestures for frequent actions, always offer an alternative) — e.g. a labeled "Throw" button path alongside gyro/swipe, with power/aim adjustable by accessible controls.
- **Haptics:** system meanings only — impact = physical metaphor (axe hits board), selection = value changing (axe/glove choice), notification = outcome (tier up, tournament result). One pattern = one meaning, never reuse failure for success; harmonize with animation/sound; short haptics for discrete events, sustained only for gameplay flow (windup tension); **optional/mutable in settings, game fully playable without them** (HIG). Don't double up where system controls already play haptics.
- **Audio cues** always paired with visual + haptic equivalents (HIG) — the thunk must be seeable and feelable, not only hearable.
- **Time pressure:** minimize auto-dismissing/time-boxed UI (HIG). Flurry's 60-second clock is gameplay, exempt; menus, sheets, and toasts never race the player.

## 4. Responsive layout

Model: Material window size classes (width) + HIG behavior (layout by space, not device; identical functionality at every size).

| Class | Width | Margin | Grid | Layout |
|---|---|---|---|---|
| Compact | <600 | 16 (`space-4`) | 4 col, gutter 16 | single pane; bottom tab bar; bottom sheets |
| Medium | 600–839 | 24 (`space-6`) | 8 col, gutter 24 | single pane or 50/50 two-pane (wardrobe list + detail); nav rail optional |
| Expanded | 840+ | 24 (`space-6`) | 12 col, gutter 24 | two panes (fixed pane 360); sidebar replaces tab bar |

- Phone portrait is the design target (compact). Large phones and foldables land in medium; tablet landscape in expanded. Landscape phone (width ≥840, height compact): lane goes full-bleed, chrome collapses to edges, HUD respects safe areas on both sides.
- Content max width: reading text capped by 40–60 char measure; card grids cap at expanded grid, centered. (Atlassian fixed-wide 1296 / fixed-narrow 864 are desktop caps — rejected as numbers, adopted as principle.)
- Rotation/resize/fold must transition without state loss (Material) and without distorting lane artwork aspect (HIG).
- Height classes (Material: <480 / 480–899 / 900+) only gate HUD density in landscape; otherwise layouts scroll.

## 5. Color, elevation, shape

### 5.1 Color tokens (semantic, role-paired)

Adopt Material's role-pair discipline (primary/on-primary, surface/on-surface; containers are fills, never text colors) with Carbon's layering (dark themes get lighter per layer, never darker than background). Tavern palette is a *seed*, tokens are roles:

| Token | Role |
|---|---|
| `color-bg` | deepest tavern dark (near-black brown) |
| `color-surface` | card/lane-surround surface, one step lighter |
| `color-surface-raised` | sheets, menus, raised cards |
| `color-on-bg` / `color-on-surface` | primary text on above (≥4.5:1 verified pairs) |
| `color-on-surface-muted` | secondary text (still ≥4.5:1 for body sizes) |
| `color-accent` | ember amber — primary actions, bullseye |
| `color-on-accent` | text/icons on accent (≥4.5:1) |
| `color-accent-container` | tinted fill for selected states |
| `color-outline` | important boundaries (≥3:1) |
| `color-outline-variant` | decorative dividers only |
| `color-success` / `color-warning` / `color-danger` | always paired with icon+label |
| `color-tier-bronze/silver/gold/...` | tier identity; never sole carrier of meaning |

Dark-first (tavern at night is the brand), but every token pair must pass contrast in the shipped theme, and a light theme must remain possible by token swap alone (Carbon theme model). Dynamic color (Material) rejected: the tavern look is identity, not wallpaper-derived.

### 5.2 Elevation

Four levels (Atlassian sunken/default/raised/overlay, mapped to Material resting levels 0–3; Fluent shadow geometry as implementation):

| Token | Level | Use |
|---|---|---|
| `elev-0` | flat | lane, lists, filled cards (border or tonal step instead) |
| `elev-1` | raised | cards, chips, bottom sheet |
| `elev-2` | floating | nav bar, menus, toasts |
| `elev-3` | overlay | dialogs, tournament celebration |

Depth primarily via tonal surface step (Material/Carbon), shadow secondary: key+ambient pair, y-offset = ½ blur (Fluent). Resting UI never above `elev-3`; Material +4/+5 (hover/drag) adopted only for dragged wardrobe items. Don't use raised just to group — border/whitespace first (Atlassian).

### 5.3 Shape / radius

One radius scale (Material/Atlassian/Ant converge; Fluent's 2/4 default rejected as too sharp for a warm tavern game):

| Token | Value | Use |
|---|---|---|
| `radius-1` | 4 | badges, small chips |
| `radius-2` | 8 | buttons, inputs, list rows |
| `radius-3` | 12 | cards, sheets (top corners), menus |
| `radius-4` | 16 | dialogs, hero cards, character cards |
| `radius-5` | 24 | large ritual surfaces (tier-up card) |
| `radius-full` | 999 | pills, avatars, glove/axe selector orbs |

Nested rule: inner radius = outer radius − padding (Material). No radius on edges that touch the screen edge (Fluent). Focus ring 2pt offset, radius = element radius + 2 (Atlassian).

## 6. Motion

Durations (Carbon/Atlassian/Ant/Material consensus, simplified to four tokens):

| Token | Duration | Use |
|---|---|---|
| `motion-fast` | 100ms | press feedback, toggles, selection |
| `motion-base` | 200ms | sheets in, card expand, tab change |
| `motion-slow` | 300ms | screen transitions, bracket advance |
| `motion-ritual` | 450ms | tier-up, motherlode weather, tournament win |

Easing: enter = ease-out `cubic-bezier(0.05, 0.7, 0.1, 1)` (Material emphasized-decelerate); exit = ease-in `cubic-bezier(0.3, 0, 0.8, 0.15)` (emphasized-accelerate), exits 50–100ms shorter than entrances (Atlassian); in-place transform = standard `cubic-bezier(0.2, 0, 0, 1)`. Springs for the throw and axe flight (physics, not UI tokens) with Reduce Motion tightening (§3). Rules: 1–2 properties per animation, transform/opacity only, one focal animation at a time, stagger groups with short offsets and never stagger large groups (Fluent/Atlassian). Carbon's productive/expressive split adopted as language: UI motion is *productive* (subtle, fast), ritual moments are *expressive* (visible, savored) — and expressive is rationed. Fluent publishes no numeric motion tokens; none are attributed to it.


---

## 7. Components

All padding/gaps from §2.1 tokens; all targets ≥48pt; all text from §2.3.

- **Buttons.** Primary: height 52 (`space-9`+4 visual, target ≥48), padding-x `space-6`, radius-2, `type-headline`, accent fill. Secondary: outline 1pt `color-outline`, same metrics. Tertiary/text: padding-x `space-3`, still 48 target. One primary action per screen (Atlassian/Material hierarchy); destructive actions never primary-styled. Press feedback `motion-fast` + selection haptic.
- **Cards.** Padding `space-4`, radius-3, `elev-1` or border+`elev-0`; title `type-title-3`, body `type-callout`, metadata `type-footnote`. Card grids: 2 columns compact (each spanning 2 of 4 grid cols), gutter `space-4`; 1 column at accessibility text sizes.
- **Lists.** Row min height 56 (48 target + breathing), padding-x `space-4`, title `type-headline`, subtitle `type-subhead`, leading visual 40, gap `space-3`. Separators `color-outline-variant` inset to text edge. Swipe actions always paired with a visible/button alternative (HIG).
- **Sheets/modals.** Bottom sheet default on compact (Material) with HIG detents: medium ≈50% for progressive disclosure, large for full task; grabber present; swipe-to-dismiss; one sheet at a time; Cancel leading / Done trailing, never Cancel+Done+Back (HIG). Complex flows (purchase, account) go full-screen modal. Dialogs only for irreversible confirmation; radius-4, padding `space-6`, `elev-3`.
- **Navigation.** Bottom tab bar, top-level sections only, never actions (HIG); ≤5 tabs with labels, single words (Lane, Tavern, Wardrobe, Tiers, More→avoid: use Settings); preserve each section's state; badges only for critical info (tournament starting). Expanded width: sidebar/rail replaces tab bar, same destinations (Material/HIG).
- **Toasts/flags.** Bottom, above tab bar + `space-4`; radius-2, padding `space-3`/`space-4`, `type-callout`; auto-dismiss ≥4s, pause on interaction, never carry the only copy of important info (HIG time-pressure rule). One at a time.
- **Empty states.** Centered, `space-9` padding, illustration/icon 64, `type-title-3` headline, `type-body` explanation, one primary action. Explain unavailability instead of hiding/disabling (HIG tabs rule, generalized).
- **Chips/badges.** Height 32 visual inside 48 target when tappable; padding-x `space-3`; radius-full; `type-caption` semibold; tier chips pair color + name + icon.
- **Inputs.** Height 52, padding-x `space-4`, radius-2, label `type-footnote` above (never placeholder-only), error = icon + text + danger color (never color alone).
- **Progress/rating.** Rating numeral `type-display` tabular; tier progress bar height 8, radius-full, track `color-outline-variant`, fill tier color + label of next tier and reps/accuracy remaining in text.

## 8. THUNK surfaces — spec applied

- **First throw / onboarding.** No account wall (brief). First screen is the lane; one primary action ("Throw") ≥52 tall in thumb zone, safe-area inset. Character choice (male/female → 3 archetypes) as 2-then-3 large cards (≥120 tall, 2-col grid), each with gloves/axe visual + name `type-title-3` + one-line soul `type-footnote`. Skippable; throw first, identity after is the preferred sequence if testing shows friction. All copy `type-body` minimum.
- **Lane / throw screen.** Deliberate departure (§9): full-bleed immersive scene, minimal chrome. Still binding: safe areas for HUD, 48pt targets for pause/settings/axe-switch, score `type-title-2` tabular with ≥3:1 contrast over scene (scrim if needed), breath indicator paired visual+haptic, accessible Throw alternative (§3). Axe picker: horizontal orbs radius-full, 56 diameter, gap `space-3`, weight conveyed by label + haptic, never color alone.
- **Wardrobe (gloves/accessories).** Card grid 2-col compact; each card: item visual, name, wear state as icon + text ("Well-worn · 1,240 throws") `type-footnote`, mend/retire actions as secondary buttons. Wear is biography — copy celebrates, never shames; no accuracy penalty messaging because there is none. Retired items: trophy wall list, `elev-0`, dates in `type-subhead`.
- **Tier ladder.** Vertical list, current tier `elev-1` + accent outline; each row tier chip + name + accuracy/reps progress (§7). No demotion — copy and iconography must never imply loss. Rating numeral prominent, tabular.
- **Weekly tournament bracket.** Compact: round-by-round list (not a shrunken desktop bracket); expanded: true bracket on 12-col grid. Match rows 56 min, winner = icon + bold + label (not color alone). Cinderella promotion moment: `motion-ritual`, `type-display`, notification haptic, reduced-motion fade variant.
- **Tavern / community.** List of regulars/clubs, avatar 40 radius-full, presence = dot + text label. Pairing invitation as sheet (medium detent), accept primary / decline tertiary, no countdown pressure.
- **Shop / premium axes.** Quiet corner (brief): reachable, never interrupting. Product cards as §7; price `type-headline` tabular; $0.99 axes and any deeper purchase use platform payment sheets; zero crypto vocabulary anywhere in UI copy. No nagging badges, no countdown timers, no fake scarcity — taste as protected no's, enforced as spec.
- **Settings.** Standard list (§7): haptics toggle, motion toggle (in addition to system Reduce Motion), sound, accessibility shortcuts, account. Every toggle row 56 min with label + description.

## 9. Deliberate departures from productivity systems

THUNK is a ritual game, not a SaaS dashboard. Departures are named, bounded, and never touch §3:

1. **Immersive lane vs grid.** The throw screen ignores the column grid; the scene is the layout. HUD elements still obey spacing tokens, safe areas, targets, contrast.
2. **Expressive motion ration.** Carbon/Atlassian keep motion subtle; THUNK spends `motion-ritual` on tier-ups, motherlode weather, tournament wins. UI chrome stays productive.
3. **Dark-first tavern palette** vs Carbon neutral-gray/Fluent light defaults. Contrast floors unchanged.
4. **Warm radius scale** (buttons 8, cards 12) vs Fluent/Carbon sharpness (2/4). Consistency within THUNK matters more than matching enterprise sharpness.
5. **No density modes.** Material density steps (−4dp) rejected: one comfortable density; accessibility scaling is the only density change.
6. **Game feel over component purity.** Axe flight, board thunk, glove creak are physics/springs, not tokenized UI motion — but their haptic/visual/audio pairing follows §3.

## 10. Tokens in code (React Native / TypeScript)

```ts
export const space = { 0:0, 1:4, 2:8, 3:12, 4:16, 5:20, 6:24, 7:32, 8:40, 9:48, 10:64, 11:80 } as const;
export const radius = { 1:4, 2:8, 3:12, 4:16, 5:24, full:999 } as const;
export const type = {
  display:  { fontSize:34, lineHeight:41, fontWeight:'700' },
  title1:   { fontSize:28, lineHeight:34, fontWeight:'700' },
  title2:   { fontSize:22, lineHeight:28, fontWeight:'700' },
  title3:   { fontSize:20, lineHeight:25, fontWeight:'600' },
  headline: { fontSize:17, lineHeight:22, fontWeight:'600' },
  body:     { fontSize:17, lineHeight:22, fontWeight:'400' },
  callout:  { fontSize:16, lineHeight:21, fontWeight:'400' },
  subhead:  { fontSize:15, lineHeight:20, fontWeight:'400' },
  footnote: { fontSize:13, lineHeight:18, fontWeight:'400' },
  caption:  { fontSize:12, lineHeight:16, fontWeight:'400' },
  caption2: { fontSize:11, lineHeight:13, fontWeight:'400' },
} as const;
export const motion = { fast:100, base:200, slow:300, ritual:450 } as const;
export const target = { min:48, primaryHeight:52, rowMin:56 } as const;
export const breakpoint = { compact:0, medium:600, expanded:840 } as const;
```

Lint rule for build time: no raw numeric padding/margin/radius/fontSize in components — tokens only. A raw number in a style is a spec violation until justified in review.

## 11. Consistency audit checklist (apply at build time)

No interface exists yet; this checklist is how the finished interface gets reviewed, screen by screen and component by component. A screen passes only when every box checks.

**Spacing & grid**
- [ ] Every padding/margin/gap is a `space-*` token; no 2/6/10/14/18 values anywhere.
- [ ] Screen margin 16 compact / 24 medium+; gutter 16/24; content aligns to 4/8/12-col grid (lane HUD exempt per §9, tokens still apply).
- [ ] Proximity reads correctly: related closer than unrelated, at a glance.

**Typography**
- [ ] Every text style is a `type-*` token; nothing below 11; gameplay-critical nothing below footnote.
- [ ] At 200% text scaling: no truncation of critical text, rows grow, pairs stack, order preserved.
- [ ] Numbers tabular where they align or tick (rating, score, price, timer).

**Targets & navigation**
- [ ] Every interactive element ≥48×48 with ≥12 separation; primary actions in thumb zone.
- [ ] Tab bar = sections only, ≤5, labeled; state preserved per section; badges critical-only.
- [ ] Every gesture has a button alternative; every swipe action has a visible path.

**Accessibility (HIG gate — fail = ship-blocker)**
- [ ] Contrast verified per token pair: 4.5:1 body, 3:1 large/bold/icons/containers; checked over scene artwork with scrims.
- [ ] VoiceOver/TalkBack pass: labels on all meaningful elements, decorative excluded, order = visual order, state announced.
- [ ] Reduce Motion pass: fades replace zoom/scale/parallax; motherlode weather reduced form works; nothing flashes.
- [ ] Haptics: one pattern = one meaning; mutable; game playable with haptics + sound off.
- [ ] Safe areas respected in portrait, landscape, and on notched/Dynamic Island devices.

**Color, elevation, shape**
- [ ] Semantic color tokens only; role pairs unmixed; state never color-alone.
- [ ] Elevation ≤ `elev-3` at rest; depth via tonal step first.
- [ ] Radius tokens only; nested radius = outer − padding; no radius on screen-edge-touching corners.

**Motion**
- [ ] Durations from `motion-*`; exits shorter than entrances; one focal animation; expressive motion only at ritual moments.

**THUNK taste gate**
- [ ] Zero crypto vocabulary in UI copy. No account wall before first throws. Shop quiet, no nagging, no fake scarcity. Wear/tier copy celebrates biography, never threatens loss. Solo-complete: every screen works with zero other players online.

## 12. Rejected rules, by system (summary)

- **Apple HIG:** nothing rejected on usability/accessibility. Its silence on spacing/grid is filled by consensus of the others; 28pt target floor not taken (48 adopted); size-class-only responsive model supplemented with numeric breakpoints.
- **Material 3:** dynamic color rejected (brand identity); density steps rejected; 14pt body rejected as primary (HIG 17 adopted); expanded pane widths adopted only as guidance.
- **Fluent 2:** 2/6/10 spacing exceptions rejected as layout values; sharp 2/4 radius default rejected for warmth; web 14px body rejected; no numeric motion tokens exist to adopt.
- **IBM Carbon:** 16-column grid and 32pt gutter rejected for phone; productive 14px base rejected (expressive spirit adopted); 96/160 spacing rejected; gray-neutral palette rejected as brand, layering model adopted.
- **Atlassian:** 24px touch floor rejected outright for mobile; 2-column mobile grid rejected as too coarse; 14px body default rejected; elevation model adopted, exact shadows unverified and not cited.
- **Ant Design:** 24-column grid rejected for phone-first; 32/40 control heights rejected; 14px base rejected; desktop canvas assumptions rejected; tabular numbers, radius ladder, and proximity principle adopted.

*Attribution note: every adopted number above traces to the official pages listed at top; items the research could not verify on official text (Fluent motion values, Atlassian shadow values, Ant heading scale, HIG numeric margins) are flagged in-line and never cited as spec.*
