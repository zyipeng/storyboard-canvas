# Storyboard Canvas

English | [简体中文](./README.md)

An **AI Agent skill for storyboard creation**: given a one-paragraph story synopsis, the agent runs a full pipeline — story understanding → style anchoring → storyboard panels → video generation — with a user confirmation gate at each stage, cross-shot style/character consistency, and per-shot local retries.

Inspired by the storyboard capability of Xiaoyunque (Seedance 2.5) and the multi-agent orchestration architecture of MiniMax Design. Works as a pluggable skill in TRAE / OpenCode / MiniMax Design style environments.

## Key Features

- **4-stage pipeline, 3 confirmation gates** — plan review → style review → storyboard review. Style drift is caught at the cost of one image, not a full regeneration
- **Style Anchor mechanism** — generate one style reference image first; after confirmation it becomes the primary reference for every storyboard panel, locking global visual consistency
- **Per-shot local retry** — dislike shot N? Only shot N is regenerated. Feedback is auto-classified (regenerate / stage_patch / replan / style reset / new plan)
- **Timestamped shot structure** — the shot table (shot number, time range, shot size, camera move, dialogue, SFX) maps 1:1 onto the video prompt, compiled mechanically. Follows Seedance timestamp best practices: contiguous non-overlapping ranges, moderate content density
- **Two delivery modes** — per-shot single images (precise editing) or a 3×3 storyboard sheet (whole-board rhythm at a glance, directly usable as a video reference)
- **Multi-agent dispatch contract included** — input/output schemas for orchestrator / planner / executor roles, ready for multi-agent frameworks

## Pipeline

```
Story synopsis
   │
   ▼
Stage 1 Story understanding & shot planning ──► [Gate ①: shot plan review]
   │
   ▼
Stage 2 Style reference image (Style Anchor) ──► [Gate ②: style direction]
   │
   ▼
Stage 3 Storyboard panels (per-shot / 3×3 sheet) ──► [Gate ③: board review, per-shot feedback]
   │
   ▼
Stage 4 Video generation (panels as refs, timestamped prompts, per-segment)
```

## Repository Layout

```
storyboard-canvas/
├── SKILL.md              # The skill itself: 4-stage flow + consistency rules + boundaries
├── dispatch-contract.md  # Multi-agent contract: planner/executor I/O schemas + state machine
├── README.md             # Chinese docs
├── README_EN.md          # English docs
└── LICENSE               # MIT
```

## Installation

### TRAE

Place `SKILL.md` inside your workspace skill directory (create it if missing):

```
<your-workspace>/.trae/skills/storyboard-canvas/SKILL.md
```

```bash
git clone https://github.com/zyipeng/storyboard-canvas.git
mkdir -p .trae/skills
cp -r storyboard-canvas/. .trae/skills/storyboard-canvas/
```

Once installed, just say something like "make a storyboard for this story" in a chat.

### Multi-agent environments (MiniMax Design / OpenCode topology)

1. Put `SKILL.md` under `skills/storyboard-canvas/`
2. `dispatch-contract.md` defines the dispatch contract for orchestrator/planner/executor:
   - planner owns the shot table and all prompt authoring
   - executor is stateless, one stage per dispatch, prompts dispatched as-is
   - orchestrator exclusively owns runtime state and gate transitions

## Example

```
User: Make a storyboard for this story: late at night in a classroom,
      a boy hides behind the podium holding a kitten while the dean
      patrols with a flashlight, and finally gets tapped on the shoulder...
      horror vibe, 30 seconds.

Agent (Stage 1): shot plan table (10 shots / 30s / 16:9, with per-shot duration & pacing)
User: Confirmed, but make shot 3 a bit longer
Agent (Stage 2): generates 1 style reference (cold-blue night classroom) → user confirms
Agent (Stage 3): generates 10 panels (style anchor as ref)
User: Redo shot 6, everything else looks good
Agent: regenerates shot-06 only
Agent (Stage 4): after confirmation generates video in 3 segments
                (panels as refs, timestamped prompts), then merges and delivers
```

## Design Rationale

| Decision | Source |
|---|---|
| Style image as a standalone gate | LTX Studio "budget is protected at shot breakdown"; style is a global decision, so failure cost must move upfront |
| Asset anchors reused across shots | LTX Elements / asset libraries in similar products / Xiaoyunque character reference mechanism |
| Timestamped shot structure | Seedance 2.5 official manual: per-second shot writing, contiguous ranges, density warnings |
| 3-tier feedback classification | MiniMax Design's stage_patch / replan / new plan change topology |
| Confirmed board is locked | MiniMax Design's model-lock / source-approval lock philosophy |

## License

[MIT](./LICENSE)
