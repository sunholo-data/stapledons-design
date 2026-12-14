# The galactic web: contact, landing, seed and return, and endings away from Sol

## Status

- **Status:** Proposed 2026-12-14, for Mark's ruling. This is the canon sketch that the loop lab's L3 slice waits on (game repo `design_docs/planned/r3/loop-lab.md`, §3 and the slice table). Nothing in it is built.
- **Rulings it starts from:**
  - **D-190** (Mark, attended 2026-12-14): *"yes study the biosphere - and I suppose yes the bubble could 'land' to show ourselves, but be unable to touch or be touched by the inhabitants. but that would be extreme contact - good for cultural exchange I guess but the limit of intimacy."*
  - **D-191** (Mark, attended 2026-12-14): *"we have freedom to give as big and from afar, its just riskier the less you know the consequences of it. and earth can do the same, as well as other worlds - we want to simulate creating exchange - but we are the only folks who can move fast enough relativistically to see it all come together. this is the aim of the game, to try and simulate what that interworld galactic web becomes with our influence facilitating it (or ignoring it all, depending on play style, or being risky and sending everything to everyone, or favouring others, influencing decisions and directions etc etc) - this seems to be the source of many interesting decisions."*
    Amended the same day: *"we are the only traveller at the start of the game fast enough - it may be worlds develop their own ships as well"* (§6).
  - Mark, 2026-12-14, on a contact payoff: *"one potential thing is give a civ technology, go on relativistic flight and come back in 2000 years to see if they used that tech to develop something we can use."* That is §3, "Seed and return", one move in the web.
- **Priority:** P1 (it is the aim of the game, D-191).
- **Builds on, and does not replace:** [inner-shapes-outer.md](inner-shapes-outer.md) (the civilisation loop), [civ-mirror.md](civ-mirror.md) (how a world is simulated), [contact-console.md](contact-console.md) (the contact ladder, primers, what can be exchanged), [bubble-resources.md](bubble-resources.md) (§4b, the tech tree), [living-worlds.md](living-worlds.md), [earth-fate-home.md](../future/earth-fate-home.md), [endgame-legacy.md](../future/endgame-legacy.md), [vision/premise-and-loop.md](../../vision/premise-and-loop.md) §3, and the physics in [physics/higgs-bubble.md](../../physics/higgs-bubble.md) and [physics/life-and-worlds.md](../../physics/life-and-worlds.md).
- **Canon read at:** this repo `37f233d`; the game repo `11b7255b` (`origin/main`); `sunholo/worlds` 0.5.0 and `sunholo/social_dynamics` 0.4.1 as cached.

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

**Under pure physics only a supermassive ergosphere is a survivable forge.** In the Milky Way that means Sgr A*, 27,000 ly from Sol (HB-11). This is a finding, not a contradiction: canon already makes how the ship came to be in the rogue hole's ergosphere "part of the spire mystery" (premise §1). That the crew survived a forming at ~10⁹ g is one more clue that the spire is not of this universe. The consequences, if Mark rules for pure physics (OQ-W16):

- **Earth cannot forge more bubbles at the rogue hole near Sol**, and no world can at a stellar-mass hole. Earth and the worlds get sub-light ships and probes; a bubble ship needs a pilgrimage to the Galactic Centre.
- **Within one run, other bubble ships are rare.** A world 1,000 ly from Sol and 26,000 ly from Sgr A* needs centuries to millennia to build a sub-light ship and tens of thousands of years to reach the centre at a few tenths of c. Only worlds near the centre, or very old long-lived ones that got the design early, plausibly fly a bubble before Earth's clock (100,000 years) runs out.
- **Even then they fly slower.** If the generator that turns interior mass into drive light at 100 % is part of the spire's mystery (bubble-resources §4: "the only machine aboard that nobody understands"), a spire-less bubble runs its drive on fusion, and bubble-resources' own findings bind it: a thermal photon drive holds at most γβ ≈ 14 (2,000 K radiators) to 48 (tungsten's melting point) against 0.1 cm⁻³ (RES-31, RES-33), against the ship's γ 148 at Push. The drag alone costs about 0.7 kg of mass-energy per light-year at γβ 14 (RES-36 scaled), which is about 180 kg of deuterium (catalysed D–D, RES-15): roughly 250 times more fuel per light-year than the ship spends in mass. (OQ-W17 asks whether the generator is the bubble's or the spire's.)

So the ship's lead is long but not permanent: **sub-light ships and probes are the common rivals and partners; another bubble ship is the rare, late, enormous event.**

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

## 9. Salvation paths and endings away from Sol

The bubble is closed: **nobody can leave it**, ever (D-11). So the voyage cannot end with people stepping onto a world. What canon already supports, and what is new:

| Ending or path | Canon? | How the web carries it |
|---|---|---|
| **Earth saved** by moving the Sun, moving Earth, or countering the black hole (premise §3 paths 1–3) | Yes | Pieces from more than one world reach Earth (by the ship or directly), plus Earth time to build them before N (earth-fate-home §2) |
| **Evacuation / diaspora** (path 4; "fail but seed a diaspora") | Yes | Earth builds arks or sub-light ships with knowledge from the web; the web tells them where to go |
| **The Sargasso ending** (path 5) | Yes | GR knowledge from worlds with extreme physics |
| **Transcend** (path 6) | Yes, undefined | A transcended world's knowledge, if it can be had (OQ-W9) |
| **Earth solved it without you** | Yes | Earth's own sending and the web it built itself |
| **Abandon Earth for galactic life** | Yes | The web is the legacy: the chronicle shows what it became |
| **The ship ends beside a world**: the captain dies, or the society chooses to stay in orbit or floating in a world's sky for good, as neighbours who can never touch | **New** | A permanent rest: the bubble society lives beside a people for generations, a node in their sky. Needs a ruling (OQ-W5) |
| **Humanity by information** (premise's "substrate export"): genomes and culture beamed to a world that chooses to build people from its own matter | **New in detail** | The ship's Archive as the gift of humanity itself. A profound ethical choice for the crew. Needs a ruling (OQ-W6) |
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
| OQ-W16 | Which ergospheres are survivable forges (§6.2)? | Pure physics: only supermassive ones (≳10⁶ M☉, so Sgr A*). The ship's own forming at the rogue hole stays a spire clue; Earth cannot forge more bubbles there |
| OQ-W17 | Is the 100 % mass-to-light generator part of the bubble (teachable) or the spire? | The spire's: other bubbles fly on fusion photon drives, bound by RES-31..34 and fuel, so the ship keeps a speed and reach edge even after others fly |
| OQ-W18 | Do worlds launch probes and ships without the ship's gifts? | Yes, rarely, by a labelled Design chance per millennium tied to technological age; the pure option (only with gifts) stays listed |
| OQ-W19 | Can the ship give the bubble design from afar? | Yes (D-191: any size, from afar), as the largest gift; its card shows the survivable forges in the receiver's reach, which under OQ-W16 is almost always none within the run |

## 12. Proposed L3 slice plan (for Mark's approval)

Each slice ends with Mark playing it (`make play`) before the next is planned (D-186). Mechanics in the kernel first, then the TUI.

| Slice | What Mark can play | Kernel work | Rough size |
|---|---|---|---|
| **L3a: the first web** | At a technological world: give a bundle in system, or beam it from afar to a charted world; fly on; later see in its light, or on arrival, what it did with it. A web panel with the ship's messages and their light-delays | Nodes for contacted worlds; messages on the light cone (event queue); gift multipliers on the worlds rates; the gift card with outcome ranges; arrival reports the gift's fate | 600–900 lines |
| **L3b: answers and relays** | Worlds answer with knowledge items beamed to the announced route; maps make worlds talk to each other; broadcast; seed and return pays off | Seeded answer, relay and contact rules with the cascade bound; knowledge items as data feeding the household and drive | 500–800 |
| **L3c: Earth in the web** | Earth sends and receives; salvation pieces fill in; Earth's fate at N; the chronicle shows the web, its counterfactual and Earth | Earth as a node; salvation pieces; the counterfactual run; chronicle web | 600–900 |
| **L3d: landing** | Land at a world with minds: float in their sky or rest on thin-aired ground; show yourselves; their reaction in later light; crew cards about it | The §5.2 physics (after OQ-W4), landing as a rest, the reaction rules | 400–700 |
| **L3e: illumination** | (For Mark to read) the persona sweep's map of webs and the pathology report | Five personas; MAP-Elites descriptors; guardrails | 300–500 |
| **L3f: other travellers** | Worlds launch probes and sub-light ships (from gifts, rarely on their own); settlements join the web; the ship sees launches in old light and meets ships at worlds; share-the-drive, race and ally cards | Probe and ship nodes on the event queue; arrival reports name who came first; the §6.2 forge rule after OQ-W16/17 | 500–800 |

L3a first, because it is the smallest thing that makes the web's central decision (give what, to whom, knowing how little) playable.

## Change log

| Date | Change | Why |
|---|---|---|
| 2026-12-14 | Proposed: the galactic web as the aim (D-191); its model; seed and return; contact payoffs by world; landing as the limit of intimacy (D-190) with its physics; play styles and personas; endings away from Sol; open questions; an L3 slice plan | Mark, attended: D-190, D-191 and the seed-and-return request |
| 2026-12-14 | §6 other travellers: the ship's lead is a starting condition; what canon says about forging a bubble, the tide finding that only supermassive ergospheres are survivable forges, sub-light ships and probes as the common rivals and partners, how the ship learns of them, and their decisions; OQ-W16 to OQ-W19; slice L3f | Mark, attended: D-191 amended |
