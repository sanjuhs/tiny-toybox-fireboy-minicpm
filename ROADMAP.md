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

## How Claude Is Used Throughout

| Layer | Claude's role |
| --- | --- |
| Modeling & rigging | Headless Blender scripting, SAM mesh repair passes, rig/socket automation, skeleton–GLB alignment debugging |
| VLA research | Architecture ladder design, training-script iteration, failure analysis on rollouts |
| Runtime | FastAPI/Three.js feature work, action-contract validation, latency tracing |
| Docs & research | Research page, model/dataset cards, this roadmap, [CLAUDE.md](CLAUDE.md) |

The working method: keep every AI-built step **inspectable** — scripts over manual
edits, proof artifacts over claims, bounded action contracts over free-form output.
