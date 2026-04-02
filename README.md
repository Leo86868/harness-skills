# Harness Skills

Claude Code skills for structured planning and evaluation.

## Skills

### `/plan` — Planning & Spec Generation

Produces sprint contracts (definition of "done") before building. Two modes:

- **Full PRD** — when direction is unclear, multiple approaches to evaluate, user picks
- **Lightweight spec** — when direction is clear, just spec it out

Output: a sprint contract with acceptance criteria, verification steps, and non-goals.

### `/evaluate` — Independent Evaluation

Grades a deliverable against a sprint contract. Must run as a **separate agent** — never the same session that built the work (separation of concerns).

Includes rubrics for:
- `rubric_code.md` — code deliverables
- `rubric_research.md` — research deliverables

## Workflow

```
/plan → sprint contract → build → /evaluate
```

## Installation

Copy the `.claude/skills/` directory into your project:

```bash
cp -r .claude/skills/plan /path/to/your/project/.claude/skills/
cp -r .claude/skills/evaluate /path/to/your/project/.claude/skills/
```

Or symlink from a shared location:

```bash
ln -s /path/to/harness-skills/.claude/skills/plan ~/.claude/skills/plan
ln -s /path/to/harness-skills/.claude/skills/evaluate ~/.claude/skills/evaluate
```

## Structure

```
.claude/skills/
├── plan/
│   ├── SKILL.md          # Skill definition
│   └── REFERENCE.md      # Sprint contract template + examples
└── evaluate/
    ├── SKILL.md          # Skill definition
    ├── rubric_code.md    # Code evaluation rubric
    └── rubric_research.md # Research evaluation rubric
```
