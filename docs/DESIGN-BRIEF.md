# Ore Axe Game — Design Brief (Indra, Dec 22, 2026)

Captured from Indra's own words during a late-night riff in Louisville, the night before his birthday. This is the spec to judge any prototype against.

## The brief, in his words

- "I want the user to feel it's him or her as they wind up the axe."
- "It has to feel personal."
- "Within one minute the user has to feel a reward and get engaged."
- "I'd even want the user's breathing pattern to be felt."
- "I would call it a success if I can drive even a small $5 Ore buy from every user."
- "My issue with most 3rd parties is it's not magical."
- "I'd rather have a user come in, get their frustration out by thumping an axe close to a target, feeling their breath, sweat and heartbeat, and walk away with a desire to come do it again when they are feeling like getting their frustration out, eventually making a $5 Ore purchase just because they enjoyed the ritual."
- "I think it's important that users get to try a few free throws without having to create an account or hand over their email etc"
- "Even that I'd want a subtle stablecoin/spl token buy option - unassuming, mostly absent only appears when user wants to own a piece of ore"
- "Ofc i would want them to be able to buy with Apple Pay or whatever too"
- "I was thinking a hidden magical thing could be (this would have to surprise the user) where once a month they suddenly get dropped staking rewards from any purchases they have made haha"
- "Main feeling I want to evoke is one of ownership"

## What this means as design

- **Embodiment over management.** First-person, no avatar. The phone is the axe handle; swipe velocity is power, path is aim, release is the player's nerve. Skill chooses the tile, chance crowns it.
- **Breath as mechanic.** Mic/gyro/haptics feel the player's breathing; the target settles as the player settles; release on the exhale is rewarded, marksman-style. The game learns the player's rhythm.
- **Frustration release as the use case.** The game is a ritual people return to when they need to thump something, not a finance dashboard. Catharsis is the retention engine.
- **One-minute reward loop.** Throw in the first seconds, suspense as other axes land, resolution at the round's end. Layered rewards: the thunk, personal bests, streaks, always-accumulating in-game currency; real Ore only at the top layer.
- **Free first, $5 souvenir buy.** Success = a small $5 Ore purchase because the ritual was enjoyed, not staking. Dodges gambling-license problems; token as merchandise.
- **Magic as the moat.** The fee structure taxes every frontend equally; nobody can copy a feeling. Compete on wonder, not efficiency.
- **Zero mention of crypto.** Indra (Dec 22): "I want the games to have absolutely zero mention of crypto at all because unfortunately it's like kruptonite." The games are games; Ore is the souvenir underneath, never the pitch. No wallet talk, no token talk in the play experience.
- **A family, not one title.** Indra is open to a variety of games/frontends, all with the same goal: users enjoy a free game and buy and hold $5 worth of Ore. Each game is a different ritual/emotional state (axe = frustration release); shared Ore layer underneath.
- **Ownership is the main feeling.** Felt ownership (my tavern, my target, my streak, my piece of Ore), not merely legal token ownership. Every other choice serves this.
- **No account wall.** A few free throws immediately, no account, no email. Remember the player locally first; identity only when they choose the $5 moment.
- **Quiet buy corner.** The buy option is subtle, unassuming, mostly absent, and appears only at the user's initiative. Stablecoin/SPL and Apple Pay rails; zero crypto vocabulary on the surface.
- **Hidden magical thing.** A surprise, roughly monthly drop of staking rewards from purchases made — unannounced generosity, not an advertised yield.

## Context

- Ecosystem catalog: ecosystem-catalog-dec22.md (analytics crowded/free; autominers charge atop Regolith's 1%; gaps: agent-native, distribution, onboarding, trust, narrative).
- Market research: axe-game-market-research-dec22.md (1M downloads plausible with publisher UA; 1M sustained staking users no precedent; free-first + optional staking is the version with legs; regulation is killer #1 for staking).
- Ore games already exist: PANDOR (RTS, packs mine via RubyPool) and GALI (pixel island, hackathon beta) — both management/world games; neither is embodiment.
- Starter base for anything built: regolith-labs/ore-starter-app (Rust/Dioxus, Apache-2.0); improvements go back upstream as PRs. Indra loves open source.
- Agent-vs-agent mining arena is the other idea Indra liked tonight; the axe game is the one with his heart in it.

## Additions from later Dec 22 riffing

- **Gloves.** Time to put gloves on before picking up the axe — preparation as ritual, threshold moment, personalization that accumulates history (worn-in pair, earned styles). Must stay fast/tactile (leather creak, haptic tug), optional for first-timers, chosen by regulars.
- **The throw loop.** Pick up an axe from a few choices, look at it wistfully, walk up to the mound, deep breath, wind up, let it rip. On hit: phone vibration + visual indicator + points added to tally. Output of the loop is wanting another axe. ~4–5 tosses per Ore round (a little over a minute), each cycle ~12–15 seconds.
- **Motherlode weather.** At the exact time the motherlode hits on Ore mainnet, throwers feel it in the game world: lights dip, board glows, haptic rumble, dust from rafters. Never explained in crypto vocabulary. Shared awe as social glue.
- **Personal motherlode.** Tuned to throwing devotion: many axes over a week earns a motherlode-style reward moment. Guaranteed eventual payoff for presence, delivered as surprise. Devotion, not luck or stake size.
- **Social, sequenced.** Solo ritual first; after a few axes, get paired with another thrower. Pairing as invitation, opt-in, similar skill/pace, stakes social only. Mini communities form from repeated good pairings. If the game is magical enough, there will be enough users to pair.
- **Solo-complete is the governing constraint.** Magical enough to enjoy as a solo player; social is enhancement, never dependency. Protects against cold start and multiplayer death spirals.
- **Chess.com inspiration (Indra's).** Solo ritual (puzzles/daily practice) with pairing and clubs on top; free core, gentle monetization, rich off volume not rent; best room for an ancient ritual nobody owns.
- **Throw rating.** A personal rating number that climbs thunk by thunk, like Indra's Chess.com rating (1277 on Dec 22, 2026). Ownership with a number on it; the thing you'd mention unprompted.
- **Main feeling: ownership.** Felt ownership (my gloves, my axe, my streak, our tavern) over legal ownership. Manufacture regulars, not shareholders.
- **Validation plan.** (1) Five-second test: smallest playable throw, unprompted second-throw rate. (2) Frustration test: does anyone open it unprompted on a bad day within a week. (3) Creative/CPI test in cheap geos, kill if CPI > $0.50. (4) Soft-launch D1/D7 vs top-decile thresholds. Never ask people if they'd buy $5 of Ore in the abstract.
- **No account wall.** Free throws immediately, no account/email. Local memory of streaks/rhythm; identity only when user chooses the $5 moment.
- **Quiet buy corner.** Subtle stablecoin/SPL buy, unassuming, mostly absent, appears only at user's initiative. Apple Pay too. Tip jar, not pop-up. Zero crypto vocabulary on the surface.
- **Surprise staking drop.** Hidden magic: ~monthly, holders suddenly get dropped staking rewards from their purchases, unannounced. Generosity that can't be farmed; teaches holding by feeling.
- **Taste as protected no's.** No crypto talk, no account wall, no nagging buy button, no rent-seeking. Vision to be heard over many days before building anything (Indra's direction).
- **Avatar onboarding (exploratory, Dec 22 late):** Indra considering users pick male or female avatar, then 3 choices each. Open design questions: sequence vs first free throw, what the 3 choices represent (looks/archetypes/styles), and keeping throw first-person with avatar used for social presence/mirror/lane identity.

## Characters + name — first draft (Lupin, Dec 23, 2026, for Indra's reaction)

Name candidates: **One More Axe** (the loop's output as the title), **THUNK** (the sound is the reward), Thunk & Timber, The Daily Thunk, Hatchet Hour, Breath & Timber, The Mound. Lupin's lean: One More Axe or THUNK.

Three archetypes, mirrored male/female, no stats — identity, gloves, axe, breath rhythm, tavern presence:
1. **The Prospector** (Elias / June) — weathered, patient, gold-rush soul; worn tan gloves, nicked axe; slow deep breath; motherlode weather feels personal to them.
2. **The Tavern Regular** (Gus / Rosa) — warm, funny, community glue; fingerless gloves, polished axe; easy laugh between throws; pairing/club identity.
3. **The Trailhand** (Boone / Willa) — quiet strength, woods calm; dark work gloves, heavy axe; metronome breath; frustration-release soul.
- Indra's reaction (Dec 23, 2026): likes the names; **THUNK** is his pick of the game names, and **Boone** (the Trailhand) is who he'd throw as.
- Pricing rethink (Indra, Dec 23, 2026): rethinking the $5 souvenir a little — maybe premium axes cost ~$0.99. Open: ladder ($0.99 axe first, $5 Ore deeper) vs replacement.
- Axe weight feel (Indra, Dec 23, 2026): make the user feel the different weights of the axes.
- Competition design (Indra asked Dec 23, 2026): how two-player competition works in axe context — formats sketched in chat (alternating duel, 60-second flurry, async long throw), to be refined.
- Format lean (Indra, Dec 23, 2026): likes the slow duel more; sees people really liking the flurry too.
- Boone backstory (Indra, Dec 23, 2026): from Little Rock, Arkansas; 32 years old; grew up lower middle class with a chip on his shoulder.
- Boone job (Indra, Dec 23, 2026): works on a farm somewhere.
- Boone motivation (Indra, Dec 23, 2026): axe throwing is a bit of a side hustle for him.
- Accessory wear (Indra, Dec 23, 2026 evening): accessories such as gloves get "worn out" depending on usage, visibly showing wear and tear in game, pushing players to buy new gloves with in-game currency.
- Accessory wear scope (Indra, Dec 23, 2026 evening): across all accessories, each wearing as it would in real life — nose rings, boots, belts, jeans, hats, etc.
- Accessory wear clock (Indra agreed Dec 23, 2026 evening): wear tracks throws / ritual use, not calendar time — wear is earned by throwing.
- Tier ladder (Indra, Dec 23, 2026 evening): players start at a tier (e.g. Bronze) and graduate to next level based on combination of accuracy + reps; once a week a big tournament, winning it can move you up a level.
- Tier rules (Indra, Dec 23, 2026 evening): YES to Cinderella — winning weekly tournament can jump you up a tier ahead of accuracy+reps. NO demotion — tiers are earned forever like belts; rating number underneath can fluctuate.
- Open source (Indra, Dec 23, 2026 evening): create a GitHub page/repo for THUNK; all code open source. Local repo initialized ~/workspace/thunk (README + design brief + Boone card, first commit); awaiting Indra's GitHub account/repo to push to.
- Name status (Indra, Dec 23, 2026 evening): THUNK is current pick but still open to changing it. Indra sending GitHub account details.
- GitHub repo live (Dec 23, 2026 evening): https://github.com/flyingfreddie5/thunk — public, main branch, README + design brief + Boone card pushed. Indra GitHub: flyingfreddie5 (Madhatt3r). License TBD (his repos lean MIT, pickaxe Apache-2.0).
- Platform (Indra, Dec 23, 2026 evening): THUNK is really a mobile game (phone-first: gyro windup, breath mic, haptics). Stack discussion: Lupin lean TypeScript client (React Native/Expo production), Rust for backend/Ore layer; prototype approach TBD.
- Ore rethink (Indra, Dec 23, 2026 evening, exploratory not decided): thinking maybe best to make THUNK completely a non-crypto project.
- Ore rethink driver (Indra, Dec 23, 2026 evening): feedback from Talia; reasons are all of the above (app-store/regulatory friction, audience ceiling, purity/simplicity).
- DECISION (Indra, Dec 23, 2026 evening, after Talia feedback): THUNK is completely a non-crypto project. No Ore layer, no front end, no toll. Monetization: premium accessories across the whole wardrobe (axes, gloves, boots, belts, jeans, hats, nose rings, etc.), not just premium axes.
- Payment rails (Indra, Dec 23, 2026 evening): non-crypto game, but if people want to pay with something like SOL or USDC for accessories, that should be fine — crypto as optional payment rail only, never game layer/vocabulary.
- Virtual currency (Indra, Dec 23, 2026 evening, idea): in-game currency used to purchase accessories etc.; users can buy said currency with dollars (and presumably earn it through ritual play).
- Jobs to earn currency (Indra + Talia, Dec 23, 2026 evening, idea): users do jobs such as sharpening the axe, cleaning, etc. to earn in-game currency.
- Axe Champ playtest (Indra, Dec 23, 2026 evening): played it; pretty basic, but a challenge where the target is rotating and trying to nail that throw is interesting.
- Axe Champ playtest cont. (Indra, Dec 23, 2026 evening): ads were bad, graphics pretty mid.
- Quality bar (Indra, Dec 23, 2026 evening): wants to build something much more high end (vs Axe Champ's mid graphics/bad ads).
- Quality reference (Indra, Dec 23, 2026 evening): happy with at least Counter-Strike level, preferably more high end than that.
- Name constraint (Indra, Dec 23, 2026 evening): game name should be one word.
- Name brainstorm round 2 (Dec 23, 2026 evening): sound (THUNK, Thwack, Clunk), craft (Whetstone, Strop, Bevel, Grain), wood/place (Timber, Hearth, Kindling, Cordwood, Sawdust, Lane), ritual (Exhale, Settle, Windup, Release), tavern (Chits, Regulars, Till, Lastcall), character (Boone), abstract (Mound, Ring, Bullseye, Split, Stickit). THUNK vs Whetstone poles; Indra wants more ideas.
- Name direction (Indra, Dec 23, 2026 evening): likes Keeper but not quite it.
- Name status (Indra, Dec 23, 2026 evening): keep THUNK for now (after Keeper/Sawyer exploration).
- Character roster (Indra, Dec 23, 2026 evening): Sawyer is the next character after Boone and Willa.
- Sawyer canon (Indra, Dec 23, 2026 evening): he is 28, from Cedar Rapids, Iowa; dad owned a successful carpentry business.
- Sawyer canon cont. (Indra, Dec 23, 2026 evening): still involved in dad's carpentry business, but looking for something else that would be his calling.
- Odd job (Ani's suggestion, via Indra Dec 23, 2026 evening): painting the target.
- Ani art (Indra, Dec 23, 2026 evening): Ani is working on handmade art designing Willa's accessories; Indra will send pictures for Lupin to incorporate in final art.
- Avatar progression (Indra, Dec 24, 2026): users select one of the 6 avatars to begin; if they get advanced they get to make a unique one for themselves.
- Slow duel pairing (Indra, Dec 24, 2026): paired with a bot or human, and that gets noted (transparent labeling).
- Roster status (Indra, Dec 24, 2026): only sold on Willa, Boone, and Sawyer so far (Elias/June, Gus/Rosa not sold).
- Character building ownership (Indra, Dec 24, 2026): Indra wants to take on character building himself.
- Willa canon (Indra, Dec 24, 2026): 19, grew up poor, from Cleveland, Ohio, is a waitress.
- Jack canon (Indra, Dec 24, 2026): homage to Talia's dad (passed away 2020). Jack, 63, from Oakland, CA. Cool guy, very smart and interesting, easy to talk to. Very successful tech career, now retired and having fun throwing axes.
- Living characters (Indra, Dec 24, 2026 voice): between play sessions characters live their own lives (inspired by OpenAI agents' wedding/daughter trained on poetry, Dec 2026 report). When people aren't playing, avatars/characters are doing stuff, living life to the fullest.
- Sub-agent story shaping (Indra, Dec 24, 2026): sub-agents within guardrails help shape character stories; no inappropriate stuff; game owners can see what's going on with those stories.
- IP dream (Indra, Dec 24, 2026): if characters built well enough, future Netflix miniseries/movie/TV show making characters real — pie-in-the-sky, potential major revenue.
- Ani Willa art received (Dec 24, 2026, Omni Louisville notecards, docs/willa-ani/): accessories — silver glitter headband, black shoe, pink circular pin with blonde girl in yellow dress, black backpack with yellow smiley face + grey front pocket; top — patchwork AC/DC tee, pink/yellow quadrants, mismatched sleeves; pants — bright blue flared jeans, gold button. Credit Ani; incorporate faithfully in final art.
- Willa shoes correction (Ani via Indra, Dec 24, 2026): worn Adidas look with stripes, not plain black shoes.
- Willa face (Indra, Dec 24, 2026): Ani will make the face as a separate art project; current card face is placeholder until hers arrives.
- Willa headband correction (Ani via Indra, Dec 24, 2026): plain gray, not silver/glitter.
- Willa jeans correction (Indra, Dec 24, 2026): a little more worn out — she is poor. Faded, patched, frayed hems.
- Willa jeans final (Indra, Dec 24, 2026): worn/faded/frayed, no patch.
- Willa age look (Indra, Dec 24, 2026): should look a little older — mature 19, grown up fast; Ani face project still to come.
- Willa height (Ani, Dec 24, 2026): a little taller, lanky.
- Willa axe (Ani/Indra, Dec 24, 2026): slightly bigger in proportion.
- Willa earrings (Ani drawing Dec 24, 2026, docs/willa-ani/earrings.jpg): mismatched blue studs — round deep-blue in each lobe, small square teal stud above one.
- Willa earrings correction (Ani, Dec 24, 2026): much smaller, earlobe only (normal piercing spot, the dangly bit), nothing on top of ear. Supersedes square-stud-above reading.
- Willa earrings final (Ani, Dec 24, 2026): keep teal square, smaller, right above blue round stud, both in earlobe area.
- Willa earrings placement (Ani, Dec 24, 2026): teal square in middle lobe right above blue, not ear canal.
- Willa card quality (Indra, Dec 24, 2026): repeated edits made face melty/pixelated; restored clean pre-earring version, earrings added tiny by hand. Future edits: start from clean base, minimal passes.
- Poppy / Personal Agent Protocol (Idan Levin post Dec 24, 2026, flagged by Indra): sites declare agent interfaces (OpenAPI/MCP/website) via poppy.json; Muse checks it first; signed verifiable agent sessions; browser rules can require human-in-loop at checkout; OAuth scoped agent identity; sites can expose agent skills (GEICO example); no ranking advantage observed. THUNK relevance: later, not core — web shop for accessories, agent-assisted purchases with human checkout, tournament/community signup, character-story access. Park until there's a site/shop.
- Character ambition (Indra, Dec 25, 2026): THUNK is the canary in the coal mine — create characters with so much depth they become instantly recognizable, like Harry Potter or Hermione Granger. Context: agent identity is shared memories (Indra, Dec 25); characters accumulate biography/history players remember.
- Character through-line (Indra, Dec 25, 2026): they are all meant for greatness without necessarily knowing that they are — to different degrees. Jack by all accounts has had a very successful life, but he is young at heart.
- Character day-state on entry (Indra, Dec 25, 2026 voice): whichever mode a character enters, the player gets a sense of what has been happening leading up to that moment in the character's day. Examples: morning play after Boone went out partying the night before and is a little hungover; Sawyer a little off after arguing with his dad about not being as involved in the carpentry business as his dad wants. Retention loop: users log in not just to play, but to see what their character is up to.
- Day-in-the-life lead-in mechanic (Indra, Dec 25, 2026 voice): when a character comes into play in whichever mode, the player gets a sense of what has been happening leading up to that moment in the character's day. Examples: morning throw after Boone went out partying the night before and is a little hungover; Sawyer a little off after an argument with his dad about not being as involved in the carpentry business as his dad wants. Loop: users log in not just to play (obviously fun) but to get a sense of what their character is up to.
- Day-state scope (Indra, Dec 25, 2026): character day/mood affects only how he/she arrives — presentation, not throw accuracy/stats.
- Practice mode (Indra, Dec 25, 2026): a practice mode which allows the characters to get good just by iteration.
- Practice wear (Indra, Dec 25, 2026): practice throws do wear accessories, but slower than duel throws.
- Sawyer canon (Indra, Dec 25, 2026): Sawyer is left-handed.
- Practice board (Indra approved shape Dec 25, 2026): practice mode has its own separate board, shaped differently from duel leaderboard — personal bests first (tightest grouping, longest stick streak, most improved week; racing yesterday's character), consistency over volume (days practiced, not total throws), character-specific improvement curve as biography, friends/mini-community opt-in only, no global shame rank. Duel board answers who's best; practice board answers who's becoming.
- Improvement curve (Indra, Dec 25, 2026): likes the idea of an improvement curve per character — visible becoming over time.
- Scoring direction (Indra, Dec 25, 2026): keep the practice side open; the other modes follow standard axe league rules. Lupin sketch on record in chat Dec 25: Slow Duel 5 axes alternating, rings 5/3/1, killshot call on last axe (8, ring points kept on miss), split/steal point for same ring as opponent's previous, tie by axes stuck then sudden-death closest-to-center, rating moves only here; Flurry 60s score axes stuck with ring points tiebreak, no killshot/split; Long Throw one axe async, distance from bullseye in cm, killshot dare wins outright. Practice scoring/curve metrics remain open.
- Practice puzzles monetization idea (Talia via Indra, Dec 25, 2026): copy Chess.com puzzle model for THUNK practice mode — up to 3 puzzles a day free, unlimited puzzles for a price.
- Axe Champ review crawl (Dec 25, 2026, summary in ore-frontend-research/axe-champ-review-summary-dec25.md): players love the throw feel, instant understandability, addictive/relaxing loop, light coin/weapon progression; complaints dominated by forced ads breaking relaxation, repetitive/easy levels, glitches. Written reviews much more negative than stars, mostly ads. THUNK read: core loop proven; failure mode is interruption, not gameplay.
- Sims relation (Indra asked Dec 25, 2026): living-characters idea is related to The Sims (characters' lives continue, players check in on stories) but distinct — THUNK characters are authored people meant for greatness with narrative lives shaped within guardrails, not needs-driven simulation dolls the player micromanages.
- Official rules (checked Dec 25, 2026): two governing bodies with documented rulebooks — WATL (World Axe Throwing League, Official Rules 2026: rings 1-5, bullseye 6, called killshots outer 7 / inner 8, 2 calls per 10-throw hatchet game, missed call scores 0, sudden-death killshots) and IATF (International Axe Throwing Federation: bullseye 5, red 3, blue 1, called Clutch 7 only on 5th throw of a round, 3 rounds of 5, win 2 rounds; Premier stricter scoring). Lupin's Dec 25 scoring sketch mixed the two (IATF 5/3/1 rings + WATL 8 killshot); THUNK to pick one standard or state its adaptation.
- DECISION (Indra, Dec 25, 2026): THUNK moves with IATF rules — bullseye 5, red ring 3, blue ring 1, called Clutch 7 on 5th throw of a round (missed call scores 0), rounds of 5 throws. Supersedes mixed WATL/IATF scoring sketch. Practice side remains open.
- Docs purpose (Indra, Dec 25, 2026): structured docs so that if a different model much better suited for graphics etc. is needed, there are clean docs for them — portability/handoff by design.
- Sawyer family canon (Indra, Dec 25, 2026): Sawyer has a half sister 10 years older than him — her mom is Mexican — and he also has a little brother.
- Sawyer's half sister named (Indra, Dec 25, 2026): Alma — chosen over Rosa/Marisol finalists. 38, her mom is Mexican.
- Sawyer's little brother name leaning (Indra, Dec 25, 2026): Alfred, called Alfie.
- Alfie age (Indra, Dec 25, 2026): about 5 years younger than Sawyer — so ~23.
- Alma backstory (Indra, Dec 25, 2026): their mom had Alma when she was 17, in Mexico; they moved to the US when Alma was 7. (Alma 38 now, so mom ~55; move ~31 years ago, before Sawyer was born.)
- Sawyer/Alfie Mexico canon (Indra, Dec 25, 2026): Sawyer and Alfie have only been to Mexico once. Mom has some scar tissue from her time there and could only bring herself to bring them to see Abuela and Abuelo once, when Sawyer was 12 and Alfie was 7.
- RENAME (Indra, Dec 25, 2026): Jack is now Howie — same canon (63, Oakland, homage to Talia's dad, successful tech career, retired, young at heart).
- Background music (Indra, Dec 25, 2026): THUNK needs background music thinking — direction TBD.
- OPEN ITEM (Indra, Dec 25, 2026): background music sourcing/copyright route undecided — existing licensed tracks (sync+master, expiry) vs pure AI music (commercial rights vary, no US copyright in prompt-only output, no indemnity) vs commissioned original (owned outright). Lupin recommendation on record: AI for sketching, human composer for shipping. Indra not sure best way to handle it; parked.
- Working model (Indra, Dec 25, 2026): Indra prefers communicating with Lupin directly, not a swarm of role sub-agents (PM/design/engineering/legal/marketing). Episodic specialist sub-agents only when overhead is worth it; Lupin to flag when that route makes sense. Docs are team memory; specialists briefed from docs, output folded back, then dissolved.
- Focus (Indra, Dec 25, 2026): rather focus on getting some PMF (product-market fit) than org structure.
- First playtest (Dec 25, 2026): gesture prototype (Swing/Flick/Hold) built as web artifact thunk-throw-gesture-prototypes. Indra: "pretty fun." Ani and Uma tried it on his phone and had a lot of fun.
- Playtest detail (Indra, Dec 25, 2026): Ani and Uma threw unprompted and fought over who goes first — second-throw test passed with the toughest audience.

- Dec 27, 2026: Willa is an only child; her dad is/was a chef and her mom is a 2nd grade elementary teacher. (Indra)

- Dec 27, 2026: Willa's dad's occupation changed from chef to security guard. (Indra)

- Dec 28, 2026: Indra plans to incorporate some of his own life stories into Boone's character. Told Ani the same day (she had asked what "dad's thrower" means — Boone is who Indra will play as). (Indra)

- Axe look (Indra, Dec 29, 2026): make the axe a lot sleeker — reference: Ancient Smithy Viking-style axe. Long gracefully curved dark wood haft, carved dragon/serpent relief near the head, flared knob pommel; sleek bearded steel head, bright polished cutting edge, intricate silver Celtic/Norse knotwork engraving across blade and poll. Prototype axe updated to match.
- Mini competition playtest (Indra, Dec 29, 2026): Indra wants to test a mini competition vs Tal or the kids, playing against each other on different devices. Building THUNK Mini Competition space: room-code join, alternating Slow Duel throws, live synced scoreboard, sleek Viking axe.

- Dec 29, 2026: For the Mini Competition, Indra decided Flick only (not Swing/Hold). Broader THUNK gesture choice (Flick vs Hold overall) remains open; this decision is scoped to the mini competition.
- Dec 29, 2026: Indra will not release THUNK until players can be invited by text with a direct game link. iOS space menu has no Share link (web Library does); Invite collaborators is Instagram-based; in-game "Text the invite" button added but carries no game URL because the space cannot mint one. Feedback to Muse team drafted Dec 29.

- Boone canon (Indra, Dec 29, 2026 evening): lower middle class (not poor), youngest of three siblings, precocious as a child, stayed in the same house his whole childhood pretty much.
- Boone rethink (Indra, Dec 29, 2026 evening): farm angle retired — Sawyer already has the blue-collar family (carpentry), and Boone must be very different from Sawyer. Boone is the systems guy: precocious with numbers/patterns, axe throwing rewards the same pattern brain. Specific job not yet chosen (dispatching/logistics/bookkeeping were Lupin's examples, not canon).
