# Premise and the loop: the canonical statement

> **Canon.** This document consolidates the game's premise from four sources, so none of it is lost:
> 1. the retired repo's `design_docs/input/game_loop_origin.md` (preserved at [legacy/input/game_loop_origin.md](../legacy/input/game_loop_origin.md));
> 2. the decisions of 2025-12-02 and 2025-12-06 in [design-decisions.md](design-decisions.md);
> 3. [opening-sequence.md](../features/future/opening-sequence.md), [black-holes.md](../features/future/black-holes.md), [spire-mystery.md](../features/future/spire-mystery.md) and [endgame-legacy.md](../features/future/endgame-legacy.md);
> 4. Mark's attended rulings of **2026-10-06**.
>
> Where they disagree, this document and the later date win. Everything marked *tunable* is a parameter to be found by playtesting, not a fixed fact.

## 1. The situation

- **You are the pilot of Earth's only bubble ship.** The Higgs bubble isolates its interior from external mass-energy, so only light, signals and near-massless particles cross. Humans designed it, and the design can be taught, but **a stable bubble forms only inside the ergosphere of a spinning black hole**; everywhere else, every attempt collapses (Mark, 2026-10-27, option (c): "its not divine"). On the maiden voyage, Earth's Alpha Centauri mission, the ship ended up in the ergosphere of the rogue black hole and the bubble formed there. How it came to be there is part of the spire mystery (§4). So the one black hole is the ship's **forge**, Earth's **doom**, and the **door** between runs.
- **You come back.** The ship emerges violently from the ergosphere of a spinning black hole: the same rogue black hole that is heading for the Solar System. The crew's memories are erased and the ship's AI is confused. You stabilise the tumbling ship amid full SR and GR distortion. Then the ship is **thrown clear, towards Earth**. A Penrose-process slingshot out of the ergosphere is the physics-adjacent reading; *why* the throw points home is part of the spire mystery (§4). You coast in past Saturn and reach Earth.
- **Earth says:** *"Welcome back. We lost contact four years ago. Did the Alpha Centauri mission succeed?"* You remember nothing of it.
- **You bring the news** (Mark, 2026-10-06; this supersedes the retired doc, where Earth told you). Earth doesn't know it is doomed. A dark, non-accreting black hole a few light-years away is very hard to see. Your ship's records of the emergence are the only evidence. **You bring both the news of the doom and its only possible salvation: the one ship that can travel.**
- **Title card:** *You have 100 years. The Earth has N.*

> **The physics of the threat.** A rogue stellar-mass black hole moves at tens to hundreds of km/s. The first isolated one found, OGLE-2011-BLG-0462 (~7 M☉), moves at about 45 km/s. To arrive in N years it must now be close:
>
> | Speed | N = 10,000 yr | N = 24,000 yr |
> |---|---|---|
> | 45 km/s | 1.5 ly | 3.6 ly |
> | 100 km/s | 3.3 ly | 8.0 ly |
> | 300 km/s | 10 ly | 24 ly |
>
> **What "impact" means: no collision is needed.** The danger is the tidal kick: the black hole pulls the Sun and Earth by different amounts. Change in Earth's orbital speed (29.8 km/s) from one pass of a 10 M☉ hole (impulse approximation):
>
> | Closest approach to the Sun | at 45 km/s | at 100 km/s | at 300 km/s |
> |---|---|---|---|
> | 5 AU | 53 % | 24 % | 8 % |
> | 10 AU (inside Saturn) | 13 % | 6 % | 2 % |
> | 20 AU | 3.3 % | 1.5 % | 0.5 % |
> | 30 AU (Neptune) | 1.5 % | 0.7 % | 0.2 % |
> | 100 AU | 0.13 % | 0.06 % | 0.02 % |
>
> A few per cent makes Earth's orbit eccentric enough for climate catastrophe; ~10 % or more ends habitability. Within a few AU it's chaotic: Earth is ejected into interstellar space or **captured into orbit around the black hole** (which gives the "Sargasso ending" its meaning: keep a dark, captured Earth alive). Tearing the Sun apart needs a pass within 0.01 AU, so the Sun survives and Earth is the casualty. A pass through the Oort cloud also sends comet showers inward for a long time afterwards, a slow second threat that suits the Year 1,000,000 epilogue.
>
> **Why saving Earth is very hard:** pushing a 10 AU pass out to 100 AU while the hole is still 3 ly away means changing its velocity by 21 m/s. On 10 M☉ that's 4 × 10³² N·s. Moving the Sun and Earth together instead needs ~50 m/s over 10,000 years; known stellar-engine concepts are orders of magnitude too slow.
>
> **How the black hole is seen** (computed 2026-10-27). It emits nothing, and since it is heading for the Solar System almost all of its motion is towards us, so it hangs nearly still on the sky, slowly growing. Three ways to see it:
> 1. **The ship's records** of the emergence.
> 2. **From the ship as it is thrown clear:** the sky astern is lensed, a dark disc inside an Einstein ring (the game's M3 renderer).
> 3. **Earth's confirmation, once told where to look.** For 10 M☉ at 3 ly the Einstein radius is about 0.3″ and the parallax about 1.1″, so Earth's orbit sweeps the hole across the background each year. Stars within an arcminute shift by milliarcseconds (θ_E²/separation), tens of milliarcseconds within a few arcseconds: within reach of Gaia-class astrometry. No light and no motion on the sky is why no one noticed; the data could have shown it to anyone who looked there.
>
> That's in or just beyond the Oort cloud: the opening is a short, real journey home (a few years of Earth time, already spent from the clock). The black hole itself is an **invented scenario object**, the second invented thing after the bubble. It's labelled as such in the star registry (provenance "scenario") and in the Archive, so it's never passed off as a catalogued object. Its mass and speed are tunable along with N.

## 2. The three clocks

| Clock | Value | Meaning |
|---|---|---|
| Ship (the captain's life) | 100 subjective years | The game ends with your death or a mutiny. The bubble society can go on after you. |
| Earth (the hook) | **a difficulty setting** (Mark, 2026-10-19), chosen at new game: **Standard 24,000 (the default), Hard 16,000, Harshest 10,000 Earth years** ([earth-fate-home.md](../features/future/earth-fate-home.md) R1; Mark, 2026-12-14, D-192, and 2026-12-15, D-195: "I favour epicness if it makes sense but 24k years is still epic"). The 2026-11-12 ruling of a 100,000-year Standard is superseded. The levels were first named Gentle 24,000, Standard 16,000, Hard 10,000 (2026-10-19); D-195 made the most epic clock the default, since the luck is the same at every clock, and renamed them so the default reads as Standard | the time Earth has. **Why 10,000–24,000 is enough (measured 2026-12-15, D-195):** the clock is a range budget, and the 2026-11-12 case for 100,000 was that range lowers the luck a contact-rich voyage needs ([seti-factors.md](../features/next/seti-factors.md) §5.8: about 10^0.56 at 3,000 ly, about none at 5,000 ly). The game's honest 1-in-N selection now draws whole universes from the literature's ranges until one holds 3 to 800 living detectable civilisations within 3,000 ly (with remnants and late arrivals), and that costs **1 in 36 universes at every N**: the setting has no Earth-clock term, so 10,000, 16,000, 24,000 and 100,000 years select the same universe for every seed. Every world in the 3,000-ly sector is there and back within 6,000 Earth years, so the captain's 70 years bind before the clock does: over 16 seeds the minds worlds the captain can reach alive are 4,095 (Hard), 4,103 (Standard), 4,110 (Gentle) and 4,090 at 100,000. A shorter clock has 8–10 % fewer minds worlds arise within it. What 100,000 years would buy is a sector wider than 3,000 ly, which nothing in the game models yet; whether to model it is open (not built). (Game repo `design_docs/planned/r3/loop-lab.md` §1.7, `make loop-minds`.) The price is still paid at home: a crew that spends thousands of Earth years abroad returns as strangers. Earlier: the retired doc said 10,000–100,000, with 24,000 in its opening scene; Mark (2026-10-06): "10k or 24k, whatever we find works best"; Mark (2026-10-19): "lets make it a difficulty setting how much time we have left." What happens to Earth when the clock runs out: [earth-fate-home.md](../features/future/earth-fate-home.md). |
| Epilogue | to Year 1,000,000 | fast-forward to show what the bubble, its legacy and Earth became |

**The Earth clock is a light-year budget.** At cruise, Earth time is at least the distance travelled, so every light-year of path costs at least one year of Earth's remaining time. With 10,000 to 24,000 years (24,000 by default):
- the mission-relevant play area is the 3,000-ly sector around Sol, and any world in it is there and back within the clock; a voyage of many legs, or one far leg, spends most of it;
- Sgr A* (27,000 ly) is beyond every level's clock: going there is a choice to leave Earth behind.

The 100,000-year Standard (2026-11-12, superseded by D-195) had created knock-on work; with the clock back at 10,000–24,000:
- **The black hole's speed and distance.** The hole moves at the measured 45 km/s of OGLE-2011-BLG-0462, the one isolated black hole measured so far, so it starts 3.6 ly out on Standard, 2.4 ly on Hard and 1.5 ly on Harshest (§1's table), and the throw home takes about that many years. The 2026-11-12 slow hole (about 12 km/s, about 4 ly) is superseded with the clock it was chosen for. Earth's opening line follows the throw, rounded to whole years: "we lost contact four years ago" on Standard, as written, and "two years ago" on Hard and Harshest.
- **The tidal-kick table in §1** is again at its own speeds (45–300 km/s). It is the impulse approximation, an estimate where a pass lasts as long as an orbit (10 AU at 45 km/s takes about a year); integrate before quoting a number as a check value. The game computes it with `sunholo/observe` `encounter.earthKickFraction` (0.4.1).
- **The pictures of home.** The home tiers already reach 10,000 years and on; no tiers past 24,000 are needed.
- **The play area in the game** stays the reach design's 3,000-ly outer tier.
- **The calibration** keeps measuring the levels: the game's `make loop-minds MINDS_SETUPS=` reports the luck and the reachable minds per level.

(See [galaxy-beyond-measurement.md](../features/next/galaxy-beyond-measurement.md).)

## 3. What you are trying to do

**Saving Earth is a goal, not the goal** (2025-12-06), and it is **meant to be very hard** (Mark, 2026-10-06). Paths to it are found across centuries of contact, trade and revisits:

1. Move the Sun (stellar engineering learned from megastructure builders).
2. Move Earth (planetary engines, or shard-tech combined from several civilisations).
3. Counter the black hole (GR technology from civilisations with extreme physics paradigms).
4. Evacuate: a human diaspora by generation ships, arks or substrate export, with the moral arc of an Earth that refuses to leave.
5. The "Sargasso ending": a stable orbit around the black hole.
6. Transcend.

Other valid endings (2025-12-06):
- abandon Earth because galactic life matters more;
- fail but seed a diaspora;
- come back to find Earth solved it without you.

**Earth's fate is always shown at the end**, alongside what the bubble society became.

**What you build changes the odds** (Mark, 2026-10-06): the trade and contact networks the crew creates make a solution more or less likely. Sharing the drive and maps can mean others reach Earth first (an emergent consequence, not a script).

## 4. The loop (the secret)

- **You are not the first.** Earth has been doomed many times. Each failed voyager crossed a black hole into a nearby variation of the universe: the same Solar System, Earth and doom, but slightly different stars, civilisation distributions and anthropic luck.
- **Every run is one of those variations**, and the start of every game is the ship emerging close to the black hole in question.
- **The ship's AI is an unreliable narrator** (Mark, 2026-10-06). It begins confused, and **works it out again in each iteration**: from spire readings, archive errors and patterns in the sky. It may know more than it says, and it may be wrong. (This replaces the open question "Can the Archive ever know its origin?": yes, each time, gradually, never certainly.)
- **The spire ends the run** (Mark, 2026-10-06). One of the spire's deepest mysteries: **once Earth's fate is sealed**, whether saved, lost or settled, the spire resets the bubble and pulls it back to the start of a new variation. It emerges at the rogue black hole again and is thrown towards Earth again. The run doesn't end with an arbitrary game-over; it ends with the spire taking you back. What counts as "sealed" is a design question (§9). **The captain's death also ends the run with a reset** (Mark, 2026-10-06). So does mutiny, which ends the captain's story (2025-12 interview).
- **The bubble may itself be a pocket universe,** the thing that survives the crossing. This stays deliberately hand-wavy. The bubble is the one invented thing, and the Archive says so.

## 5. Selection: why this universe is so full of life

- **Anthropic selection is the point, and the game shows it** (Mark, 2026-10-06). Measured star counts with realistic Drake values predict about **0.05** civilisations within reach before impact (see [life-and-intelligence-parameters.md](../features/next/life-and-intelligence-parameters.md)). If the player meets dozens or hundreds nearby, that is a statement in itself. This neighbourhood breaks the cosmological principle: the universe is not typical here, because it was *chosen*.
- **Who chooses** (both, by design):
  - **The AI steers** each reset towards variations where success is more possible.
  - **The player's choices** in the previous run make the next variation more or less likely to be winnable.

  The exact mechanism stays mysterious ("clearly beneficial, not explained": open question of 2025-12, still open in detail).
- **The luck number is a diegetic reveal.** It's hidden at world generation, revealed by the AI as part of working the loop out ("this universe is a thousand times kinder to minds than chance would give; that is not an accident"), and visible on New Game+.

## 6. What carries over between runs

| Carries over | How | Diegetic reading |
|---|---|---|
| Measured reality: real stars, real exoplanets, physics | always the same canon (living data updates between game versions, never mid-run) | the same sky |
| The universe-selection weights | the AI's steering plus the previous run's outcome | luck that feels earned, unexplained |
| **Generated content** (Mark, 2026-10-06): assets created on the fly during play (civilisation designs, portraits, voices, art, world textures, lore) | a cross-run content library: content generated in one universe is available to the next, as variations, not verbatim | **déjà vu**: "I have seen this species before." The crew don't remember; the universe does. |
| Memories | **never** | the crossing erases them (2025-12-02) |

This replaces the old constraint "no information survives the BH crossing (that's the point)" with: **no memory survives; the universe's furniture can.** The furniture becomes a clue channel for the recursion and supports replayability.

## 7. Replayability

Many runs are expected (Mark, 2026-10-27: "when we get to end of game and have a start again or new game, we get sent back to play the same situation but in a slightly different multiverse instance"). Each is a different variation: different synthetic stars beyond the measured core, different civilisation distributions, different luck. Across runs the player (and the AI) assemble the knowledge of which technologies and philosophies, combined, might save Earth. Saving it is the rare, hard ending that runs build towards.

## 8. Tunable parameters (to be found by playtesting)

- ~~The Earth clock N (10,000 / 24,000 / difficulty-scaled).~~ **Resolved (Mark, 2026-10-19): N is a difficulty setting**, chosen at new game and fixed for the run. The levels are ruled for now (Mark, 2026-10-19): Gentle 24,000, Standard 16,000, Hard 10,000 Earth years. Briefly superseded by a 100,000-year Standard (2026-11-12), restored by D-192 and D-195 (Mark, 2026-12-14 and 2026-12-15) once the selection's luck was measured to be the same at every level (§2). Since D-195 the levels are Standard 24,000 (default), Hard 16,000, Harshest 10,000. Playtesting tunes the numbers, and the black hole's mass and speed follow N (§1). See [earth-fate-home.md](../features/future/earth-fate-home.md).
- The selection strength: the range of anthropic luck the loop can reach, and how fast steering converges.
- Encounter targets inside the doom window.
- How strongly the previous run's choices weight the next variation.
- How much generated content carries over, and how much it varies.

## 9. Still open

- **Resolved 2026-10-06: the player brings the news** (§1). Earth learns of the doom from you.
- **What seals Earth's fate**, triggering the spire's reset? Candidates: impact; a salvation completed (Sun or Earth moved, evacuation finished, black hole countered); or an irreversible failure. **Resolved:** the captain's death (or a mutiny) is also a reset; the epilogue still shows what followed.
- The black hole's tunable mass and speed (with N), and how the opening flight from it to Earth is staged. (N itself is resolved as a difficulty setting, §8.)
- **Resolved 2026-10-19: Earth's fate is shown on the crossing review's Home page** once the doom matters: a pool of picture variants per fate (approaching, saved, scorched, ejected, captured, comet showers, diaspora). See [earth-fate-home.md](../features/future/earth-fate-home.md).
- Universe-hopper encounters (another loop's voyager): rarity unchanged from open-questions.md.
- The meta-save: exactly which data persists, and where (the content library is the first concrete answer).
