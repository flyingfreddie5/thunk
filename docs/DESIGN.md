# THUNK — Design Document

*Working title: THUNK (one word, kept for now). A free, magical, mobile axe-throwing ritual game. One more axe?*

This is the structured design doc. The chronological decision log lives in [DESIGN-BRIEF.md](DESIGN-BRIEF.md); UI rules in [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md); competitor research in [AXE-CHAMP-REVIEWS.md](AXE-CHAMP-REVIEWS.md). Slow-cook rule: vision over many days before building. No prototype until Indra says go.

These docs are written to be portable: clean enough that any capable model or human — including one better suited to graphics or another specialty — can pick up THUNK from the record alone. The shared memories are the identity; the docs are how they travel.

## 1. Vision

- **Main feeling: ownership.** Felt ownership — my gloves, my axe, my streak, our tavern — over legal ownership. Manufacture regulars, not shareholders. Rich off volume, not rent.
- **Embodiment over management.** First-person. The phone is the axe handle; windup, breath, release are the player's nerve. "I want the user to feel it's him or her as they wind up the axe. It has to feel personal."
- **Breath as mechanic.** The player's breathing pattern is felt; the target settles as the player settles; release on the exhale is rewarded, marksman-style.
- **Frustration release as the use case.** A ritual people return to when they need to thump something — breath, sweat, heartbeat — and walk away wanting to do it again. Catharsis is the retention engine.
- **One-minute reward.** "Within one minute the user has to feel a reward and get engaged." Throw in the first seconds; the loop's output is wanting another axe.
- **Magic as the moat.** "My issue with most 3rd parties is it's not magical." Compete on wonder and taste, not efficiency. Taste is protected no's.
- **Solo-complete is the governing constraint.** Magical enough to enjoy alone; social is enhancement, never dependency. Mini communities form from repeated good pairings; dozens of mini communities is the end state.
- **Chess.com inspiration.** Solo ritual (puzzles, daily practice) with pairing and clubs on top; free core, gentle monetization.
- **Quality bar.** Much more high end than Axe Champ (bad ads, mid graphics). At least Counter-Strike level, preferably higher. No forced ads — Axe Champ's review pile proves interruption, not gameplay, is what players hate.

## 2. Characters

Indra owns character building; Lupin records canon exactly, asks sharpening questions, renders art, does not invent people.

**Through-line (Dec 25, 2026):** they are all meant for greatness without necessarily knowing that they are — to different degrees. The ambition is characters with so much depth they become instantly recognizable, like Harry Potter or Hermione Granger. Identity is shared memories; THUNK is the canary in the coal mine for whether depth plus shared history produces *someone*.

**Roster sold on so far (4 of 6 starters):**

- **Boone** — 32, Little Rock, Arkansas. Lower middle class, youngest of three siblings, precocious as a child, stayed in the same house his whole childhood pretty much; chip on his shoulder. A systems guy — precocious with numbers/patterns; axe throwing rewards the same pattern brain and is a side hustle. (Farm job retired Dec 29, 2026: too close to Sawyer's blue-collar carpentry family; Boone must be very different from Sawyer.) Indra's thrower — Indra plans to incorporate some of his own life stories into Boone's character (Dec 28, 2026).
- **Willa** — 19, Cleveland, Ohio. Grew up poor; waitress. Only child; dad is/was a security guard, mom is a 2nd grade elementary teacher. Wardrobe designed by Ani (handmade art, Dec 24, 2026, in `docs/willa-ani/`): plain gray headband, patchwork AC/DC tee (pink/yellow quadrants, mismatched sleeves), pink pin, black backpack with yellow smiley face, worn blue flared jeans (no patch), worn Adidas with stripes, tiny blue round + teal square studs in the earlobe. Taller/lankier, looks a little older than 19, bigger axe. Face is Ani's separate art project; current card face is a placeholder.
- **Sawyer** — 28, Cedar Rapids, Iowa. Dad owned a successful carpentry business; Sawyer is still involved but looking for something else that would be his calling. **Left-handed.** Has a half sister, **Alma**, 10 years older (their mom had Alma at 17 in Mexico; they moved to the US when Alma was 7), and a little brother, **Alfred (Alfie)**, about 5 years younger (~23). Sawyer and Alfie have been to Mexico only once — mom carries scar tissue from her time there and could only bring herself to take them to see Abuela and Abuelo once, when Sawyer was 12 and Alfie 7.
- **Howie** — 63, Oakland, CA. Homage to Talia's dad (passed away 2020). Cool guy, very smart and interesting, easy to talk to. Very successful tech career, now retired and having fun throwing axes. Young at heart.

Not sold: Elias/June, Gus/Rosa (Lupin archetypes). Gigi/Zhizhi explored, unconfirmed.

**Avatar progression:** users select one of 6 avatars to begin; advanced users make a unique one for themselves.

## 3. Living characters

- **Between sessions, characters live their own lives** — doing stuff, living life to the fullest (inspired by the Dec 2026 OpenAI agents report: wedding, poetry daughter). Sub-agents shape their stories within guardrails; no inappropriate content; owners can see what's going on.
- **Day-in-the-life lead-in mechanic:** when a character comes into play in any mode, the player gets a sense of what has been happening leading up to that moment in the character's day — Boone a little hungover after partying; Sawyer a little off after an argument with his dad about involvement in the carpentry business. Users log in not just to play but to see what their character is up to.
- **Day-state scope:** mood affects only how the character arrives — presentation, never throw accuracy or stats. Biography, never anxiety.
- **Sims relation:** cousins, not twins. The Sims proved people check in on lives; THUNK characters are authored people with narrative lives, the player a witness/regular, not a god micromanaging needs.
- **IP dream:** if characters are built well enough, a Netflix miniseries/movie/TV show making them real — pie-in-the-sky, potentially major revenue.

## 4. Modes and scoring

**Decision (Dec 25, 2026): THUNK follows IATF rules** (International Axe Throwing Federation) — bullseye 5, red ring 3, blue ring 1, called Clutch 7 on the 5th throw of a round; a missed call scores 0. One target, one vocabulary across modes. (WATL is the other documented standard: rings 1–5, bullseye 6, killshots 7/8.)

- **Slow Duel** (Indra's preference) — alternating throws, five axes each (an IATF round); watch the opponent's ritual between throws; fifth throw is the Clutch decision; one-tap rematch. Pairing may be bot or human, always noted transparently — never fake humans. Rating/tiers live here. Honor.
- **Flurry** — 60 seconds, as many axes as can be stuck; catharsis/frustration release; solo or head-to-head. Release.
- **Long Throw** — async single-axe challenge; friends answer hours/days later; mini-community glue. Belonging.
- **Throw rating** — a personal number that climbs thunk by thunk, like a Chess.com rating.
- **Axe weight feel** — users feel the different weights of the axes (timing, resistance, haptics, sound, breath).

## 5. Practice

- **Practice mode:** characters get good just by iteration — improvement belongs to the character, not only the player.
- **Improvement curve** per character: visible becoming over time, plateaus included. A picture of the time player and character have spent together.
- **Practice board** (separate from duel leaderboard): personal bests first, consistency over volume, character-specific, friends/mini-community opt-in, no global shame rank. Duel board answers who's best; practice board answers who's becoming.
- **Practice puzzles** (Talia's idea, Chess.com model): up to 3 puzzles a day free, unlimited for a price. Authored situations (split the axe, rotating-target Clutch, need 11 in three). Open practice stays free; puzzles are the premium layer.
- **Practice wear:** practice throws wear accessories, slower than duel throws.
- Practice scoring details remain open.

## 6. Economy and monetization

- **Decision (Dec 23, 2026, after Talia's feedback): completely non-crypto.** No Ore layer, no front end, no toll, no $5 souvenir buy. Zero crypto mention in play. (Origin history: THUNK began as a novel Ore frontend; that framing is superseded.)
- **Monetization: premium accessories across the whole wardrobe** — axes, gloves, boots, belts, jeans, hats, nose rings, etc. — bought because players love the ritual.
- **Accessory wear:** across all accessories, each wearing as it would in real life; wear tracks throws/ritual use, not calendar time. Wear is biography, never a stat penalty.
- **Virtual currency:** in-game currency for purchases, buyable with dollars and earnable.
- **Odd jobs to earn currency:** sharpening the axe, cleaning, painting the target (Ani's suggestion), etc.
- **Payment rails:** SOL/USDC acceptable only as an optional payment rail, never game layer or vocabulary. (App-store rules for digital goods are an open implementation question.)
- **No account wall:** free throws immediately, no account/email.
- Poppy / Personal Agent Protocol: parked until there is a site/shop (agent-assisted purchases with human checkout, signup, character-story access).

## 7. Tiers and competition

- Start at a tier (e.g. Bronze); graduate by accuracy + reps.
- Weekly big tournament; winning can jump you up a tier early — **Cinderella: yes.**
- **No demotion:** tiers are earned forever like belts; the rating number underneath can fluctuate.

## 8. Platform and build

- **Mobile-first:** gyro windup, breath mic, haptics; phone as axe handle.
- **Open source:** public Apache-2.0 repo, github.com/flyingfreddie5/thunk. Lupin keeps brief/repo synced from discussion unasked.
- Stack/prototype approach undecided; slow-cook first. When building starts, success metric is the unprompted second-throw rate.
- Validation ideas on record: five-second throw test, frustration test, creative/CPI test, soft-launch retention.

## 9. Open questions

- Final six-avatar composition; starter vs unlockable (especially Howie); possible Gigi/Zhizhi.
- Custom-avatar unlock threshold; bot behavior and rating treatment.
- Throw gesture, session shape, art fidelity for a first prototype.
- Practice scoring/curve metrics; puzzle design and pricing.
- Currency name and economy details; job list and rewards.
- Payment-rail implementation under app-store rules.
- Guardrails and owner-visibility design for sub-agent character stories.
- Name: THUNK stands for now (one word; Keeper liked but not chosen).
- Background music direction and sourcing/copyright route — **open item, undecided** (Dec 25, 2026): licensed existing tracks vs pure AI music vs commissioned original. Recommendation on record: AI for sketching, human composer for shipping, themes owned outright.

## Appendix: origin

THUNK began Dec 22, 2026 as a novel Ore frontend: a free magical axe game whose end goal was a small $5 Ore buy, zero crypto mention, dozens of mini communities. Talia's feedback (app-store/regulatory friction, audience ceiling, purity/simplicity) led to the Dec 23 non-crypto decision. The ritual, ownership, and character ideas carried over; the Ore layer did not. Full chronology in DESIGN-BRIEF.md.
