# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What This Project Is

**Tiny Toybox** is a virtual AI toy: **Fire Boy**, a small rigged character living in a
Three.js toy room, driven by a **MiniCPM-V 4.6 vision-language-action (VLA) router**.
Claude (Fable) is the primary AI collaborator for the ongoing build — modeling/rigging
automation, VLA pipeline design, docs, and roadmap live in [ROADMAP.md](ROADMAP.md).

## Commands

```bash
./start.sh                 # sync deps with uv + run app.py (port 65372)
./shutdown.sh              # stop the app by PID
uv sync --python 3.12      # manual dependency sync (Python 3.12, uv-managed)
uv run python scripts/check_pet_llm.py   # verify a configured PET LLM endpoint
```

Key local URLs after `./start.sh`:

- `http://localhost:65372/pages` — page directory
- `http://localhost:65372/toy-v3` — shipped demo
- `http://localhost:65372/vla-research` — research page

## Architecture (short version)

Command flow: browser (`frontend/toybox/`) → FastAPI `/api/pet-action` (`app.py`) →
**VLA lane first** (`src/vla_router_policy.py`, Modal-hosted MiniCPM-V 4.6 router →
MuJoCo policy registry in `fireboy-vla-physics/`) → **MiniCPM-o fallback lane**
(`src/modal_omni_policy.py`) → validated PET action JSON → retargeted animation.

- `src/pet_policy.py` — orchestration; `src/pet_actions.py` — action validation
- `src/pet_payload.py` — scene compaction and target selection
- `frontend/toybox/pet.js`, `room.js`, `powers.js`, `senses.js` — client runtime
- `Fireboy-training-policy-vla/` — training proofs, rollout evidence
- `hub/` — HF model/dataset card sources

Action traces land in `data/traces/pet-actions.jsonl`; action events in
`data/pet-action-events.sqlite3`.

## Modeling & Rigging Pipeline (Claude-assisted)

Concept art → fal/SAM 3D extraction → Blender cleanup → rig → GLB → MuJoCo alignment.
All four characters are rigged from **unclothed base bodies**; clothing/props attach via
sockets later.

Known SAM-mesh gotchas (already scripted, keep applying them):

- run `remove_doubles` on extracted meshes before rigging
- recalculate normals (SAM extractions ship with flipped/inconsistent normals)
- apply the stretch-repair pass before weight painting

Scripts: `./scripts/render_blender_models.sh`, `./scripts/clean_sam_models.sh`,
`./scripts/rig_part_base_models.sh`. Blender must be on PATH as `blender`.

## Conventions

- README.md doubles as the Hugging Face Space card — **do not break the YAML frontmatter**.
- `.env.example` contains placeholders only; never commit real Modal endpoint URLs.
- Three git remotes: `origin` (GitHub, tiny-toybox-fireboy-minicpm — the live repo),
  `hackathon` (build-small-hackathon-v1 — frozen snapshot, do not push), and `hf`
  (HF Space). Push to `origin` unless the user explicitly asks to deploy the Space.
- Public build must stay playable without any model endpoint (deterministic fallback).
