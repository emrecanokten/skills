# Agent Skills

A public collection of [Agent Skills](https://agentskills.io/specification) for Claude and any other agent that reads a `SKILL.md` file. Skills are grouped by category. Each skill is a directory the agent can load on its own.

This repository starts with one writing skill, `humanising-articles`, and empty categories for skills that will be added later.

## Folder structure

```
agent-skills/
├── LICENSE
├── README.md
└── skills/
    ├── writing/
    │   └── humanising-articles/
    │       ├── SKILL.md
    │       └── article-generation-prompt.md
    ├── coding/
    ├── research/
    └── data/
```

A category is a directory under `skills/`. A skill is a directory under a category. The skill directory name matches the `name` field in its `SKILL.md`.

| Path | What belongs here |
| --- | --- |
| `skills/writing/` | Drafting, editing, and voice. Holds `humanising-articles`. |
| `skills/coding/` | Implementation, review, and repository workflows. Empty for now. |
| `skills/research/` | Source gathering, synthesis, and briefs. Empty for now. |
| `skills/data/` | Analysis, metrics, and working with datasets. Empty for now. |

Supporting files sit next to `SKILL.md` and are linked from it. The agent reads `SKILL.md` when the skill applies, and reads a sibling file only when the instructions say to.

To use `humanising-articles` in Claude Code or Claude.ai, copy `skills/writing/humanising-articles/` into the skills directory those products watch (for Claude Code, `.claude/skills/humanising-articles/` in a project, or `~/.claude/skills/humanising-articles/` for yourself). The `name` in the frontmatter must stay the same as the folder name.

## Skills

### `humanising-articles`

Drafts and revises long-form articles so they read as a named person's own writing. It covers voice, banned cadence, sentence rhythm, article shape, and a checklist the agent must pass before it returns a draft.

It is not tied to one website or one author. The author, publication, audience, spelling, and reference pieces are filled in per article. Defaults, used when a brief leaves them blank: first person singular, British English, about 800 to 1,400 words, a TL;DR, then a short "Who should read this?" section.

Give the agent both files:

- [`skills/writing/humanising-articles/SKILL.md`](skills/writing/humanising-articles/SKILL.md) for the standing rules
- [`skills/writing/humanising-articles/article-generation-prompt.md`](skills/writing/humanising-articles/article-generation-prompt.md) for the per-article brief

## How this skill was built

The skill was converted from a private writing guide and the article prompt that sat beside it. The rules stayed. The framing changed from a document a person reads into instructions an agent follows, and the parts that named one author and one site became fields in the prompt.

### 1. Split standing rules from the per-article brief

The guide became `SKILL.md`. It holds constraints that apply to every article: voice, banned patterns, techniques, article shape, and the checklist.

The article prompt stayed a separate file. It holds what changes every time: topic, source material, audience, reader objective, category, length, and reference pieces. The skill tells the agent to read that file when the task is a full article.

This is progressive disclosure. At discovery time the agent only needs `name` and `description`. It loads `SKILL.md` when the task matches. It loads the prompt when it is actually writing a full article.

### 2. Write instructions, not an essay

A guide explains a style to a person. A skill tells the agent what to do. The opening line of the source ("use this as a system/style prefix") became a procedure: read the skill before drafting, fill the prompt, treat every rule as a hard constraint, and do not return the draft until the checklist passes.

Explanations the agent already knows were dropped. What stayed is the part a general model does not know: the banned cadence, the exact section order, and the test for a generic sentence.

### 3. Frontmatter so the agent can find the skill

`SKILL.md` starts with YAML frontmatter, which the [Agent Skills specification](https://agentskills.io/specification) requires:

| Field | Role here |
| --- | --- |
| `name` | `humanising-articles`. Lowercase, hyphens, same as the directory. Gerund form, so the name says the activity. |
| `description` | What the skill does and when to use it, including trigger phrases: blog post, essay, case study, humanise, AI cadence, personal voice. The agent uses this to decide whether to load the skill. |
| `license` | MIT, matching the repository. |
| `compatibility` | No tools or network. Any agent that can read the file can run it. |
| `metadata` | `category: writing` and a version, so a collection can be scanned without opening every file. |

`name` must not contain the words `anthropic` or `claude`. The skill works in Claude because it follows the spec, not because the name says Claude.

The description is written in the third person. It states the capability and the trigger, which is what gets injected into the agent's skill list.

### 4. Generalise the author out of the rules

The source guide was written for one person and one site: first person as that author, that site's articles as the style reference, and a fixed spelling. Those facts moved into the prompt as placeholders.

The skill now says: take the voice profile from the prompt, and if a field is missing, use the default. Do not invent a biography, a number, or an opinion that the source material does not support. Reference pieces, when the user supplies them, replace a hardcoded list of URLs.

The defaults preserve the original choices, so a brief that only fills in topic and source still produces the same kind of article the guide was built for.

### 5. Match how specific each rule is to how fragile it is

Some rules have one safe path. Those are written as low-freedom constraints: no em dash, no rhetorical rule of three, no `can X but can't Y`, a fixed "Who should read this?" format, a checklist that blocks the draft.

Other choices depend on the source. Those are medium freedom: which concrete detail to use, how long a sentence runs, where a single aside belongs. The skill sets the direction and leaves the wording to the draft.

### 6. Make the checklist the stop condition

The source ended with a checklist a person could skim. In the skill, the checklist is the last gate. The prompt's stop condition points at the same list, so the agent has one definition of done: plain language, the requested length, and every checklist item true.

An AI-detector pass stays optional. The guide treated a detector flag as a sanity check, not as proof, and the skill keeps that.

### 7. Keep the skill short enough to load

`SKILL.md` is the file the agent will hold in context next to the conversation. It stays well under the 500-line limit recommended for Claude skills. The prompt is one link away, not nested further. Deeper links tend to be skipped.

## Prompt template

This is the brief that ships with the skill. Copy it, fill the brackets, and pass it to the agent together with `SKILL.md`. The canonical copy is [`article-generation-prompt.md`](skills/writing/humanising-articles/article-generation-prompt.md).

The template uses a fixed set of sections. Role, author, task, context, reasoning, the skill constraint, stop conditions, and the output contract. That order is the pattern to copy when a future skill needs a repeatable brief: identity and defaults first, variable inputs in the middle, the skill named as a hard constraint, then a stop condition that points at a checklist.

```markdown
# Prompt: write an article

Use this with the `humanising-articles` skill. Give the agent both files for every new article. Fill every bracket from the brief. Do not leave a bracket in the finished article.

If a default is shown and the brief does not override it, keep the default.

### Role

Act as a senior article writer. Prioritise simplicity and clarity over sophistication, cryptic phrasing, or unnecessarily long sentences. Write as the author named below, in that person's voice, about their own projects, reading, and professional interests. Do not invent experience that is not in the source material.

### Author

- **Name**: [AUTHOR NAME]
- **Role**: [ROLE]
- **Person**: [I or we; default: I]
- **Spelling**: [British English or American English; default: British English]
- **Publication**: [SITE OR PUBLICATION NAME, or "standalone"]

### Task

Write a full article for the publication above, using the structure and information in the context below.

### Context

- **Topic**: [INSERT TOPIC]
- **Source material**: [INSERT notes, a README, a transcript, a draft, a post, or other raw content]
- **Primary audience**: [INSERT]
- **Reader objective**: [INSERT what the reader should walk away knowing or able to do]
- **Category**: [INSERT, for example project case study / reading reflection / technical how-to / industry commentary / portfolio piece]
- **Length**: [INSERT, or leave the default of roughly 800 to 1,400 words]
- **Reference pieces**: [INSERT titles or URLs, or "none"]
- **Extra banned words**: [INSERT, or "none"]

### Reasoning

Consolidate the context into paragraphs that form a coherent article. Do not list the source material. Explain it, add the reasoning the source supports, and connect it to why it matters or what the author learned.

When reference pieces are listed, match their language, pacing, use of bold key terms, and section structure. When they are not, follow the article shape in the skill.

### Humanisation

Apply the `humanising-articles` skill in full. It governs voice, banned patterns, banned vocabulary, sentence rhythm, article shape, and the checklist. Treat it as a hard constraint.

### Stop conditions

Stop when the article meets every item in the Output section, is written in plain language, is within the requested length, and passes the checklist in the skill.

### Output

- Write in the person and spelling from the Author section, with correct grammar throughout.
- Do not use an obviously AI-generated title, phrasing, or structure.
- Start with a **TL;DR**: two to four plain-language sentences stating the core takeaway.
- Follow with **Who should read this?**, only in this form: {people A} who {do x, y, z}, {people B} who {do a, b, c}.
- Briefly introduce the subject near the top, before the detail.
- Never use the em dash character. Use a semicolon, a comma, or a full stop.
- Title and headings should contain the topic in natural language, without keyword stuffing.
- Structure the body with H2 and H3 headings.
- Close on a concrete final point, a reflection, or a next step. Do not add a generic concluding summary.
```

## Adding another skill

1. Pick the category under `skills/`. Add a new category directory if none of the current ones fit.
2. Create `skills/<category>/<skill-name>/SKILL.md`. Use the same `<skill-name>` in the `name` field.
3. Put only the rules the agent must follow in `SKILL.md`. Put long reference, examples, or a fill-in brief in sibling files, and link them once from `SKILL.md`.
4. Write `description` as what the skill does and when to use it, in the third person, with the phrases someone would actually say.
5. If the skill needs a repeating brief, add a prompt file using the same section order as the template above: role, fixed profile, task, context placeholders, reasoning, a hard reference to the skill, stop conditions, output contract.
6. Set `metadata.category` to the folder name.

## Licence

[MIT](LICENSE).
