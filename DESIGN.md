# BioQuest: "Powerhouse" — Design Doc

**Quest ID:** `powerhouse`
**Subject:** Biology (cell biology, energy, genetics, evolution) in a fitness setting
**Audience:** High-school science students. Chemistry kept LIGHT — concepts and analogies, no equation-balancing, no memorizing molecule names. Anything chemical is framed through a physical/visual metaphor first.
**Format:** STEAMQuest (quests-app) — voiced dialogue + Three.js interactives + "Check Your Understanding" attention checks.

---

## The Why (human purpose)

Every student has a body that gets tired, gets stronger with training, runs hot, and was built from their mother's cell. This quest makes the invisible engine behind all of that — the mitochondrion — feel *personal and consequential*. Fitness is the doorway: "Why do I gas out? Why does training work? Why am I warm?" Each answer opens a door to a bigger, stranger truth (you're powered by domesticated bacteria you inherited only from your mom). The goal is wonder, not memorization.

## Characters

- **Maya** — 17-year-old distance runner. Smart, competitive, frustrated by a plateau. Audience stand-in. Asks the questions students would ask.
- **Dr. Okonkwo ("Dr. O")** — exercise physiologist running a sports-science lab. Warm, uses athletic analogies, never lectures. Mentor.

## Tone & chemistry level

- Lead with the **picture** (a dam, a turbine, a furnace, a delivery truck), then name the science.
- ATP = "the body's rechargeable battery / energy cash." That's as deep as the chemistry goes.
- Glucose = "fuel." Oxygen = "the drain at the end of the pipe." No formulas.
- One running visual metaphor across the whole quest: **the cell as a hydroelectric power plant.**

---

## Scene-by-scene flow

Legend: 💬 dialogue scene · 🎮 interactive · ✅ check-your-understanding question

### Act 1 — The Plateau (hook)

**S1 — Title screen** 💬
"Powerhouse — the engine inside every athlete." Start button.

**S2 — The plateau** 💬
Maya's times have stalled for months despite training harder. Her coach is stumped. Dr. O: "Your heart's fine. Your legs are strong. The limit is somewhere you've never looked — *inside your muscle cells.*" Hook line: "You have billions of tiny engines in there. Let's go meet them."

**S3 — Meet the mitochondrion** 🎮 *(3D Mitochondrion Explorer)*
Rotate/zoom a mitochondrion. Tap to reveal labels: outer membrane, inner membrane, **cristae** (the folds), matrix. Key idea delivered visually: the inner membrane is folded like a scrunched-up bedsheet to **cram in maximum surface area** = more engine parts = more energy. Heart and muscle cells are packed with these.

**S4 — Check: why the folds?** ✅
"Why is the inner membrane folded into so many ridges (cristae)?"
- ✓ To pack in more surface area for making energy
- More room to store fat
- To make the cell look bigger
- To hold the DNA

### Act 2 — Respiration (the engine runs)

**S5 — Fuel + air = energy** 💬
Light-chemistry explainer with the power-plant metaphor. Food gives **fuel** (glucose); breathing gives **oxygen**. Inside the mitochondrion they're combined in stages to charge up the body's battery, **ATP**. The leftover is just water and the CO₂ you breathe out. (No formulas — a simple in/out diagram image.)

**S6 — The molecular turbine** 🎮 *(ATP Synthase Turbine — STAR interactive)*
The big "wow." The mitochondrion pumps protons to one side of the inner membrane — "water building up behind a dam." When they rush back through, they spin a real molecular motor, **ATP synthase**, like a turbine in a hydro dam — about **130 spins per second**, snapping out ATP batteries with each turn. Student controls: a "pump" slider builds the gradient; release it to watch the rotor spin and ATP counter climb. Cut the oxygen → the dam drains, the turbine stalls, ATP flatlines.

**S7 — Check: the turbine** ✅
"What makes ATP synthase spin?"
- ✓ Protons flowing back across the membrane, like water through a dam
- Electricity from the brain
- The heartbeat
- Sunlight

**S8 — Why you gasp** 💬
Ties respiration to the body. Oxygen is the "drain at the end of the pipe" — the final place spent electrons go. No oxygen → the whole line backs up → the turbine stalls → your muscles fall back on a tiny backup supply and **burn/fatigue**. That gasping at the end of a sprint *is* your mitochondria screaming for air. (Briefly: this backup is anaerobic; that's the "burn.")

**S9 — Check: why gasp** ✅
"Why do your muscles burn and you gasp for air during an all-out sprint?"
- ✓ The mitochondria can't get enough oxygen, so energy production slows and a low-yield backup kicks in
- Your blood turns to acid permanently
- Muscles run out of water
- The brain shuts off oxygen on purpose

### Act 3 — Measuring & building the engine (the fitness core)

**S10 — VO₂max: your engine's high score** 💬 + image
Introduce VO₂max as the headline number: how much oxygen your body can actually *use* per minute. A leveling-up stat. Couch potato ~35, Maya ~50, elite skier 80+, world record ~97.5 (Oskar Svendsen). Why skiers win: whole-body muscle.

**S11 — The VO₂max lab** 🎮 *(VO₂max Treadmill / engine dashboard)*
Maya runs a treadmill test. Student ramps the speed; a dashboard shows oxygen use climbing and then plateauing — *that ceiling is VO₂max.* A side panel shows muscle mitochondrial density. Also surface the 3 real tools as tappable info: **muscle biopsy**, **near-infrared light (NIRS)**, **MRI scan**.

**S12 — Check: VO₂max** ✅
"VO₂max measures…"
- ✓ The maximum amount of oxygen your body can use per minute
- How fast your heart beats at rest
- How much you weigh
- How long you can hold your breath

**S13 — Building more engines** 💬
The payoff: you can't get a bigger heart easily, but you *can build more mitochondria*. Hard exercise trips a "low battery" alarm in the cell (light touch: a sensor called AMPK) which flips a **master switch (PGC-1α)** that orders construction of new mitochondria — **mitochondrial biogenesis**. ~6 weeks of training can add ~40–50% more. Elites carry up to ~40% more per muscle fiber. "Training makes you *mitochondria-rich*."

**S14 — Choose your training path** 🎮 *(Training Sim)*
Student designs a training week from blocks: long endurance runs, HIIT intervals, rest, sleep. Watch mitochondrial density + VO₂max rise over simulated weeks. Two valid playstyles (steady endurance vs HIIT) reach similar gains by different routes. Overtraining with no rest/sleep → gains stall (teaches recovery). Honest note baked in: exercise is the real lever — not supplements.

**S15 — Check: training** ✅
"What does endurance training actually do to your muscle cells?"
- ✓ It signals them to build more mitochondria
- It makes existing mitochondria bigger only
- It removes mitochondria you don't need
- Nothing — mitochondria count is fixed at birth

### Act 4 — The strange truths (reward detours)

**S16 — Running hot: the furnace** 🎮 *(Brown Fat / UCP1 slider)*
Cold-plunge recovery hook. Some mitochondria (in **brown fat**) can flip a switch (**UCP1**) that opens a back door in the dam, letting protons leak around the turbine — so the energy comes out as **pure heat instead of ATP**. Student slides between "make energy" and "make heat." This is how babies (full of brown fat) stay warm and the real science behind cold exposure. Honest framing: modest calorie burn, not magic.

**S17 — Check: heat** ✅
"How does brown fat make heat instead of energy (ATP)?"
- ✓ It lets protons leak past the turbine, releasing the energy as heat
- It burns the mitochondria themselves
- It uses friction from shivering only
- It absorbs heat from the sun

**S18 — Inherited from Mom** 🎮 *(Maternal line / Mitochondrial Eve)*
Reveal: mitochondria carry their **own tiny circular DNA**, separate from the DNA in the nucleus — and you got *all* of yours from your mother (the egg supplies them; the sperm's are destroyed). Interactive: trace your maternal line back — mom → grandma → … → **Mitochondrial Eve** ~150,000 years ago in Africa. Bust the myth on-screen: she was NOT the only woman alive, just the one whose unbroken mother→daughter line survived. Note: this is why mtDNA is used in forensics (survives in old bones/hair).

**S19 — Check: inheritance** ✅
"Whose mitochondria did you inherit?"
- ✓ Only your mother's
- Only your father's
- Half from each parent, like most DNA
- You build them from scratch as a baby

**S20 — Ancient stowaways (endosymbiosis)** 🎮 *(Endosymbiosis detective)*
The strangest truth: your engines were once **free-living bacteria** that got swallowed ~1.5–2 billion years ago and never digested — a partnership that made all complex life possible (Lynn Margulis, laughed at, then proven right). Interactive: collect the 5 "clues" that prove it — double membrane, own circular DNA, bacteria-like ribosomes, splits by itself like bacteria, DNA matches a bacterial family. The reframe: *you are a partnership; every breath feeds an ancient bacterium inside you.*

**S21 — Check: endosymbiosis** ✅
"What's the best evidence mitochondria were once bacteria?"
- ✓ They have their own DNA and divide on their own, like bacteria
- They are green like plants
- They can leave the body and live in soil
- They are made of metal

**S22 — The commute (neurons)** 🎮 *(Axonal Transport delivery game)*
Some cells are huge: a single neuron's axon can be ~1 meter long, and the far ends (synapses) are hungry. Mitochondria are shipped along microtubule "rails" by motor-protein "trucks" (kinesin out, dynein back). Interactive: drive a mitochondrion down the axon to power a firing synapse before it browns out; a calcium "stop signal" parks it right where energy is needed. Why it matters: when this delivery fails, neurons starve — an early feature of diseases like Alzheimer's and Parkinson's.

**S23 — Check: neurons** ✅
"Why must neurons actively transport mitochondria down their axons?"
- ✓ Axons are very long and the far ends need energy delivered to them
- Mitochondria can't make energy in neurons
- To keep the brain cool
- Neurons have no mitochondria of their own

### Act 5 — Race day

**S24 — Putting it together** 💬
Maya designs her plan: train to build mitochondria, fuel and breathe to run them, respect recovery. She reflects on the wonder — she's a walking partnership of ancient bacteria, inherited from her mom, burning fuel and air in billions of tiny turbines.

**S25 — Race day / outcome** 💬
Maya races, paces by what she learned, breaks her plateau. Not because of magic — because she understood and grew her power plants.

**S26 — End screen** (end-screen) 🎉
Recap of the 4 "wow" facts. Confetti.

---

## Interactives summary (build order)

1. **ATP Synthase Turbine** (S6) — STAR. Pump→gradient→spinning rotor→ATP counter; oxygen toggle stalls it. Three.js. Build first.
2. **3D Mitochondrion Explorer** (S3) — rotatable model, tap-to-label parts.
3. **VO₂max Treadmill dashboard** (S11) — speed ramp → O₂-use curve plateau + density panel + 3 measurement tools.
4. **Training Sim** (S14) — drag training blocks, watch density/VO₂max evolve over weeks; endurance vs HIIT paths.
5. **Brown Fat / UCP1 slider** (S16) — slide between ATP and heat; thermometer + ATP counter respond.
6. **Maternal line / Mitochondrial Eve** (S18) — animated family-line trace back through time + myth-buster.
7. **Endosymbiosis detective** (S20) — collect 5 evidence clues; bacterium→organelle animation.
8. **Axonal Transport game** (S22) — drive mitochondria along an axon to power synapses; calcium parking.

Shared `interactive-radio` component handles all ✅ checks via config files.

## "Wow" anchors to land (recap on end screen)
1. You have a literal **spinning motor** in every cell (~130 turns/sec).
2. Your mitochondria are **domesticated bacteria** still dividing inside you.
3. You inherited them **only from your mom** — back to one woman ~150,000 years ago.
4. **Cold can flip fat into a furnace.**

## Misconceptions to actively correct
- ATP yield is ~30–32 per glucose, not the old "38." (We won't even cite a number to students — just "a lot." Kept for accuracy.)
- Glycolysis happens in the cytoplasm, not inside the mitochondrion. (Handled implicitly; not belabored for HS.)
- Mitochondrial Eve was NOT the only/first woman alive.
- Brown fat / cold plunges: real but modest, not a weight-loss miracle.
- Oxygen doesn't "make" energy — it's the final acceptor ("drain at the end").

## Open production tasks
- Generate background art (lab, treadmill room, track, cell interiors) + character art (Maya, Dr. O).
- ElevenLabs voices: Maya (young female), Dr. O (warm, authoritative — male or female TBD).
- Build interactives in the order above.
- Wire sceneData + en.json + configs.
