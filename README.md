# Skills

A public collection of skills for Claude and any other agent that reads a `SKILL.md` file. The format follows the [skills specification](https://agentskills.io/specification). Skills are grouped by category. Each skill is a directory the agent can load on its own.

## Folder structure

```
skills/
├── LICENSE
├── README.md
└── skills/
    ├── writing/
    │   └── humanising-articles/
    │       ├── README.md
    │       ├── SKILL.md
    │       └── article-generation-prompt.md
    ├── coding/
    ├── research/
    └── data/
```

A category is a directory under `skills/`. A skill is a directory under a category. The skill directory name matches the `name` field in its `SKILL.md`.

| Path | What belongs here |
| --- | --- |
| `skills/writing/` | Drafting, editing, and voice. |
| `skills/coding/` | Implementation, review, and repository workflows. |
| `skills/research/` | Source gathering, synthesis, and briefs. |
| `skills/data/` | Analysis, metrics, and working with datasets. |

`SKILL.md` is the file the agent loads. Notes for people, including how a skill was built, live in that skill's own `README.md`. Supporting files sit next to `SKILL.md` and are linked from it. The agent reads a sibling file only when the skill tells it to.

## Skills

| Skill | Category | What it does |
| --- | --- | --- |
| [humanising-articles](skills/writing/humanising-articles/) | writing | Drafts and revises articles in a named person's voice. Rules are in `SKILL.md`. The fill-in brief and the method used to build the skill are in that folder's [README](skills/writing/humanising-articles/README.md). |

`coding`, `research`, and `data` are empty and ready for later skills.

## Adding a skill

1. Pick a category under `skills/`, or add a new category directory.
2. Create `skills/<category>/<skill-name>/SKILL.md`. Use the same `<skill-name>` in the `name` field.
3. Put only the rules the agent must follow in `SKILL.md`. Put a fill-in brief or long reference in a sibling file, and link it once from `SKILL.md`.
4. Write `description` in the third person: what the skill does, and when to use it.
5. Add a `README.md` in the skill folder for people. Set `metadata.category` to the folder name.

[humanising-articles](skills/writing/humanising-articles/README.md) is the worked example, including the prompt-template pattern.

## Licence

[MIT](LICENSE).
