# Adaptive Learning Coach

`adaptive-learning-coach` is a Codex skill for personalized learning support. It helps assess a learner's current level, build phased study plans, track mastery over time, adjust strategy when progress changes, and recommend appropriate learning resources.

## What It Does

- Diagnose current level, goals, time constraints, and preferred learning style
- Build customized learning paths with phases, milestones, and checkpoints
- Track topic mastery as `not started`, `in progress`, `mastered`, or `proficient`
- Adapt plans when the learner needs remediation, acceleration, branching, or backtracking
- Recommend curated resources for subjects like languages, programming, AI, and data analysis
- Preserve continuity across sessions with compact progress snapshots

## Example Prompts

- `I want to learn French. Help me create a 3-month learning plan.`
- `I want to get started with AI from scratch. Where should I begin?`
- `I keep getting confused with Python list comprehensions. Can you explain it in a different way?`
- `I've been studying AI for 2 weeks. Help me see how well I'm progressing.`
- `What are some recommended courses and books for learning deep learning?`

## Repository Structure

```text
adaptive-learning-coach/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

## Install

Copy this folder into your Codex skills directory, or install it into the environment where your Codex instance loads local skills.

If you keep skills under `$CODEX_HOME/skills`, a typical setup looks like:

```bash
cp -R adaptive-learning-coach "$CODEX_HOME/skills/"
```

## Use

Invoke the skill explicitly with:

```text
$adaptive-learning-coach
```

Example:

```text
Use $adaptive-learning-coach to assess my current level and build an adaptive learning plan.
```

## Files

- `SKILL.md`: core skill instructions and triggering description
- `agents/openai.yaml`: UI-facing metadata such as display name and default prompt

## License

Add a license if you plan to publish this repository publicly.
