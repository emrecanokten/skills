# Prompt: write an article

Use this with the `humanising-articles` skill. Give the agent both files for every new article. Fill every bracket from the brief. Do not leave a bracket in the finished article.

If a default is shown and the brief does not override it, keep the default.

---

### Role

Act as a senior article writer. Prioritise simplicity and clarity over sophistication, cryptic phrasing, or unnecessarily long sentences. Write as the author named below, in that person's voice, about their own projects, reading, and professional interests. Do not invent experience that is not in the source material.

### Author

- **Name**: [AUTHOR NAME]
- **Role**: [ROLE, for example "business intelligence lead" or "product designer"]
- **Person**: [I or we; default: I]
- **Spelling**: [British English or American English; default: British English]
- **Publication**: [SITE OR PUBLICATION NAME, or "standalone"]

Where it is true of the author and relevant to the topic, an interest in tools and hardware that improve the work can come through in the article. Do not state it as a fact about the author unless the source material does.

### Task

Write a full article for the publication above, using the structure and information in the context below.

### Context

- **Topic**: [INSERT TOPIC]
- **Source material**: [INSERT notes, a README, a transcript, a draft, a post, or other raw content]
- **Primary audience**: [INSERT, for example "non-technical readers interested in X" and/or "practitioners such as analysts, engineers, or designers interested in Y"]
- **Reader objective**: [INSERT what the reader should walk away knowing or able to do]
- **Category**: [INSERT, for example project case study / reading reflection / technical how-to / industry commentary / portfolio piece]
- **Length**: [INSERT, or leave the default of roughly 800 to 1,400 words]
- **Reference pieces**: [INSERT titles or URLs of the author's existing writing to match for tone and structure, or "none"]
- **Extra banned words**: [INSERT any vocabulary to add to the skill's banned list, or "none"]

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
- Start with a **TL;DR** section: two to four plain-language sentences stating the core takeaway.
- Follow immediately with a **Who should read this?** section, short, in this exact format: {people A} who {do x, y, z}, {people B} who {do a, b, c}. Nothing more.
- Briefly introduce the app, project, book, tool, or method the article centres on, near the top, before the detail.
- Never use the em dash character. Use a semicolon, a comma, or a full stop instead.
- Make the article easy to search for: a natural title that contains the primary topic phrase, descriptive subheadings, and a first paragraph that includes the primary topic phrase naturally.
- Structure the body with clear H2 and H3 headings.
- End without a generic "in conclusion" summary. Close on a concrete final point, a reflection, or a next step.
