# Roadmap: Tiny Toybox → A Real Virtual Toy

The hackathon build proved the loop: a compact vision-language model (MiniCPM-V 4.6)
can drive a small embodied character through a bounded skill contract, with visible
physics results. This roadmap is about turning that proof into a **living virtual toy**
— and about how **Claude (Fable)** is used as the AI collaborator at every layer of
that build: character modeling and rigging automation, VLA training pipeline design,
runtime engineering, and research writing.

---

## Where We Are

- ✅ Fire Boy: rigged GLB character in a Three.js/physics toy room
- ✅ MiniCPM-V 4.6 frozen backbone + trained router/parameter heads (4 skills)
- ✅ Modal serverless inference, MuJoCo proof rollouts, retargeted animation
- ✅ Published model + rollout dataset on Hugging Face
- ✅ Claude-assisted Blender rig pipeline: all four characters rigged from unclothed
  base bodies, with scripted SAM-mesh repair (doubles, normals, stretch-repair)

## Phase 1 — Character Factory (Claude + Blender)

Claude has been most valuable where 3D tooling meets code: writing and iterating
headless Blender scripts, diagnosing broken SAM extractions, and encoding rig fixes as
repeatable passes instead of manual cleanup. Next:

- [ ] Promote the rig scripts into a one-command **character factory**: concept image →
      SAM 3D extraction → automated cleanup (doubles/normals/stretch) → auto-rig →
      socketed clothing/props → GLB + MuJoCo skeleton in one pass
- [ ] Claude-authored weight-painting heuristics for the base bodies
- [ ] Bring Squeaky, Shark Girl, and Electraica up to Fire Boy's full-rig standard
- [ ] Shared animation library retargetable across all four rigs

## Phase 2 — VLA Pipeline From Scratch

The hackathon route (frozen backbone + tiny heads) is stage one of a ladder. Each rung
is a separately runnable pipeline, designed and code-reviewed with Claude:

1. **Frozen-backbone router** (shipped): mean-pooled embeddings → skill + parameter heads
2. **LoRA through the trunk**: adapt MiniCPM-V's vision-language layers to the toy room
   for better grounding on colors, counts, and spatial references
3. **Trajectory-level supervision**: train on chunked action sequences from
   `data/traces/pet-actions.jsonl` instead of single-step labels
4. **RL over long rollouts**: reward shaping in MuJoCo (reach, carry, tidy-the-room),
   with the policy registry as the safety envelope
5. **Distilled student policy**: a tiny local model (sub-1B) that runs the common skills
   on-device, keeping the big model for novel commands

- [ ] Data engine: automatic rollout capture → filtering → SFT/RL-ready datasets
- [ ] Eval harness: fixed command suite with success/latency scoreboards per rung
- [ ] Expand the skill contract past 4 skills (stack, sort, fetch-to-player, tidy)

## Phase 3 — The Toy That Remembers

- [ ] Persistent pet memory: habits, learned rules, and preferences that survive restarts
- [ ] Needs/mood simulation (hunger, energy, play) that biases the VLA's skill choice
- [ ] Multi-character rooms where pets interact using the same VLA contract
- [ ] Voice-first play: streaming speech in/out around the action loop

## Phase 4 — Ship It Small

- [ ] Distilled policy running fully in-browser (WebGPU) or on-device
- [ ] A "toy cartridge" format: character GLB + skills + policy weights as one bundle
- [ ] Public creator flow: bring a drawing, get a rigged, playable, learning toy

---

## How We'll Build It

The build method stays the same one that worked so far, with Claude as the pair
throughout:

1. **Scripts over hands.** Every asset step (SAM extraction, mesh repair, rigging,
   retargeting) is a rerunnable script, so a fifth character costs minutes, not days.
2. **Contract-first actions.** The VLA never emits free-form behavior; it fills a
   bounded skill contract that the runtime validates before anything moves.
3. **Proof artifacts at every rung.** Each training experiment ships with rollout
   videos, loss curves, and success tables checked into the repo — no unverifiable claims.
4. **Traces feed training.** Every real play session appends to
   `data/traces/pet-actions.jsonl`; the data engine turns play into the next dataset.
5. **Small before big.** Frozen heads before LoRA, LoRA before RL, cloud before
   on-device — each rung must beat the previous one on the fixed eval suite to land.

## How We'll Deploy It

A deployment ladder that trades latency against capability:

| Stage | Where it runs | What it unlocks |
| --- | --- | --- |
| Now | HF Space (Docker) + Modal serverless GPU | Playable demo, warm-worker inference, zero install |
| Next | Dedicated web app + Modal autoscaling | Accounts, persistent pets, multiplayer rooms |
| Then | PWA / mobile wrapper (WebGL + touch) | Pocket toy: touch, voice, notifications — the Tamagotchi loop |
| Later | Distilled policy in-browser (WebGPU) or on-device | Offline play, sub-100ms reactions, no inference bill |

Cost control is part of the design: the big model only handles novel commands; common
skills route to cached policies or the distilled student, and scale-down windows keep
GPU spend proportional to actual play.

## The Talking Tom Path

What made Talking Tom a billion-download toy wasn't intelligence — it was **instant,
embodied reactivity**. Mapping that onto this stack:

| Talking Tom ingredient | Tiny Toybox equivalent |
| --- | --- |
| Instant touch reactions | Local reflex layer: pokes, drags, and tickles trigger canned rig animations with zero model latency; the VLA only handles considered actions |
| Voice talkback | Streaming speech in/out around the action loop; Fire Boy already has a babyish voice profile — next is real-time mimicry and pitch-shifted echo |
| Emotive face | Blendshape hints already flow from the vision policy; drive a full expression set (happy, grumpy, sleepy, mischievous) from mood state |
| Care loop | Needs simulation (hunger, energy, play) that the player services — and that biases which skills the VLA picks |
| Mini-games | The physics room is the game engine: fetch, stacking, recycling races, hide-and-seek with the pet camera |
| Personality that compounds | Persistent memory of names, rules, and habits — the thing Talking Tom never had, and the reason a VLA pet can be more than a soundboard |

The key difference from Talking Tom: our reactions aren't scripted responses to touch
zones — they're a learned policy grounded in what the pet actually sees. The reflex
layer buys the instant feel; the VLA buys the "it actually understood me" moments.

## Different Ways To Build It

There are several viable architectures for a virtual-toy VLA; we're deliberately
walking the ladder rather than betting on one:

| Approach | Pros | Cons | Status |
| --- | --- | --- | --- |
| Frozen backbone + small heads | Cheap, fast to train, fully inspectable | Grounding limited by frozen features | ✅ Shipped |
| LoRA through the VL trunk | Better spatial/color grounding, still cheap | Needs careful eval to avoid regressions | Next |
| End-to-end omni fine-tune | Single model for voice + vision + action | Expensive, opaque, hard to bound | Research |
| RL over long rollouts | Emergent multi-step behavior (tidy, fetch) | Reward hacking risk; needs the policy-registry safety envelope | Phase 2 |
| Distilled student policy | On-device, offline, near-zero latency | Caps capability at what the teacher demonstrated | Phase 4 |
| LLM planner + behavior tree (no VLA) | Trivial to ship, no training | Not grounded in vision; the toy is faking it | Baseline only |

## How Claude Is Used Throughout

| Layer | Claude's role |
| --- | --- |
| Modeling & rigging | Headless Blender scripting, SAM mesh repair passes, rig/socket automation, skeleton–GLB alignment debugging |
| VLA research | Architecture ladder design, training-script iteration, failure analysis on rollouts |
| Runtime | FastAPI/Three.js feature work, action-contract validation, latency tracing |
| Docs & research | Research page, model/dataset cards, this roadmap, [CLAUDE.md](CLAUDE.md) |

The working method: keep every AI-built step **inspectable** — scripts over manual
edits, proof artifacts over claims, bounded action contracts over free-form output.
