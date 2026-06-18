# Handoff — BioQuest "Powerhouse" (mitochondria) — 2026-06-18

**Live:** https://powerhouse-quest.vercel.app
**Code:** `/Users/dereklomas/quests-app/src/GAME_DATA/powerhouse/` (quest id `powerhouse`)
**Repo:** quests-app, branch `main`, pushed to origin (github.com/JDerekLomas/da-vinci-trees-quest). HEAD `77b69a4`.
**Design doc:** `/Users/dereklomas/bioquest/DESIGN.md`

## What this is
STEAMQuest-format quest teaching mitochondria to HS science students in a fitness
setting. Framing (Derek-approved): athlete **Mei** (East Asian, ~19) is skeptical of
viral "boost your mitochondria" hype; mentor **Dr. Vega** (Latina; renamed from
Okonkwo) helps her separate real evidence (training) from hype (supplements/cold).
26 scenes, 9 checks, 8 interactives. Chemistry kept light (dam/turbine/battery analogies).

## Current state (all built, deployed, type-clean)
- **8 interactives:** mitochondrion-explorer (now a **2D SVG labelled cutaway**,
  tap-to-highlight — the 3D glb was scrapped as unreadable), atp-synthase turbine
  (canvas), vo2max-lab, training-sim (claim-buster w/ evidence verdicts), brown-fat
  (UCP1), maternal-line (Mitochondrial Eve), endosymbiosis (5 clues), axonal-transport.
- **Art (Gemini/Imagen 4, house anime tone):** backgrounds title/lab/cell/track/end;
  characters Mei + Dr. Vega (transparent via rembg). Regen: `scripts/gen-powerhouse-art-gemini.py`
  (foreground `secret-lover run -- python3 ...`; GEMINI_API_KEY in `.secrets.json`).
  NOTE: Imagen blocks minors — describe Mei as "young woman ~19", not 17.
- **5 SVG diagrams** (scripts/gen-powerhouse-diagrams.py): respiration in/out (S5),
  VO2max bars (S10), aerobic-vs-anaerobic (S8), two-genomes/mtDNA (S18), hype-feed phone (S2).
- **Inline science imagery (temporary, Wikimedia):** mito cutaway+TEM (S3), brown-fat cell
  (S16, CC BY-SA scientificanimations.com — needs fuller attribution before non-prototype use),
  neuron diagram (S22).
- **Scale** woven in (S3 dialogue + explorer caption): ~1,000–2,000 per muscle cell,
  ~35% of heart-cell volume, ~10 quadrillion bodywide.
- **Voices: DISABLED** so we can iterate text. 58 ElevenLabs mp3s + `scripts/gen-powerhouse-audio.py`
  retained. Re-enable: re-add the `aud()` helper + `audioUrl` in sceneData helpers/check/s25
  (Mei=Jessica cgSgspJ2msm6clMCkdW9, Dr.Vega=Matilda XrExE9yKIg1WjnnlVkGX).
- **Dialogue realism pass done:** grounded setup (lab visit + 3D viewer, no "shrink down"),
  motivated the deep-biology detours, gave Mei a skeptical voice (mayaChat helper).

## Resource worth reusing
`/Users/dereklomas/blendercell` has `.glb` cell models (realistic_neuron.glb, muscle, kinesin,
etc.). The mitochondrion glb looked bad in-quest, but a recolored neuron could work for S22.
Render glb thumbnails to vet: Blender at `/Applications/Blender.app/Contents/MacOS/Blender`
(`-b -P /tmp/render_glb.py -- in.glb out.png`). SVGs: render w/ `qlmanage -t -s 900 -o /tmp x.svg`.

## Next / open
- **Playtest pass** by Derek (interactives, esp. new 2D explorer + claim-buster).
- Possible: tune explorer (cristae count/labels/bg), full line-by-line dialogue voice pass,
  re-enable voices once text final, optional bg music, end-screen recap infographic.
- Final commissioned art could replace temporary Wikimedia inline images.
- Chrome-devtools MCP was profile-locked all session → couldn't auto-screenshot; relied on
  Blender/qlmanage renders + Derek's screenshots for visual QA.

## Deploy recipe
`cd quests-app && VITE_GAME_ID=powerhouse npx vite build --base='./'` →
`cd dist/powerhouse && npx vercel deploy --prod --yes` →
`npx vercel alias set <deployment-url> powerhouse-quest.vercel.app` (alias must be re-pointed each deploy).
