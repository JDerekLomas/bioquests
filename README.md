# BioQuests

Educational biology **STEAMQuests** — interactive, narrative-driven science quests for
high-school students. Same format as the math STEAMQuests, built on the
[`quests-app`](https://github.com/JDerekLomas/da-vinci-trees-quest) framework.

## Quests

### ⚡ Powerhouse — *The Engine Inside Every Athlete*
A fitness-framed quest about **mitochondria**. A skeptical young athlete (Mei) learns to
separate real, evidence-based ways to improve her mitochondria (training) from viral
"boost your mitochondria" hype (supplements, cold plunges), while discovering what these
cellular engines are, how they're measured, and the stranger truths about them
(heat, maternal inheritance, ancient bacteria, the brain).

- **▶ Play it live:** https://powerhouse-quest.vercel.app
- **Design doc:** [`DESIGN.md`](./DESIGN.md)
- **Source:** [`quests/powerhouse/`](./quests/powerhouse/)
- 26 scenes · 9 comprehension checks · 8 custom interactives · light chemistry (analogy-first)

## Repo layout

```
DESIGN.md            full quest design (concept, scene-by-scene, science)
docs/HANDOFF.md      current build status & how-to
quests/powerhouse/   the quest source (drop-in for quests-app/src/GAME_DATA/)
scripts/             art (Gemini/Imagen 4), audio (ElevenLabs), and diagram generators
```

## Running / editing

These quests run inside the **quests-app** framework (React + Vite + Three.js), which
provides the scene engine, dialogue UI, and shared components. To run Powerhouse locally:

1. Clone the framework: `git clone https://github.com/JDerekLomas/da-vinci-trees-quest.git quests-app`
2. Copy `quests/powerhouse/` → `quests-app/src/GAME_DATA/powerhouse/`
3. `cd quests-app && npm install && VITE_GAME_ID=powerhouse npx vite`

The quest content itself (story, science, interactives) lives entirely in
`quests/powerhouse/` — `sceneData.ts` (flow), `locales/en.json` (all text),
`configs/` (questions), `interactives/` (React/SVG/Canvas components), `assets/` (art).

## Notes

- Voice-over is currently **disabled** while the text is being refined (mp3s + generator retained).
- Inline science images under `assets/images/*.webp` from Wikimedia Commons are **temporary**
  placeholders; the brown-fat cell render is CC BY-SA (scientificanimations.com) and needs
  fuller attribution before any non-prototype use.
