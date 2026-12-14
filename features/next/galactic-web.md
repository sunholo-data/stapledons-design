# The galactic web: contact, landing, seed and return, salvation paths, and endings away from Sol

## Status

- **Status:** Proposed 2026-12-14, for Mark's ruling. This is the canon sketch that the loop lab's L3 slice waits on (game repo `design_docs/planned/r3/loop-lab.md`, §3 and the slice table). Nothing in it is built.
- **Rulings it starts from:**
  - **D-190** (Mark, attended 2026-12-14): *"yes study the biosphere - and I suppose yes the bubble could 'land' to show ourselves, but be unable to touch or be touched by the inhabitants. but that would be extreme contact - good for cultural exchange I guess but the limit of intimacy."*
  - **D-191** (Mark, attended 2026-12-14): *"we have freedom to give as big and from afar, its just riskier the less you know the consequences of it. and earth can do the same, as well as other worlds - we want to simulate creating exchange - but we are the only folks who can move fast enough relativistically to see it all come together. this is the aim of the game, to try and simulate what that interworld galactic web becomes with our influence facilitating it (or ignoring it all, depending on play style, or being risky and sending everything to everyone, or favouring others, influencing decisions and directions etc etc) - this seems to be the source of many interesting decisions."*
    Amended the same day: *"we are the only traveller at the start of the game fast enough - it may be worlds develop their own ships as well"* (§6).
  - Mark, 2026-12-14, on a contact payoff: *"one potential thing is give a civ technology, go on relativistic flight and come back in 2000 years to see if they used that tech to develop something we can use."* That is §3, "Seed and return", one move in the web.
  - **D-192** (Mark, attended 2026-12-14): *"lets add the black hole"*. Canon's rogue hole, its opening and Earth's clock N (10,000 to 24,000 years) come to the loop lab on the game branch `loop/rogue-hole`. That branch is referenced here and not redesigned; §9 drafts the salvation paths for approval, and §6.2 gives the forge question as options.
- **Priority:** P1 (it is the aim of the game, D-191).
- **Builds on, and does not replace:** [inner-shapes-outer.md](inner-shapes-outer.md) (the civilisation loop), [civ-mirror.md](civ-mirror.md) (how a world is simulated), [contact-console.md](contact-console.md) (the contact ladder, primers, what can be exchanged), [bubble-resources.md](bubble-resources.md) (§4b, the tech tree), [living-worlds.md](living-worlds.md), [earth-fate-home.md](../future/earth-fate-home.md), [endgame-legacy.md](../future/endgame-legacy.md), [vision/premise-and-loop.md](../../vision/premise-and-loop.md) §3, and the physics in [physics/higgs-bubble.md](../../physics/higgs-bubble.md) and [physics/life-and-worlds.md](../../physics/life-and-worlds.md).
- **Canon read at:** this repo `37f233d`; the game repo `11b7255b` (`origin/main`), and `a8542e25` for D-192 (`loop/rogue-hole` was not yet pushed when §9 was written); `sunholo/worlds` 0.5.0 and `sunholo/social_dynamics` 0.4.1 as cached.

## Game Vision Alignment

Scored by hand against [core-pillars.md](../../vision/core-pillars.md). Score again with the `game-vision-designer` skill before a sprint.

| Pillar | Alignment | Rationale |
|--------|-----------|-----------|
| **Choices Are Final** | ✅ Core | A gift sent at light speed cannot be recalled. What a world builds with it plays out over centuries the ship never sees except in glimpses |
| **The Game Doesn't Judge** | ✅ Core | Facilitating, ignoring, broadcasting, favouring and steering are all valid arcs. The chronicle tells what the web became and the ship's part in it, with no score |
| **Time Has Emotional Weight** | ✅ Core | The ship is, at the start, the only thing fast enough to see the web come together. To see it, it must let everyone it gave to live and die without it |
| **The Ship Is Home** | ✅ Core | Who aboard agrees to give, and what, decides what the galaxy hears. Landing is the closest the crew ever get to another people, and they still cannot touch them |
| **Grounded Strangeness** | ✅ Core | Only light crosses the wall; every message travels at c; every world's history is the worlds model's. The bubble at a world follows from the wall's three properties |
| **We Are Not Built For This** | ✅ Supports | The crew carry a galaxy's news and its grief. Being worshipped, feared or ignored by people you can see but never touch is part of it |

## Prior design decisions

Checked against [design-decisions.md](../../vision/design-decisions.md) and the decision sections of the docs above:

- **Player Role: Relativistic Perturbation Operator (2025-12-02).** Give technology, give maps, share philosophies; "everything else is fallout". D-191 turns this into the aim of the game.
- **Proto-Tech via Information Only (2025-12-06), as amended by D-11.** Blueprints cross the wall as light; building them costs the receiver's own matter.
- **The Higgs bubble (D-11, 2026-10-01).** No massive particle crosses, either way; light and neutrinos do. Tides are not shielded. The pocket has a tunable m_eff, never zero (D-69: 1 kg).
- **Bubbles Form Only in an Ergosphere (2026-10-27, option (c)),** with spire-mystery.md's amendment: the bubble is teachable human engineering; the spire is the unreplicable part. Black holes: [black-holes.md](../future/black-holes.md), [black-hole-mechanics.md](../future/black-hole-mechanics.md), [dark-lenses.md](dark-lenses.md).
- **Launch Order = Arrival Order (2025-12-02), amended 2026-10-27.** Other worlds can build a bubble only with the design and a reachable spinning black hole; otherwise they travel sub-light.
- **Earth Aims Only at Plans It Has Heard (2026-10-27).** Beams run in straight lines; a world can only aim at where the ship said it would be.
- **Wanderer Mythology: One Consequence Among Many (2025-12-02).** No canonical reaction to the ship.
- **Earth Contact: Emergent Not Scripted (2025-12-02).** If worlds get the drive and the maps, physics decides whether they reach Earth.
- **Fermi Answer: Temporal Fragmentation (2025-12-02).** The galaxy is full but out of step; the ship is the one thing that moves fast enough to stitch it together.
- **Alien Biosphere: Science Not Tropes (2025-12-02).** With the wall, contamination is impossible in either direction.
- **Earth Salvation as Optional Goal; Earth Fate Always Shown (2025-12-06).**
- **Inner Shapes Outer, decisions 1–5 (2026-10-27):** the galaxy runs on its own clock; unauthorised transmissions are possible, close to mutiny; worlds talk to each other once they know of each other; blueprints are the main reward, a philosophy can sometimes outrank them.
- **Contact console, decisions 1–5 (2026-10-27):** primers take weeks, vocabularies months; telling worlds about Earth's doom is allowed from the first message; watching and revealing yourself to pre-technological minds is in the first slice.
- **Standing orders:** pure physics first, departures documented with the pure option (D-187); True and Processed settings (2026-10-30); the Archive teaches the real physics behind each feature (2026-10-28); visual first, words last (2026-10-28).

---

## 1. The aim: the web between worlds (D-191)

**The galaxy already holds people who could talk to each other, and almost never do.** Temporal fragmentation is the reason: a letter takes centuries, and by the time it arrives its sender may be gone. The ship changes that, because, at the start, it is the only traveller that moves fast enough to be present at both ends of a conversation.

The game simulates **the web**:

- **Nodes** are worlds with minds (pre-technological, technological, and the traces of ended ones), **Earth among them**, and the ship, the one node that moves.
- **Edges are messages on the light cone.** A world sends knowledge to another; it arrives a light-travel time later, if the receiver is still there and listening. Earth can send, and so can every world that knows another exists.
- **Gifts change trajectories.** What a world receives changes the odds of where its history goes: it flourishes, misuses what it got, falls into ecocide, transcends, or goes silent. The worlds model already has those endings; a gift moves their odds (§2.3).
- **The ship starts as the only relativistic traveller** (D-191 as amended by Mark: *"we are the only traveller at the start of the game fast enough - it may be worlds develop their own ships as well"*). That is a starting condition, not a law: worlds may build ships of their own (§6). While its lead lasts, it alone sees the web evolve across millennia, and it can **carry** (fly knowledge somewhere), **relay** (pass on what one world said to another), **broadcast** (send to everyone), **favour** (give to some and not others), **withhold**, **steer** (choose what each world learns, and so which way it goes), or ignore all of it.
- **Gifts may be any size, and may be sent from afar.** Nothing stops the captain beaming the whole Archive at a world seen only as a smudge of old light. What changes is how well the ship can foresee the result: **the less the ship knows about a receiver, the wider the spread of what might follow.** The gift card shows that spread as a fact (§2.6), not as a penalty.

Everything else in this sketch is a part of the web: studying a biosphere is the first, one-way edge (§4.1); landing is the most intimate edge the ship can make (§5); other worlds' ships are new, moving nodes (§6); seed and return is a move that uses the ship's time dilation to see a gift's consequences (§3); the endings are what the web, and Earth inside it, became (§9).

## 2. The model: what the kernel simulates

Mechanics first, in the loop lab's pure kernel (D-185), then the screens. The model must be **deterministic, cheap and honest about what is invented**. It reuses what exists.

### 2.1 Nodes

| Node | Where its history comes from | What it holds (hidden truth) |
|---|---|---|
| A world with minds | `sunholo/worlds` `history.historyOf`: the onset of technology, its lifetime L, its ending (collapse 0.75, ecocide 0.15, transcendence 0.10; LW-34 to LW-36, **Design**), how long its traces last | Its history; **what it knows** (a set of canon knowledge items, §3.3); its **temperament** (a few value axes from contact-console §7: openness, appetite for risk, how it keeps commitments, how fast trust moves; **Design**); its **trust** in the ship and in each world it knows |
| Earth | Sol; the Earth clock and its doom at N (premise §1–§2, earth-fate-home §2) | What it knows, including salvation-path pieces (§9); its sending rule (§2.5) |
| The ship | The kernel's own state | Its Archive (what it can give), its records of every message sent and heard |
| A world without minds | `historyOf` only | Nothing the web uses: it is studied (§4.1), not talked to |

**Only worlds that the web reaches are simulated beyond their history.** A world joins the web when the first message, or the ship, reaches it. Every other world is just its `historyOf` draw, as today. With the `select` universe that is 3 to 800 detectable civilisations within 3,000 ly, but a run touches tens at most, which keeps the cost small.

A full civ-mirror simulation (factions, scale tiers, `social_dynamics`) is the later, richer form of a node. **L3 starts with the statistical form**: a world is its history plus its knowledge, temperament and trust, and its decisions are seeded rules (§2.4). The node's interface is the same either way, so civ-mirror can replace the rules without changing the web.

### 2.2 Messages on the light cone

A message has a sender, a receiver (one world, a direction, or everyone), content (§3.3), and a send time on the galaxy clock. It arrives at `sentT + distance` (c = 1, light-years and years). The geometry already exists:

- `sunholo/observe` `lightcone` (`seenAt`, `onBeamLine`, `linkWindow`) and the game's `sim/earth_link.ail`: a beam aimed at a port covers the line through it; a world can aim only at where it believes the ship will be (2026-10-27).
- A **broadcast** reaches every world within `t − sentT` light-years of the sender, in distance order.
- A message is **heard** only if the receiver is in a state that listens when it arrives (technological, by `stateAt` at the arrival time), and **understood** only after a primer has been decoded (contact-console §4). A pre-technological world hears nothing sent by radio; it can only see the ship (§5).

**The web is an event queue, not a tick.** Messages are kept sorted by arrival time. When the kernel moves time (a leg, a wait, a study), it delivers every message that arrives in that span, in order, and each delivery may schedule new messages. That fits the loop's closed-form jumps (loop-lab §2). Nothing is computed for a world between deliveries: its state at any time is `stateAt` of its (possibly gift-shifted, §2.3) history.

### 2.3 What a gift does to the odds

The worlds model already gives every technological world a yearly ending rate of 1/L, split 0.75 collapse (a remnant), 0.15 ecocide, 0.10 transcendence (`propagate.transitionRates`; LW-34 to LW-36 are **Design** values, no source gives them). A gift **multiplies those rates** for the receiver from the moment it is understood:

| What arrives | Its plausible direction (from the literature's own arguments) | Proposed shape (all **Design**) |
|---|---|---|
| Energy and industry (fusion, dense storage, hot radiators, beamed power) | More power to build with and more power to burn the biosphere with | Ecocide rate ×(1 + a), collapse rate ×(1 − b) |
| Efficiencies (food, water, recycling: the household items) | Less pressure on the biosphere | Ecocide rate ×(1 − c) |
| Drives and probes (sub-light ships, AI probes; the bubble's design only where a spinning black hole is in reach) | Expansion: a world spread over more than one star is harder to end, and more able to reach others, including Earth | All ending rates ×(1 − d) once a colony exists; may launch probes (§2.4) |
| Maps (where other worlds are) | New contacts; risk of rivalry | Starts edges (§2.4); temperament decides friendly or wary |
| Philosophies, warnings (Earth's doom) | Shifts values and decisions | Moves temperament axes; never touches the hidden history directly |
| A pre-technological world, shown the ship (§5) | Myth, fear, science or schism (Wanderer Mythology) | May shorten or lengthen its lead to technology (the log-uniform 10⁴–10⁵-year lead, LW model), by temperament |

Rules for these numbers:

- **They are Design values and the doc says so.** No measurement exists of what a civilisation does with a gift. Each value is named, has its plausible direction from the arguments above, and is shown in the Archive as "the ship's guess".
- **They are never tuned to a target.** They are set once from the arguments, then the lab's persona sweep reports what they produce (gate 7). A pathology (one gift always best) is a finding for Mark, not a reason to nudge a number.
- **The pure option is always listed.** For each: a gift changes nothing but the receiver's knowledge.
- **The history is shifted, not redrawn.** The receiver keeps its seeded draws; a multiplied rate moves its end time (and so which ending comes first) deterministically, so the same seed and the same messages give the same web.

### 2.4 Worlds answer and talk to each other

A world that understands a message decides, by **seeded, authored rules** keyed on its temperament and trust (D-20: the model writes words, never decisions):

- **answer** the sender, with what it is willing to share (§3.3), beamed to where it believes the sender will be;
- **relay** or **broadcast** what it received;
- **contact** worlds it learned of from a map (inner-shapes-outer decision 3);
- **launch** probes or sub-light ships, if it has the drive knowledge;
- **stay silent** (contact-console §7: silence can be courtesy).

A **cascade bound** keeps it cheap and readable: each delivery schedules at most a small fixed number of new messages (**Design**, e.g. two), so a run's web is at most a few hundred deliveries.

### 2.5 Earth as a node

Earth already receives the ship's plans (`earth_link.sendPlan`) and beams news to its ports. In the web it also:

- **receives** what the ship sends home, and what any world that learned where Earth is sends it;
- **sends** by its own rule: forwards blueprints to the ship's announced ports, and, once it has a map, may contact other worlds itself (D-191: *"earth can do the same"*);
- **assembles salvation pieces** (§9) from what reaches it, with Earth time to build them before N.

Earth's sending rule is seeded and authored like any world's; its temperament is a run parameter, never hidden from the chronicle.

### 2.6 What is hidden and what the ship sees (D-68)

| Hidden truth (only the chronicle reveals it) | What the ship knows |
|---|---|
| Every node's history, temperament and knowledge | What its light showed, and when that light left (the evidence model) |
| Messages between other worlds | Only those beamed or broadcast towards the ship, as they arrive |
| What a gift did | What the ship sees on arrival (the arrival report), in later light, or in answers |
| The gift multipliers' effect on this receiver | The **spread** of outcomes the ship can foresee (below) |

**The informed uncertainty on a gift card (D-21).** Before the key the card shows, from the ship's own knowledge (the D-187 knowledge model, never the truth):

- what the ship knows of the receiver: how old its light is, what was seen, whether the ship has been there, whether a primer was exchanged;
- the ship's estimate of each outcome by the time an answer could come back: still there, flourishing, ended in ecocide, transcended, silent. **As a range**, from the ship's spread over the universes it still considers possible and over the receiver's unseen temperament. A world the ship has visited and spoken with gets a narrow range; a world seen only as old light gets a wide one. That is the whole of "riskier the less you know": no extra risk factor is invented;
- the earliest an answer could reach the ship on its announced plan, on both clocks;
- what it costs the ship now: `signal` and `power`, crew consent (inner-shapes-outer §2), and anything the ship gives up by giving it away (an advantage over a rival, for example).

### 2.7 Cost, determinism and replay

- Pure and strict-VM clean, like the rest of the kernel. All draws are keyed by the run seed, the node and the message id; a replay of the same inputs gives the same web, byte for byte (the loop's `loop-parity` and `loop-replay-test`).
- The web is stepped only when the kernel moves time, and only for nodes that have joined it.
- AI words (a world's reply in its own voice) are recorded inputs (D-7), as the loop's voices are already (A2).

### 2.8 Reused, not duplicated

| Needed | Already canon or built | New in L3 |
|---|---|---|
| A world's history and endings | `sunholo/worlds` `history`, `propagate` (rates) | The gift multipliers on those rates |
| Light-travel geometry | `sunholo/observe` `lightcone`; `sim/earth_link.ail` | Messages between worlds, broadcasts |
| What the ship believes | The loop's `knowledge.ail` (D-187) | Outcome ranges on the gift card |
| Who aboard consents | inner-shapes-outer §2; the loop's crew cards (L2) | Gift cards raised by the crew |
| What can be exchanged | contact-console §6; bubble-resources §4b | The knowledge items list (§3.3) as data |
| A world's society | civ-mirror (later) | The statistical node (§2.1) with the same interface |
| Relationships, delivery, authority | `sunholo/social_dynamics` (deliveries, appraisal, authority seams) | Only if the statistical node proves too thin; not in L3a |

---

## 3. Seed and return

> *"give a civ technology, go on relativistic flight and come back in 2000 years to see if they used that tech to develop something we can use."* (Mark, 2026-12-14)

### 3.1 What can be given

**Information only, as light** (D-11): designs, mathematics, the Archive's knowledge, maps, philosophies, warnings. The receiver builds with its own matter, on its own schedule, by its own values. The ship gives nothing it then lacks (information is copied, not handed over), but it can give away an advantage: a world that gets the drive may reach Earth first (Earth Contact: Emergent), or reach the ship's other friends.

How much: D-191 says any size. In practice the gift is a **bundle of knowledge items** (§3.3), from one item to the whole Archive. A bigger bundle moves more odds at once (§2.3) and is harder to foresee.

From where: in-system (the ship is there; light-lag of hours; a primer can be exchanged; the gift card's range is narrowest), or **from afar** (beamed to a charted world; the receiver must decode it alone; the range is wide).

### 3.2 The relativity lever

The ship's time dilation is what makes the move possible. Real kernel numbers (the loop lab's three burn profiles, priced by `strategy_decisions.burnProfilesForTarget` on `sunholo/relativity`, m_eff 1 kg; Conserve Mass cruises at γ 2.3, Standard Cruise at γ 7.1, Relativistic Push at γ 148; one leg each way, so an out-and-back is twice these):

| One way | Relativistic Push | Standard Cruise | Conserve Mass |
|---|---|---|---|
| 8.6 ly (Sirius) | 0.06 ship y · 8.6 Earth y · 75 kg | 1.23 · 8.7 · 8 kg | 4.12 · 9.5 · 4 kg |
| 100 ly | 0.68 · 100.0 · 747 kg | 14.25 · 101.0 · 40 kg | 47.9 · 110.9 · 13 kg |
| 500 ly | 3.38 · 500.0 · 3,690 kg | 71.25 · 505.1 · 180 kg | 239.5 · 554.4 · 55 kg |
| 1,000 ly | 6.76 · 1,000.0 · 7,368 kg | 142.5 · 1,010.1 · 354 kg | 479 · 1,108.8 · 107 kg |

So, out and back at Relativistic Push:

- **2,000 Earth years for about 13.5 ship years and about 14.7 t** of the 50 t of free mass (D-75, D-189);
- **1,000 Earth years for about 6.8 ship years and 7.4 t**;
- **200 Earth years for about 1.4 ship years and 1.5 t.**

Standard Cruise makes the same 2,000 years cost about 285 ship years: impossible within a life. **Waiting at rest is one to one**: 2,000 years of waiting is 2,000 crew years. Only the fastest burn turns millennia into a decade, and it is paid in mass, which is also children and reach (RES-43). The loop need not be empty: the ship can fly a chain of other worlds and come back.

**It need not even come back.** A grateful world can beam what it built to wherever the ship said it would be (2026-10-27: aim only at plans heard). Telling a world your route is itself a gift, and a risk.

### 3.3 What can come back

What the ship can use is information it cannot develop itself. Mapped to canon (bubble-resources §4b and contact-console §6):

| Knowledge item | Canon row | What it does for the ship | Why the ship can't just work it out |
|---|---|---|---|
| Hot radiators, radiator coatings | §4b Household, "Hot radiators" | More `heat` headroom; basking pays more | Materials science needs industry and centuries |
| Dense energy storage | §4b Energy, "Antimatter storage" | Stores basked or beamed energy | Very low production efficiency; a civilisation-scale project |
| Hot-gas maps | §4b Drag | Routes through 0.005 cm⁻³: travel ~20× cheaper | "Maps come from civilisations" |
| Beamed boosts | §4b Energy | They pay for a departure with their lasers | Needs their lasers, and their goodwill when the ship next passes |
| Electro-food, brine membranes, low-neutron fusion | §4b Household | Efficiencies: the main reward (inner-shapes-outer decision 5) | The ship can study biology (§4.1) but not industrialise it |
| Instruments: larger apertures, lens relays towards Sol | contact-console §6; 2026-10-27 "apertures larger as blueprints from worlds" | See further; hear Earth better | Big apertures and relays are built outside, where the ship cannot build |
| Wall shaping, a lighter pocket | §4b Drag, Drive (spire) | Drag ÷16 at a 10° point; stops 10× cheaper | **Spire knowledge**: no world can give it unless the spire mystery allows (OQ-W8) |
| Salvation-path pieces | premise §3 | Stellar engineering, GR physics, evacuation logistics | Each needs a civilisation that works on it for centuries (§9) |
| Philosophies | inner-shapes-outer §3 | Reshape the crew | Only another people can hold them |

What comes back can also be **news**: a world you gave fusion to burned its biosphere; one you warned survived. That arrives as a crew event, and as grief.

### 3.4 What can happen in 2,000 years

From the worlds model, a technological world whose lifetime is L, met at a random point in it, ends within the next T years with chance min(1, T/L):

| L (the universe's) | Ends within 2,000 years |
|---|---|
| 1,000 years | certain |
| 10,000 years | 20 % |
| 100,000 years (the canon median, LW-10) | 2 % |
| 1,000,000 years | 0.2 % |

The ship does not know L; its knowledge model weighs the literature's range (100 to 10⁸ years) by what it has seen (D-187), and the card shows its estimate. When the world ends: collapse leaves remnants, ecocide leaves a dead biosphere and a warning, transcendence leaves faint traces. Gifts move those odds (§2.3), so the outcomes on return are:

| On return | From the model | What the ship finds |
|---|---|---|
| **Flourished, and paid it back** | Still technological; temperament open; trust kept | Answers waiting on the plan's beam; new knowledge items (§3.3); perhaps a beamed boost |
| **Misused it** | Ecocide, sooner because of what was given (energy, industry) | A dead biosphere and their last broadcasts, some about the ship |
| **Forgot or mythologised the ship** | Still technological; trust decayed over generations, or the gift entered myth (Wanderer Mythology) | The ship is a legend, a religion or a lie; they may not believe it is the same ship |
| **Turned hostile** | Temperament wary; a rival they learned of through the ship's maps | They refuse, or warn others against the ship |
| **Transcended** | The 0.10 share, perhaps sooner with what was given | Faint high-energy traces; nobody to ask |
| **Gone** | Collapse; traces fade over 10³ to 10⁷ years (LW-37, LW-38, Design) | Ruins under a quiet sky |
| **Never got it** | They had ended, or not yet decoded the primer, when it arrived | Nothing changed; the gift is still on its way past them |

### 3.5 The decision

- **Informed (D-21).** The card (§2.6) shows, before the key: the bundle, the receiver as the ship knows it, the ranges of outcomes by the earliest return, the out-and-back costs of the burns that could take the ship back (both clocks, mass), and the crew's positions.
- **Final (Choices Are Final).** A gift sent cannot be recalled. The ship sees its consequences only in light, by answers, or by going back.
- **Uncertain.** The payoff is a range; the realised one is drawn from the hidden history and seeded rules.
- **Situational.** A long-lived, open world near the ship's route is a different gift from a young one seen in 900-year-old light.

### 3.6 Ethics and the crew

- **Who decides.** The captain gives; the crew can refuse to share (inner-shapes-outer §2), and a crew member can send what the captain forbade, close to mutiny (contact-console decision 2).
- **The crew's views come as cards** (the loop's L2 crew cards): the engineer who wants the drive kept, the medic who wants the household items shared, the counsellor grieving a world the ship's last gift may have killed. Each option shows who it calms or loses before the key.
- **The Archive's caution.** The Archive teaches the real history behind each risk (the standing order of 2026-10-28): energy that outruns governance, contact that breaks isolated peoples, the length bias that makes long-lived worlds the ones you meet. It stays in-world and is unreliable on purpose (archive-voice.md).
- **No judgment.** The chronicle reports what followed; giving and withholding are both valid.

---

## 4. Contact payoffs by kind of world

What a player can learn or do at each kind of world, extending contact-console §3:

| World | From orbit (light in) | By landing (§5) | By message | By waiting for an answer |
|---|---|---|---|---|
| **Microbial, complex** | Study the biosphere (§4.1): household efficiencies | Little more than orbit gives; the crew see it close | Nobody to read it | Nothing answers |
| **Pre-technological** | Watch their culture; learn their gestures and signs over years | **The limit of intimacy**: be seen, show images, gestures, music by light. Myth, fear, science or schism follow (Wanderer Mythology) | They have no receiver; a light display is the only message | Their reaction, seen in later light or on return. A gift can hasten their technology (§2.3), and their ecocide |
| **Technological** | Leakage, their own broadcasts; a primer in weeks | Face to face at the wall, if they can reach it (§5.2): the deepest cultural exchange | Blueprints, maps, philosophies, warnings, favours, any size (D-191) | Answers on the ship's announced route; knowledge items (§3.3); news of what they did with what they got |
| **Remnant** | Their ruins and any beacon still running; a decoded archive | Seeing the ruins close; nobody to see you | Nobody answers; a beacon may still be recording | Nothing, unless another world inherited their archive |
| **Transcended** | Faint high-energy traces | Nothing visible to show yourself to | Unknown whether anything listens (OQ-W9) | Possibly nothing, ever |
| **Ecocide** | A dead or dying biosphere: the warning written in its air | Survivors, if any; showing yourself to the last of a people | Survivors may still listen | Their last broadcasts; their warning carried to others is itself a gift |

### 4.1 Study the biosphere (D-190; being built on the game's `loop/study`)

At a world whose arrival confirmed life, the captain can stay in orbit to study it: `g` a year, `G` ten years. Only light crosses, never samples. What is learned improves the household: water recovered from the brine pool, and garden yield (light to food). It follows diminishing returns that differ by kind of life (microbial, complex, remnant), and building it costs the ship's own free mass (the blueprints rule). Both clocks run as in a wait; the crew live through it. It is the first, one-way edge of the web: the ship learns, and the world never knows. Landing and contact build on it.

---

## 5. Landing: the limit of intimacy (D-190)

### 5.1 The physics, claim by claim

| Claim | Holds? | Source (HB = `higgs-bubble.md`) |
|---|---|---|
| The wall reflects air and ground: nothing massive passes either way | Yes | `higgs-bubble.md` §2 property 1; §5 (the wall is an elastic mirror) |
| No sound crosses the wall | Yes: sound is moving air, and air molecules reflect | HB §2 property 1 |
| No touch, no gift, no infection, either way | Yes. Contamination ethics (2025-12-02) is answered absolutely: nothing can cross | HB §2 property 1, HB §8 |
| Light crosses both ways: they see the crew, the crew see them | Yes | HB §2 property 1, HB §7 |
| Neutrinos cross | Yes, and change nothing at a landing | HB §2 property 1 |
| The crew feel nothing of the world: not its gravity, its quakes or its winds | Yes: the pocket's acceleration is not felt inside; the generator keeps its own 1 g | HB §2 property 3 |
| Tides are not shielded | True, and negligible: an Earth-like world's tide across 100 m is 3 × 10⁻⁵ g | HB §9, a_tide = 2GML/r³ |
| A hand on the outside of the wall meets a hard, frictionless surface that is neither warm nor cold | Follows from elastic reflection: no energy exchanged, so no heat flows | HB §5 |
| Hover power comes from m_eff | Partly: hovering against gravity costs m_eff·a·c (HB §10), but **in an atmosphere buoyancy dominates**, and buoyancy does not depend on m_eff (§5.2) | HB §10; Archimedes |

### 5.2 What the bubble does at a world (new physics, for a ruling)

**The bubble is a 200 m balloon.** It displaces 4.19 × 10⁶ m³. At an Earth-like sea level that is 5,131 t of air: a buoyant force of 5.0 × 10⁷ N. Its weight is m_eff g (taking gravitational mass equal to inertial, as the basking finding in the game's loop-lab §1.4 already does). So:

- **At m_eff 1 kg it floats at the edge of space,** about 105 km up in an Earth-like atmosphere, where the air is thin enough (2.4 × 10⁻⁷ kg/m³) to weigh what it does.
- **Even at its true mass it floats.** If m_eff could be raised to the ship's own contents, about 200 t (bubble-resources §4a), it would float where the air is 0.048 kg/m³: **about 24 km up** on an Earth-like world. From the ground it would be **0.48° across, about the size of the full Moon**, drifting with the high winds: holding station against a 20 m/s wind would cost about 35 kg of mass-energy a day.
- **The drive cannot hold it down.** Its largest force at m_eff 1 kg is 7.4 × 10⁶ N, a seventh of sea-level buoyancy. Holding a 200 t pocket at sea level with light would take 14.5 PW, about 14 t of the ship a day, and point a beam brighter than any weapon into their sky.
- **On thin-aired or airless worlds it can rest on the ground.** A Mars-like surface (0.020 kg/m³) displaces only 84 t, so a pocket at its true mass would settle and sit on the ground. There the inhabitants could walk up to the wall, and a crew member inside could put a hand to the same wall: the limit of intimacy, literally.
- **On worlds with dense air** (Titan-like, 5.4 kg/m³) it floats higher still.
- **Heat.** In space the radiators shed at most 57.7 MW at 300 K (RES-3). Inside an atmosphere they radiate against a warm world: against 250 K surroundings only about 30 MW. Sunlight on the cross-section adds up to 43 MW in daylight. **A landed ship must shade itself by day or warm up**, and the household's 8 MW (RES-9) still has to go.
- **Arrival and departure.** Coming down is free: shed orbital speed above the air (the photon cost of 7.8 km/s on 1 kg is negligible), then sink by raising m_eff, if that is allowed. Leaving is free too: lower m_eff and it rises like a released balloon, at roughly 100 m/s, with no beam. **The drive must never fire towards them:** a Relativistic Push boost at m_eff 1 kg radiates 5.1 × 10¹⁷ J, about 120 megatons, as a beam (HB-35 scale). This applies at every inhabited system, not only at landings (OQ-W3).

These numbers are a spike (an independent calculation, not tracked), ready to become HB check values if Mark rules for them.

### 5.3 What can be exchanged

Everything that light can carry, both ways:

- **images, writing, gesture, faces**: the people themselves, seen through the wall;
- **music by light**: the inhabitants can watch the crew play, and never hear it. (They could: §5.6, item 4);
- **mathematics** first, as every real interstellar message has done (contact-console §4);
- **the ship's Archive, shared as light**: pictures of Earth, its history, its doom, the worlds the ship has seen;
- **radio** with a technological people: radio is light, so the wall passes it.

### 5.4 Effects on both sides

| On them | On the crew |
|---|---|
| A culture changed by a sight it never expected: worship, fear, science, schism, indifference (Wanderer Mythology; no canonical reaction) | The deepest contact they will ever have, and its limit: they can see people and never touch them |
| A gift of knowledge that is the ship's own choice; anything said can't be unsaid | Cohesion, wonder, grief, argument: who wanted to land, who refused |
| Being the only people who saw the ship close | Being worshipped, feared or ignored, and carrying that away |
| A pre-technological people's lead to technology may shorten (§2.3), for better or worse | Some may ask to stay. Nobody can leave the bubble (§9) |

### 5.5 Costs

- **Time:** a landing is a rest; both clocks run, the crew live through it (cards, births).
- **Mass:** coming down and going up cost almost nothing if m_eff may be tuned; station-keeping against wind costs tens of kilograms a day; any drive hold near the ground is ruinous (§5.2).
- **Heat:** daylight landings need shade.
- **Drama:** the decision to land is the crew's as much as the captain's, and its effect on a people is final.

### 5.6 Physics questions for a ruling

1. **May m_eff be raised at rest, and how far?** (a) Only up to the ship's true contents, about 200 t: the bubble floats about 24 km up on Earth-like worlds and rests only on thin-aired or airless ones. (b) Without limit: it can rest anywhere. (c) Not at all: it floats at the edge of space everywhere. And does retuning cost anything? (The basking finding, loop-lab §1.4 item 4, asks the same.)
2. **Is gravitational mass equal to m_eff?** The equivalence principle says yes; canon says only "inertial".
3. **Heat inside an atmosphere:** accept the reduced ceiling and the daylight load as above.
4. **Sound by light.** Modulated light absorbed by air or a surface makes sound outside (the photoacoustic effect: Bell's photophone, 1880; audible speech delivered by a laser through water-vapour absorption, Sullenberger et al. 2019, *Optics Letters*). A laser bounced off a vibrating surface outside lets the crew hear them (laser vibrometry). So, by light alone, **the two peoples could hear each other's voices**, while still never touching. Is that inside "the limit of intimacy"? Recommendation: yes, as a ship capability built from a blueprint, because it is real physics and it deepens the scene without breaking the wall.
5. **Can the wall be held from outside?** A net thrown over the wall by a technological people could moor the bubble lower than it floats. Physics allows it; does canon?

---

## 6. Other travellers: the ship's lead is a starting condition (D-191, amended)

> *"we are the only traveller at the start of the game fast enough - it may be worlds develop their own ships as well"* (Mark, 2026-12-14)

### 6.1 What canon says about how a bubble comes to be

- **Option (c)** (design-decisions, "[2026-10-27] Earth Aims Only at Plans It Has Heard; Bubbles Form Only in an Ergosphere"; premise §1): humans designed the bubble and the design can be taught, but **a stable bubble forms only inside the ergosphere of a spinning black hole**; every attempt elsewhere collapses. The ship's bubble formed in the rogue black hole's ergosphere on the maiden voyage: the one hole is "forge, doom and door". A world can build a bubble only with the design **and** a reachable spinning black hole.
- **The spire is the unreplicable part** (spire-mystery.md, "What the Spire IS", amended 2026-10-27): it holds the ship's bubble together across crossings between universes and resets it at a run's end. Other bubbles have no spire, so they cannot cross or loop.
- **Worlds can learn sub-light travel and AI probes** from the ship's blueprints and maps (same decision). Launch Order = Arrival Order (2025-12-02, amended): worlds without a bubble travel sub-light, so their arrival order depends on launch time and speed. "Sub-light worlds are slow", but a ship or probe from a near world can still reach Earth inside the doom window, and every such arrival traces back to what the ship gave (D-71).

### 6.2 How plausible it is that others build a bubble: the physics

**Tides are not shielded** (`higgs-bubble.md` §9), and an ergosphere reaches the horizon at the poles and r = 2GM/c² (one Schwarzschild radius) at the equator, for any spin. So whatever sits inside a bubble while it forms feels the hole's tide at about one r_s:

| Hole | Tide across 100 m at about 1 r_s | Source |
|---|---|---|
| Gaia BH1, 9.62 M☉ (and the rogue hole, ~10 M☉) | about 10⁹ g | HB-72 (1.14 × 10⁶ g at 10 r_s) × 10³, since the tide falls as k⁻³ |
| 1,000 M☉ | about 10⁵ g | HB-78 × 10³ |
| Sgr A*, 4.3 × 10⁶ M☉ | about 0.006 g | HB-84 × 10³ |
| Smallest hole whose ergosphere tide is ≤ 0.1 g | about 1.0 × 10⁶ M☉ | HB-87 (1.97 × 10⁵ M☉ at 3 r_s) × 3^1.5 |

**The finding, and what it does not change.** Canon is fixed, and this sketch keeps it. A bubble forms only in an ergosphere, and the rogue hole was the ship's forge, Earth's doom and the door between runs (premise §1; design-decisions 2026-10-27; D-192 builds it into the loop lab). The physics question is narrower. Whatever sat inside the ship while its bubble formed was at about one r_s from a hole of about 10 M☉, so it felt about 10⁹ g across the hull, and HB §9 says a forming bubble does not shield that. How the ship came to be there is already "part of the spire mystery" (premise §1). **Who else can forge at a stellar-mass hole is Mark's ruling (OQ-W16).** Each option keeps the rogue hole as the ship's forge.

| Option | What it says | Canon | What follows for Earth and the worlds |
|---|---|---|---|
| **(a) The spire carried the ship through** | Forming is a pure-physics event that only a supermassive ergosphere makes survivable: ≳10⁶ M☉, which in the Milky Way means Sgr A*, 27,000 ly from Sol (HB-11). The crew survived at the rogue hole because of the spire, one more clue that the spire is not of this universe (premise §4) | Kept. "The design can be taught" stays true, but a taught design is usable only at Sgr A* | Sub-light ships and probes everywhere; a bubble ship needs a pilgrimage to the Galactic Centre, far beyond N |
| **(b) An uncrewed seed** | The tidal stress scales with size. Across 1 cm at one r_s the tide is about 10⁵ g, and a steel part 1 cm long then feels a stress of about ρaL ≈ 8 × 10⁷ Pa, below steel's yield (about 2.5 × 10⁸ Pa). A centimetre-scale generator could survive forming in the rogue hole's ergosphere with no one aboard. That only helps if a formed bubble can then be grown, which `higgs-bubble.md` does not cover: a new property, Design until ruled | Kept, if growing is ruled | Earth, and anyone who reaches a stellar-mass hole, could forge bubbles near home: a second bubble ship becomes possible within the run. The ship's edge is then its generator (OQ-W17) and its crew |
| **(c) A documented departure** | A forming bubble shields its interior from the tide: an exception to HB §9 during formation, labelled under D-187, with (a) as the pure option | Kept, but the physics spec changes | As (b), with crews aboard |

Mark chooses; the sketch does not default. L3f takes the forge rule as one data row, so it works under any option. The salvation paths (§9) do not depend on the choice either, because no bubble can push anything big: a force F costs F·c of power (HB §10). Only evacuation changes, since bubble arks exist only under (b) or (c).

The consequences under (a):

- **Earth cannot forge more bubbles at the rogue hole near Sol**, and no world can at any stellar-mass hole. Earth and the worlds get sub-light ships and probes.
- **Within one run, other bubble ships are very rare.** A world 1,000 ly from Sol and 26,000 ly from Sgr A* needs centuries to millennia to build a sub-light ship, then tens of thousands of years to reach the centre at a few tenths of c. That is longer than Earth's whole clock: N is 10,000 to 24,000 years in the loop lab (D-192). Only worlds near the centre plausibly fly a bubble within the run, and their light reaches the ship late or never.
- **Even then they fly slower.** If the generator that turns interior mass into drive light at 100 % is part of the spire's mystery (bubble-resources §4: "the only machine aboard that nobody understands"), a spire-less bubble runs its drive on fusion, and bubble-resources' own findings bind it: a thermal photon drive holds at most γβ ≈ 14 (2,000 K radiators) to 48 (tungsten's melting point) against 0.1 cm⁻³ (RES-31, RES-33), against the ship's γ 148 at Push. The drag alone costs about 0.7 kg of mass-energy per light-year at γβ 14 (RES-36 scaled), which is about 180 kg of deuterium (catalysed D–D, RES-15): roughly 250 times more fuel per light-year than the ship spends in mass. (OQ-W17 asks whether the generator is the bubble's or the spire's.)

So the ship's lead is long but not permanent. Under (a), **sub-light ships and probes are the common rivals and partners, and another bubble ship is the rare, late, enormous event**. Under (b) or (c), Earth's own second bubble ship is a possible event within the run, and a slower one if OQ-W17 keeps the generator the spire's.

### 6.3 What other ships do to the web

| Other traveller | Where it comes from | What it does to the web | Design values |
|---|---|---|---|
| **AI probes** (laser sails, ~0.1–0.2c, gram to tonne) | A technological world, by its own route or from the ship's blueprints | Couriers and builders: carry nothing faster than light, but can build **relays** and **lens relays** (signals-and-instruments, dark-lenses) at other stars, and become new listening posts | Speed and range within the literature's sail and fusion concepts; the launch chance per world |
| **Sub-light crewed or seed ships** (~0.05–0.1c) | A world with the drive knowledge and the will | **New nodes**: a settlement is a new world in the web, centuries later. May arrive at Earth (Earth Contact: Emergent) or at worlds the ship favoured | Launch chance and target choice by temperament (§2.4) |
| **Another bubble ship** | A world that reached a survivable ergosphere with the design (§6.2) | A second moving node: a rival, a partner, a courier or a threat. It can see the web come together too, and the ship's unique position ends | Whether it can exist at all (OQ-W16), its drive limits (OQ-W17) |

Their roles are not fixed: by temperament and by what they received, they may be **rivals** (racing the ship to a world or to Earth), **partners** (relaying for the ship, carrying its gifts, beaming it boosts), **couriers** (physically moving a web that light already connects, by building relays and settling) or **threats** (to worlds the ship favoured, to Earth). Wanderer Mythology applies to them too: no canonical reaction.

### 6.4 How the ship learns of them

Only by light, by answers, and by meeting them (D-68):

- **their home's light:** leakage and broadcasts about launches, decades to centuries old;
- **launch beams and exhausts:** a laser-sail launch array or a fusion exhaust is bright along its line; seen if the ship is near that line;
- **a bubble ship's signatures** (`higgs-bubble.md` §4–§6): its boost and brake are a collimated photon pulse of m_eff c² φ (about 5 × 10¹⁷ J at γ 148 for 1 kg; seen only near the beam's line); its plume is ultra-relativistic reflected protons (HB-59, HB-60), which magnetic fields scramble, so it reads as an unexplained cosmic-ray excess, not a direction; its boundary glow is faint (HB-95 to HB-99), seen only close;
- **encounters:** at a world both reach; the arrival report says who was there before the ship;
- **messages from them**, beamed at the ship's announced route if they know it.

### 6.5 The decisions this creates

| Decision | Informed (D-21) | Incommensurable | Situational | Not dominant because |
|---|---|---|---|---|
| **Share the drive** (sub-light ships, probes; the bubble design) | The card shows what the ship knows of them, the black holes in their reach (§6.2), and how long a ship would take them | Their reach and survival vs the ship's unique position vs Earth's safety | Their temperament, distance to Sgr A*, distance to Earth | The biggest, riskiest gift: it can save Earth (a fleet for evacuation) or doom a rival's neighbours |
| **Race** | Both clocks and mass for the ship's burns vs their launch and speed as known | Ship years and tonnes vs being first | Who launched when (Launch Order) | Racing costs the mass that is also children and reach |
| **Ally** | What they offered, what their light shows of them | Shared reach vs dependence | Their trust, their temperament | An ally may become a rival generations later |
| **Warn others about a traveller** | What the ship has seen of it, and how old that light is | Others' safety vs the traveller's trust | Light-lag to each world | A warning can start the conflict it fears |

**Design values here** (each labelled, never tuned to a target): the chance a technological world launches probes or ships on its own per millennium; their speeds within the literature's concepts; the chance of a bubble ship given the design and a survivable ergosphere in reach. **Pure option:** no world launches anything without the ship's knowledge; only the ship travels.

---

## 7. Play styles, personas and the decisions they create

### 7.1 Five valid arcs (The Game Doesn't Judge)

| Style | What the player does | The web it makes |
|---|---|---|
| **Facilitator** | Carries and relays: introduces worlds to each other, passes maps, keeps answering | A connected web, many edges not through the ship; slow; the ship spends its time travelling between others |
| **Observer** | Watches, studies, gives nothing | The counterfactual web: what the galaxy does without the ship (only Earth's own sending and natural contact) |
| **Broadcaster** | Sends everything to everyone | Fast, wide, uncontrolled; the most variance: flourishing and ecocide both |
| **Patron** | Favours a few: seeds, returns, deepens trust | Deep, narrow bonds; payback from a few worlds; others left alone, or jealous |
| **Steerer** | Chooses what each world learns to push it one way: withholds, warns, sends philosophies | A web shaped to the captain's ends: Earth's salvation, or a world's survival, or its rivals' |

### 7.2 Persona illumination (gate 7, MAP-Elites)

Each style is a loop-lab bot persona. The sweep illuminates the space of webs on two **behaviour descriptors**, not a score:

- **breadth**: how many worlds the web reached;
- **ship's share**: the fraction of its edges that went through the ship.

Other facts are recorded per run (worlds still technological at the end, ecocides that followed a gift, knowledge items at Earth, the ship's payback), but none is a fitness to maximise. The check is that **each persona lands in a different region of the map with a viable run** (no soft-lock, an ending reached), and that no region is empty because one style dominates. The pathology guardrails flag a gift that always pays, a world kind nobody ever gives to, or a style that never reaches an ending.

### 7.3 The decisions, against Meier/Johnson

| Decision | Informed (D-21) | Incommensurable | Situational | Not dominant because |
|---|---|---|---|---|
| **Give or withhold** | Outcome ranges on the card | Their future vs the ship's advantage vs crew trust | The receiver's state and temperament as known | Giving can kill a world; withholding gets nothing back |
| **What to give** (energy, efficiency, drive, maps, philosophy) | Each item's direction shown | Payback vs their ecocide risk vs who else they reach | Their biosphere, their neighbours | Each item moves different odds the wrong way somewhere |
| **To whom: one, some, all** | Range width per receiver | Depth vs breadth | Who is near, who is old light | Broadcast is cheap and blind; patronage is deep and narrow |
| **From afar or in person** | Range narrows when the ship is there | Ship years and mass vs certainty | Distance, route | Going there costs years and tonnes |
| **Seed and return** | Both clocks and mass of the burns back; ranges at return | 13.5 ship years and 14.7 t vs 2,000 years of their development | L, temperament, distance | The world may be gone; the mass was children and reach |
| **Land or stay in orbit** | The physics of §5.2 for this world | Intimacy and culture vs heat, mass, their stability | World kind and air | Landing can make a religion or a war |
| **Relay or keep a world's message** | What it says, who it reaches | The web's growth vs the ship's role | Who can hear whom | Relaying can start a rivalry |
| **Tell Earth, or a world, about the other** | Light-lag to both | Earth's salvation vs their safety | Earth's time left | Others may reach Earth first |

---

## 8. What the player sees

**Visual first, words last** (standing order 2026-10-28).

- **The web panel** (TUI first; key to be chosen with the action bar, `@` proposed): every world the ship knows of, by distance, each with **the age of its newest light**, its last known state and its trust; lines for messages: what the ship sent (with "arrives" and "earliest answer" on both clocks), what it heard, and what it saw other worlds send. **Only the ship's own knowledge, light-delayed** (D-68): a world drawn as flourishing may have been dead for centuries. A light-cone strip under each world shows sent, arrived and heard on the Earth clock.
- **The gift card** (§2.6): the bundle, the receiver as known, the outcome ranges, the earliest answer, the costs, the crew's positions.
- **The chronicle at the end** (endgame-legacy, extended): the web as it really was, revealed like the universe is today; **the counterfactual web** (the same seed with the ship's messages removed, cheap because it is deterministic; endgame-legacy's "Counterfactual Simulation"); each world's fate and the messages that touched it; Earth's fate and the pieces that reached it; and the ship's part, as facts. endgame-legacy's six "victories" (Shepherd, Gardener, Unifier, Witness, Founder, Prometheus) become **lenses on those facts, never scores** (OQ-W10).

## 9. Salvation paths: goals inside the web (D-192)

### 9.1 The opening and Earth's clock (built elsewhere; referenced here, not redesigned)

D-192 (Mark, attended 2026-12-14: *"lets add the black hole"*) brings canon's rogue black hole into the loop lab. Another agent is building it on the game branch `loop/rogue-hole`:

- the run opens with the ship emerging from the hole a few light-years from Sol (premise §1);
- Earth's clock is N = 10,000 to 24,000 Earth years, a difficulty chosen at new game (earth-fate-home §1);
- the hole is a destination and the best lens in reach;
- Earth's fate at N follows earth-fate-home §2, so far with no salvation paths.

This section drafts those paths and nothing else. It takes the opening, N, the hole's mass (about 10 M☉), its speed and the hidden pass distance q from that branch.

Two numbers shape every path:

- **The time left, T = N − t.** Every path races N, and most get dearer as T shrinks.
- **The pass distance q.** It is hidden: a world-gen draw (earth-fate §2). In the impulse approximation the tidal kick on Earth goes as 1/q² (premise §1). The ship and Earth see only an **estimate band** that narrows as they observe. Three things narrow it:
  - the ship's records of the emergence;
  - its lens looks at the hole (D-192);
  - Earth's astrometry, once Earth has been told where to look (premise §1, "How the black hole is seen").

**The hole's speed matters to every number below.** A hole a few light-years away that arrives in 10,000 to 24,000 years moves at roughly 30 to 100 km/s; at 45 km/s it is 1.5 to 3.6 ly away (premise §1). Premise §2's slow hole (12 km/s, 4 ly) belonged to the 100,000-year clock. The figures below therefore use premise §1's 45 km/s impulse values and are labelled as such. If `loop/rogue-hole` settles on a slow hole, two things change (OQ-W26):

- the kick table must be integrated, not taken from the impulse approximation;
- the Sun's gravitational focusing of the hole's path (2GM/v² ≈ 135 AU at 12 km/s) has to be added.

### 9.2 What a path is in the web

A salvation path is a **goal made of pieces**. A piece is either knowledge that some node holds (a technique, a design, a measurement of the hole) or work that someone builds. Only a path that completes before N changes the fate (earth-fate §2):

- rules 1 to 3 give Saved, or Captured for the Sargasso path;
- rule 4 says a path that is only partly done can still shift q.

Six rules hold for every path.

1. **Earth aims only at plans it has heard** (Earth link canon). Earth builds a path only once its knowledge pieces have reached Sol. A piece can arrive in four ways: the ship's beam, the ship's own return, a world beaming Sol directly, or a relay. A piece sent at time t from d light-years away arrives at t + d.
2. **The deadline is a light-cone deadline.** Take a path whose work needs a build time B and then a run time R, both in Earth years. Earth must hear its last knowledge piece by **t_hear ≤ N − B − R**. A ship d_ship light-years from Sol must therefore send that piece by t_hear − d_ship. The path card shows both dates as bands, because q's uncertainty moves R.
3. **The ship cannot see Earth's progress directly** (D-68). It knows what it sent and when that could have arrived. It learns that Earth heard a piece, and started building, only from Earth's reply, at the earliest 2 d_ship after sending. Earth reports by its seeded rule (§2.5).
4. **Pieces come from kinds of world** (the table below; Design values).
5. **The ship cannot push anything big.** Any force F from the bubble costs F·c of power (HB §10: P = m_eff a c with F = m_eff a). Holding 1 kN costs 300 GW, and the paths below need impulses of 10²⁸ to 10³² N·s. The ship's work is information: it finds pieces, carries and beams them, measures the hole, and recruits worlds and their ships.
6. **"Earth solved it without you"** uses the same machinery. Through its own sending (§2.5), Earth can assemble a path from pieces that worlds beam to it directly.

| Kind of world (§4) | What it can hold for a path | How the ship gets it | Limits |
|---|---|---|---|
| Technological | Techniques: stellar engines, planetary engines, fusion at scale, gravitational physics. It may also send probes or ships towards Sol (§6) | Contact, a gift exchange, an answer to a request; or the world beams Sol itself once it knows of Earth | It can end (rate 1/L); whatever it sends arrives at sentT + d |
| Remnant | Designs in ruins and archives, including failed attempts | Study and landing (§4.1, §5) | Nothing more ever comes; often only a partial piece |
| Ecocide | A warning: an engine that failed, a planet moved badly | Study | A warning narrows a card's range; it never completes a piece |
| Transcended | The beaming technique that countering the hole needs (§9.3.3), if anything | Unexplained, one in many (OQ-W9) | It cannot be asked for, only received |
| Pre-technological | Normally nothing within the run. A seeded world (§3) reaches technology after a lead drawn log-uniform from 10⁴ to 10⁵ years | Seed and return | P(lead ≤ 20,000 y) = log₁₀ 2 ≈ 0.30 and P(lead ≤ 10,000 y) = 0. Within N it is a long shot, and the card says so (OQ-W27) |

### 9.3 The four paths

The numbers come from premise §1 and from a throwaway spike (scratch, untracked) that checks its arithmetic; each figure carries its assumptions. Every build time, precision and piece count is a **Design** value.

#### 9.3.1 Move the Sun (premise §3, path 1)

**Physics.** Pushing a pass from 10 AU out to 100 AU (premise §1) means moving the Sun about 90 AU sideways before N.

- Under a constant acceleration a for a run time R, the Sun moves ½aR², so it needs a = 2Δb/R².
  - If R is the whole of N: 2.7 × 10⁻¹⁰ m/s² (N = 10,000) down to 4.7 × 10⁻¹¹ m/s² (N = 24,000).
  - If R is half of N: 1.1 × 10⁻⁹ down to 1.9 × 10⁻¹⁰ m/s².
  - The Sun's final speed is 36 to 170 m/s, and the impulse on the Sun is about 10³² N·s.
- **The planets come along.** The accelerations above are about 10⁷ times smaller than the Sun's pull on Earth (5.9 × 10⁻³ m/s²), so Earth follows the Sun without its orbit being disturbed.
- **Known engines are too slow.** An engine that sends all of the Sun's light one way reaches only L☉/(c M☉) = 6.4 × 10⁻¹³ m/s², and a Shkadov mirror about half of that. That is 70 to 1,700 times short, so premise §1's "orders of magnitude too slow" holds for light-driven engines.
- **One concept is unchecked.** Caplan (2019, *Acta Astronautica* 165, 96–104) proposes a much faster jet engine fed by mass lifted off the Sun. Its acceleration has not been checked against the paper here and is not quoted (OQ-W21). If no known concept reaches 10⁻¹⁰ to 10⁻⁹ m/s², the engine piece is labelled Design: a technique learned from megastructure builders, as premise §3 already says.

**Pieces:**

1. q to within ±20 % (Design). This path forgives error: pushing too far does no harm.
2. The engine technique, from a technological megastructure world; a remnant archive may hold part of it.
3. Earth's build, B = 1,000 to 3,000 years (Design) for a mass-lifting swarm, then the run R.

**When Earth must hear the plan.** Take N = 16,000, B = 2,000 and R = 8,000, which needs a ≈ 4 × 10⁻¹⁰ m/s². Earth must then hear the plan by about Earth year 6,000. Of all the paths this one must be heard earliest, so it rewards contacts near Sol made early in the run.

**What the player sees.** The path card is an engine icon with three slots and a deadline bar. Once the engine runs, each of Earth's reports moves the predicted q band outwards on the card's small orbit diagram.

**How it fails:**

- **The engine piece arrives late.** Late progress still counts. By earth-fate rule 4 it shifts q, which can turn Ejected into Scorched; the card shows the q the path can still reach.
- **The world holding the technique ends** before it answers.
- **Earth does not build.** This depends on its temperament (§2.5).
- **The push conflicts with the Sargasso path** (§9.3.4).

#### 9.3.2 Move Earth (premise §3, path 2)

**Physics.** This path cancels the kick on Earth alone. The kick is 0.9 to 3.9 km/s (3 to 13 % of 29.8 km/s, for passes at about 10 to 20 AU at 45 km/s). That is 5 × 10²⁷ to 2.3 × 10²⁸ N·s of momentum, ten thousand times less than deflecting the hole needs. Earth can apply that Δv in two ways:

- **Aiming in advance, before N.** Earth sets its orbit so that the kick lands it in a habitable one. This has to happen in the last years before the pass, because until the kick the aimed orbit is itself eccentric. A 10 AU pass lasts about 2 years at 45 km/s and about 8 years at 12 km/s. Aiming also needs the kick predicted. The kick goes as q⁻², so knowing q to ±10 % puts the kick within ±20 %; for a 13 % kick that is an error of about 2.6 % of Earth's speed, inside the "few per cent" that brings climate catastrophe. Design value: q to ±10 %.
- **Correcting afterwards, after N.** Earth measures its new orbit and undoes the change. That needs no prediction, but Earth lives on an eccentric orbit while it waits, and earth-fate §2 decides the fate at N (OQ-W22).

**Energy.** Treat Earth as a rocket that uses its own crust as reaction mass.

- At a fusion-class exhaust speed of 10⁶ m/s, 4 km/s burns 2.3 × 10²² kg (a third of the Moon) and about 1.2 × 10³⁴ J, about a year of the Sun's entire output.
- At 10⁵ m/s it burns three Moon masses and a tenth of a solar year.
- Delivering either within a few years before the pass means a power comparable to the Sun's. So the path needs an energy piece (a harvesting swarm) as well as the engine piece.
- The literature's gentle method, repeated asteroid flybys that borrow energy from Jupiter (Korycansky, Laughlin & Adams 2001), was designed for a move lasting a billion years. It is far too slow here.

**Pieces:**

1. q to ±10 %: the ship's lens looks at the hole (D-192) plus Earth's astrometry once it has been told where to look.
2. Two engine techniques from two different worlds: premise §3's "shard-tech combined from several civilisations" (Design).
3. An energy swarm.
4. Earth's build, B = 500 to 2,000 years (Design).

The techniques must arrive by N − B. The measurement can arrive later, but it must reach Earth before the engines fire.

**What the player sees.** Earth's predicted post-pass orbit is drawn as an arc, green inside the habitable band and red outside it. The arc narrows as q is measured, and the pieces sit beside it as icons.

**How it fails:**

- **The measurement is too coarse.** The arc straddles red, and Earth fires anyway and lands Scorched, or holds back.
- **A technique is missing.**
- **The pass is too close.** If q is within a few AU the outcome is chaotic, so the path is closed and the card says so.

#### 9.3.3 Counter the black hole (premise §3, path 3)

**Physics.** Deflecting the hole so the pass moves out by about 90 AU, applied now, needs Δv = Δb/T:

- 18 m/s with 24,000 years left, up to 43 m/s with 10,000 years left;
- an impulse of 3.5 to 8.5 × 10³² N·s on 10 M☉;
- the bill doubles every time the time left halves.

Premise §1's 21 m/s and 4 × 10³² N·s is the same sum for a hole 3 ly away at 45 km/s. Only some ways of supplying that momentum work:

| Lever | What it takes | Verdict |
|---|---|---|
| The bubble ship pushes | F·c of power (HB §10) | No |
| A gravity tractor (a mass held near the hole) | 0.2 to 1.2 Moon masses held 1 AU from the hole for the whole clock. Holding it there takes about 10²¹ N of thrust, roughly a Jupiter mass of propellant at 10⁶ m/s exhaust | No |
| Slingshots (bodies thrown past the hole) | About 4 × 10²⁸ kg turned through 20 km/s, about 22 Jupiter masses | No |
| **One-sided radiation from the hole's own spin** | Momentum p needs energy pc ≈ 10⁴¹ J (2.5 × 10⁴¹ J for N = 10,000). That is about a millionth of the rotational energy of a 10 M☉ hole spinning at a* = 0.9 (about 3 × 10⁴⁷ J). Spin energy can be extracted in principle: the Penrose process, superradiance, Blandford–Znajek jets. But making it all leave one way at about 10³⁰ W (2,000 to 4,000 L☉) for millennia is no known technique | **Energetically possible; the technique is Design** |

So premise §3's "GR technology from civilisations with extreme physics paradigms" is needed in exactly one place, the beaming technique. It is labelled Design, and its pure option is that the path is closed (OQ-W23).

**Pieces:**

1. The beaming technique. It comes from a transcended world, or rarely from a technological one with extreme physics. It can be received, never requested.
2. The hole's trajectory, to aim the push.
3. Builders at the hole. Earth's sub-light ships can reach it, since it is a few light-years from Sol (decades at 0.1c), and so can a helping world's ships (§6).
4. Earth's build, B (Design).

**What the player sees.** The q band, pushed outwards with each report from the hole. This is the only path where any progress at all helps, because it only ever moves q outwards (earth-fate rule 4).

**How it fails:**

- **The technique never comes.** That is most runs.
- **It comes late.** The shift is then only partial.
- **The work is too far from Earth to watch.** Every report from the hole is years old.

The site is also canon's forge and door (premise §1). Working there is a story hook for the spire, nothing more in this sketch.

#### 9.3.4 The Sargasso path (premise §3, path 5)

**Physics.** This path is open only for close passes, with q within a few AU, the chaotic zone of earth-fate §2 rule 4 (Design value: 3 AU). Earth is captured by the hole and kept alive. That takes three things:

- **The capture.** In a close pass the outcome (ejected, captured or scorched) is chaotic: very sensitive to where Earth is and how fast it moves at the encounter. That makes it cheap to steer and dear to know. A small Δv chosen in time (Design: tens to hundreds of m/s) decides which outcome happens, but only if the pass is known well enough to compute it. Design value: q to ±1 % and the timing to days.
- **A survivable orbit.**
  - The orbit must lie beyond the fluid Roche limit, about 2.4 × 10⁶ km (earth-fate §4b). Even there the tide is about 10⁶ times the Moon's.
  - At 0.1 AU it is about 4,600 times the Moon's. Earth is then tidally locked, with a year of 3.7 days.
  - At 1 AU it is about 5 times the Moon's, with a year of 116 days.
  - Making the orbit circular takes km/s: the Move Earth engines.
- **Light.** The hole is dark, and today Earth intercepts 1.7 × 10¹⁷ W of sunlight.
  - Lighting Earth at 1 AU by feeding the hole would need a Sun's worth of light: 4 × 10¹⁰ kg/s accreted at 10 % efficiency, a Ceres every 700 years or so. A hot accretion flow shines in X-rays, not sunlight.
  - A **lantern** aimed only at Earth needs 1.7 × 10¹⁷ W, about 10⁴ times humanity's power today. Deuterium fusion at about 3.5 × 10¹⁴ J/kg burns about 500 kg/s, or 1.6 × 10¹⁰ kg a year. The oceans hold about 5 × 10¹⁶ kg of deuterium, which lasts about three million years, past the epilogue's Year 1,000,000.
  - Design value: "kept alive" means lit by a lantern. A dark Earth living on geothermal heat (4.7 × 10¹³ W) in cities under the ice is the dead-captured pool or a variant of it (OQ-W24).

**Pieces:**

1. The pass measured to ±1 %. This takes many lens looks and a reason for the ship to stay near home.
2. The orbital knowledge to steer a chaotic capture, from a technological or remnant world.
3. The lantern: fusion at scale.
4. The engines that make the orbit circular. These are the same pieces as Move Earth.
5. Earth's build, B, all before N.

**What the player sees.** The card shows three shares, scorched, ejected and captured, for Earth's steering as planned, and they sharpen as the pass is measured. The lantern's piece sits beside them.

**How it fails:**

- **q is too large.** The path is closed: greyed on the card, with the q band beside it.
- **The measurement is too coarse.** The shares never sharpen, and Earth gambles.
- **Deflecting paths spoil it.** Moving the Sun or countering the hole pushes q out of capture range. Earth chooses among the plans it has heard, and the ship's beam can argue for one.
- **The lantern fails later.** This plays out in the epilogue.

### 9.4 The paths side by side

| Path | Open when | What it moves | Key piece from the web | Earth must hear by | Partial progress |
|---|---|---|---|---|---|
| Move the Sun | q beyond the chaotic zone | ~10³² N·s; 10⁻¹⁰ to 10⁻⁹ m/s² for millennia | A stellar-engine technique (megastructure builders) | N − B − R: the earliest of all, thousands of years before N | Shifts q outwards |
| Move Earth | q beyond the chaotic zone | ~10²⁸ N·s; about a solar year of energy within a few years | Two techniques, a swarm, and q to ±10 % | N − B; the measurement may come last | None: all or nothing, and a bad aim gives Scorched |
| Counter the hole | Any q | ~10³² N·s; ~10⁴¹ J sent one way | A gravitational-physics beaming technique (transcended, rare) | As early as possible; the cost doubles as the time halves | Shifts q outwards |
| Sargasso | q within ~3 AU only | A small Δv, exquisite knowledge, and a 1.7 × 10¹⁷ W lantern for ever | The pass to ±1 %, the steering knowledge, a fusion lantern | N − B; the measurement last | None: captured or not |
| Evacuation (path 4) | Always | People: arks and sub-light ships | Destinations from the web; ark designs | Before N, by however many leave | Partial: some people leave |

**Against gate 7.**

- **Informed.** Every card shows the q band, the dates, and who holds each piece as the ship knows it. The hidden q never shows (D-68).
- **Incommensurable currencies.** Lens looks at the hole cost ship years and kilograms near Sol. Techniques mean far contacts, centuries of Earth time, and the trust of the worlds asked.
- **Situational.** q decides which paths are open: a far pass favours the Sun and Earth paths, a close pass the Sargasso and counter paths. N decides the lead times.
- **No dominant path.**
  - Moving the Sun is cheapest when its plan is heard early, but needs a megastructure world near Sol.
  - Moving Earth pulls the ship home to measure, against the far contacts that supply techniques.
  - The Sargasso path fights the deflecting paths.
- **Guardrails** (L3e). A path that completes in most persona runs is a dominant-path pathology; one that never completes across the sweep is dead.

### 9.5 Evacuation, transcendence, and endings away from Sol

The bubble is closed: **nobody can leave it**, ever (D-11). So the voyage cannot end with people stepping onto a world. Besides the four paths above:

| Ending or path | Canon? | How the web carries it |
|---|---|---|
| **Evacuation / diaspora** (path 4; "fail but seed a diaspora") | Yes | Earth builds arks or sub-light ships with knowledge from the web, and the web tells them where to go. Bubble arks only if OQ-W16 allows Earth to forge |
| **Transcend** (path 6) | Yes, undefined | A transcended world's knowledge, if it can be had (OQ-W9) |
| **Earth solved it without you** | Yes | Earth's own sending, and the web it built itself (§9.2, rule 6) |
| **Abandon Earth for galactic life** | Yes | The web is the legacy: the chronicle shows what it became |
| **The ship ends beside a world**: the captain dies, or the society chooses to stay in orbit or floating in a world's sky for good, as neighbours who can never touch | **New** | A permanent rest: the bubble society lives beside a people for generations, a node in their sky. Needs a ruling (OQ-W5) |
| **Humanity by information** (premise's "substrate export"): genomes and culture beamed to a world that chooses to build people from its own matter | **New in detail** | The ship's Archive as the gift of humanity itself, a profound ethical choice for the crew. Needs a ruling (OQ-W6) |
| **Opening the wall** at a world, so people can step out | **New, against canon** | Not offered: the bubble forms only in an ergosphere, so it could never be remade, and the wall is the game's one hand-wave. Recommend no (OQ-W7) |

The run still ends as premise §4 says: the captain's death, a mutiny, or Earth's fate sealed; the spire resets the bubble.

## 10. Does core-pillars.md need a change? (proposal only)

No new pillar. D-191 is already inside **Pillars 2 and 3**: the web's arcs are the "consequences, not morals" of Pillar 2, and its millennia are Pillar 3's loss. Proposed wording only, for Mark: add to Pillar 2's "This means" the line *"Every way of touching the galaxy's web, facilitating, ignoring, broadcasting, favouring or steering, is a valid way to play"*. Nothing in this doc changes the pillars file.

## 11. Open questions

| # | Question | Recommendation |
|---|---|---|
| OQ-W1 | Is giving possible by message from afar, or only after contact in system? | Both (D-191: "from afar"). From afar the receiver must decode alone and the ship's range is wide; in system a primer is exchanged and the range narrows |
| OQ-W2 | How big a gift? | Any bundle, from one knowledge item to the whole Archive. Bigger moves more odds and widens the range. No cap |
| OQ-W3 | The drive is a weapon at inhabited systems (boost and brake radiate ~120 Mt as a beam at Push) | A rule: the drive never fires along a line through an inhabited world; departures rise by buoyancy or leave along a clear line. Add HB check values |
| OQ-W4 | m_eff at rest and gravitational mass (§5.6, 1–2) | (a): up to the true contents, ~200 t; gravitational = inertial. Landing then means floating in their sky on Earth-like worlds and resting on the ground only on thin-aired ones: a real choice by world |
| OQ-W5 | May the voyage end beside a world (a permanent stay)? | Yes, as a captain's final choice or the society's after the captain's death; the run then ends at the captain's death as now, with the chronicle showing the society beside its neighbours |
| OQ-W6 | Humanity by information (genomes beamed to a world that builds people) | Yes in canon, later than L3; it needs its own ethics design, crew cards and the receiver's consent |
| OQ-W7 | Opening the wall | No: the wall is the one hand-wave, and the bubble can only be remade in an ergosphere |
| OQ-W8 | Can any world give spire knowledge (wall shaping, lighter pocket)? | No: those stay spire discoveries (bubble-resources §4b). Worlds give everything else |
| OQ-W9 | Do transcended worlds listen or give? | Rarely, and never explained: a one-in-many answer, written as Design |
| OQ-W10 | endgame-legacy's victories and scoring vs Pillar 2 and the loop's facts-only chronicle | Keep the six as lenses on facts in the chronicle, never a score; mark endgame-legacy's "Victory Scoring" superseded in part |
| OQ-W11 | Does Earth send on its own? | Yes, by a seeded rule; Earth is a node like any other, with its temperament recorded in the chronicle |
| OQ-W12 | Can a returned, grateful world beam the ship (beamed boosts) or beam knowledge ahead of it? | Yes, to the ship's announced plan only (2026-10-27); Doppler limits a boost to departures (bubble-resources §4b) |
| OQ-W13 | Sound by light at a landing (§5.6, 4) | Yes, as a blueprint the ship can build: voices, never touch |
| OQ-W14 | The gift multipliers (§2.3) | Accept the shapes as Design values, each with its pure option (a gift changes only knowledge), set once and never tuned to a target |
| OQ-W15 | The node model for L3 | The statistical node (§2.1); civ-mirror and `social_dynamics` later, behind the same interface |
| OQ-W16 | The rogue hole is the ship's forge (canon). The tide at one r_s is about 10⁹ g. Who else can forge at a stellar-mass hole (§6.2)? | **A physics question for Mark, with three options. Every option keeps the rogue hole as the ship's forge.** (a) The spire carried the ship through: only supermassive ergospheres are survivable without it, so Earth flies sub-light. (b) An uncrewed centimetre seed survives forming (about 8 × 10⁷ Pa, below steel's yield), if a formed bubble can be grown: Earth could forge near home. (c) A documented departure: forming shields the tide. No default: L3f takes the forge rule as one data row, and the salvation paths do not depend on the choice |
| OQ-W17 | Is the 100 % mass-to-light generator part of the bubble (teachable) or the spire? | The spire's: other bubbles fly on fusion photon drives, bound by RES-31..34 and fuel, so the ship keeps a speed and reach edge even after others fly |
| OQ-W18 | Do worlds launch probes and ships without the ship's gifts? | Yes, rarely, by a labelled Design chance per millennium tied to technological age; the pure option (only with gifts) stays listed |
| OQ-W19 | Can the ship give the bubble design from afar? | Yes (D-191: any size, from afar), as the largest gift; its card shows the survivable forges in the receiver's reach: under OQ-W16 (a) almost always none within the run, and under (b) or (c) any spinning stellar-mass hole it can reach |
| OQ-W20 | What is a salvation "piece", and how many does each path need (§9.2)? | Three to five pieces per path, drawn from four kinds: a measurement of the hole, a technique (from a kind of world, per the §9.2 table), energy or industry (Earth's build B), and Earth hearing the plan. All counts, build times and precisions are Design values, set once and never tuned to a completion rate |
| OQ-W21 | Is moving the Sun physically possible in 10,000 to 24,000 years (§9.3.1)? It needs a sustained 10⁻¹⁰ to 10⁻⁹ m/s²; light-driven engines reach at most 6.4 × 10⁻¹³ | **A physics question for Mark.** Check Caplan 2019 (*Acta Astronautica* 165, 96–104) for its jet engine's acceleration before L3c. If a published concept reaches it, the path is pure physics with a megastructure-builder technique as the piece. If none does, the engine piece is a labelled Design departure (D-187), and its pure option, "closed", stays listed |
| OQ-W22 | Moving Earth: does a correction after N count as Saved, or only aiming in advance (§9.3.2)? | Only aiming in advance counts in L3c, which keeps earth-fate §2's "decided at N". A correction after the pass becomes a later variant: "Scorched, then restored" |
| OQ-W23 | Countering the hole: only one-sided radiation from the hole's spin has the energy, about 10⁻⁶ of the spin energy (§9.3.3). Accept the beaming technique as Design? | Yes, as the one Design piece of the rarest path. It comes only from transcended worlds or, rarely, from technological ones with extreme physics; it is never requestable. Its pure option, "closed", stays listed |
| OQ-W24 | Sargasso: what does "kept alive" mean (§9.3.4)? | Lit by a fusion lantern aimed at Earth: 1.7 × 10¹⁷ W, with ocean deuterium for about three million years. Without the lantern, a captured Earth is the dead-captured pool (earth-fate OQ5). Capture zone: q ≤ 3 AU (Design); pass known to ±1 % |
| OQ-W25 | The paths conflict: the Sargasso path needs a close pass, while moving the Sun and countering the hole push the pass out (§9.3.4) | Keep the conflict; it is a real choice. Earth builds only plans it has heard, by its seeded temperament. The ship can argue by what it beams and when, but cannot decide for Earth (Choices Are Final) |
| OQ-W26 | The hole's speed. "A few light-years" with N = 10,000 to 24,000 implies roughly 30 to 100 km/s; premise §2's slow hole (12 km/s) belonged to the 100,000-year clock (§9.1) | Take the speed and q draw from `loop/rogue-hole`. Before L3c ships any number, recompute the kick against q by integration rather than impulse, including the Sun's focusing, as a `sunholo/relativity` (or `worlds`) function with check values |
| OQ-W27 | Can seeding a pre-technological world help save Earth within N (§9.2)? | No special rule. Its lead is log-uniform from 10⁴ to 10⁵ years, so P ≤ 0.30 even at N = 24,000; the card shows those odds and the player may still try |
| OQ-W28 | How does the ship learn Earth's progress on a path? | Only from Earth's beamed reports, by Earth's seeded rule (§2.5): when Earth hears a piece, starts a build and finishes it. Each report is at least d_ship years old (D-68) |

## 12. Proposed L3 slice plan (for Mark's approval)

Each slice ends with Mark playing it (`make play`) before the next is planned (D-186). Mechanics in the kernel first, then the TUI.

| Slice | What Mark can play | Kernel work | Rough size |
|---|---|---|---|
| **L3a: the first web** | At a technological world: give a bundle in system, or beam it from afar to a charted world; fly on; later see in its light, or on arrival, what it did with it. A web panel with the ship's messages and their light-delays | Nodes for contacted worlds; messages on the light cone (event queue); gift multipliers on the worlds rates; the gift card with outcome ranges; arrival reports the gift's fate | 600–900 lines |
| **L3b: answers and relays** | Worlds answer with knowledge items beamed to the announced route; maps make worlds talk to each other; broadcast; seed and return pays off | Seeded answer, relay and contact rules with the cascade bound; knowledge items as data feeding the household and drive | 500–800 |
| **L3c: Earth in the web and the salvation paths** | Earth sends and receives. The four paths of §9 appear as cards whose pieces fill in from the web, with the q band narrowing under the ship's lens looks at the hole and the light-cone deadline "Earth must hear by". Earth's reports arrive in old light, and Earth's fate at N is set by the completed path. The chronicle shows the web, its counterfactual, and Earth | Earth as a node. Path pieces as data, held by world kinds. The hidden q with an observed band. The deadline rule t_hear ≤ N − B − R. Earth's build and report rules. Fate at N wired to `loop/rogue-hole`'s fate (earth-fate §2 rules 1 to 4, including partial shifts of q). Move the Sun and Move Earth first; Counter and Sargasso as data rows gated on OQ-W23 and OQ-W24. Counterfactual run and chronicle web. Needs `loop/rogue-hole` merged and OQ-W20, W21, W22, W26 ruled | 900–1,300; split L3c into paths and chronicle if it runs over |
| **L3d: landing** | Land at a world with minds: float in their sky or rest on thin-aired ground; show yourselves; their reaction in later light; crew cards about it | The §5.2 physics (after OQ-W4), landing as a rest, the reaction rules | 400–700 |
| **L3e: illumination** | (For Mark to read) the persona sweep's map of webs and the pathology report | Five personas; MAP-Elites descriptors; guardrails | 300–500 |
| **L3f: other travellers** | Worlds launch probes and sub-light ships (from gifts, rarely on their own); settlements join the web; the ship sees launches in old light and meets ships at worlds; share-the-drive, race and ally cards | Probe and ship nodes on the event queue; arrival reports name who came first; the §6.2 forge rule as one data row, under whichever OQ-W16 option Mark picks (and OQ-W17) | 500–800 |

L3a first, because it is the smallest thing that makes the web's central decision (give what, to whom, knowing how little) playable.

## Change log

| Date | Change | Why |
|---|---|---|
| 2026-12-14 | Proposed: the galactic web as the aim (D-191); its model; seed and return; contact payoffs by world; landing as the limit of intimacy (D-190) with its physics; play styles and personas; endings away from Sol; open questions; an L3 slice plan | Mark, attended: D-190, D-191 and the seed-and-return request |
| 2026-12-14 | §6 other travellers: the ship's lead is a starting condition; what canon says about forging a bubble, the tide finding that only supermassive ergospheres are survivable forges, sub-light ships and probes as the common rivals and partners, how the ship learns of them, and their decisions; OQ-W16 to OQ-W19; slice L3f | Mark, attended: D-191 amended |
| 2026-12-14 | §9 rewritten as salvation paths inside the web (D-192): move the Sun, move Earth, counter the black hole and the Sargasso path, each with its physics (Design values labelled), the web's pieces, Earth's light-cone deadline, what the player sees and how it fails; the opening is referenced from `loop/rogue-hole`, not redesigned. §6.2 and OQ-W16 recast as three forge options, each keeping the rogue hole as the ship's forge. OQ-W20 to OQ-W28; L3c widened to the paths | Mark, attended: D-192 |
