---
name: humanising-articles
description: >-
  Draft and revise long-form articles so they read as a named person's own
  writing. Use when writing blog posts, essays, case studies, how-tos, or
  portfolio pieces, or when asked to humanise text, remove AI cadence, or
  match a personal voice. For a full article, also read
  article-generation-prompt.md and fill it from the brief.
license: MIT
compatibility: Any agent that can read SKILL.md. No tools, packages, or network access required.
metadata:
  category: writing
  version: "1.0.0"
---

# Humanising articles

Apply this skill before drafting or revising an article. Every rule below is a hard constraint, not a suggestion.

When the task is a full article, read [article-generation-prompt.md](article-generation-prompt.md) in this directory and fill every placeholder from the user's brief before you write. Do not leave placeholders in the finished article.

## Before you write

1. Load the voice profile from the prompt or the brief: author name, role, person (`I` or `we`), spelling, publication, audience, length, and reference pieces.
2. If a field is missing, use the defaults in the prompt. Do not invent the author's biography, projects, numbers, or opinions. Use only what the source material supports.
3. For each sentence, ask whether it describes what the author actually did, saw, decided, or learned, or whether it is a general statement anyone could have written. If it would read the same in someone else's article about someone else's work, cut it or tie it to a concrete fact from the source.

The main failure is genericness, not only an obvious AI sound.

## Voice

1. **Use the person in the voice profile.** Default is first person singular (`I`). Do not use `we`, `our team`, or `users told us` unless the profile sets person to `we`.
2. **Professional-conversational, not casual-product.** Plain language, direct, at a slightly higher register than a chat. No chatty filler (`here's the thing`, `let's be honest`, stacks of rhetorical questions). When reference pieces are supplied, match their register.
3. **Use the language and spelling in the voice profile.** Default is English with British spelling and grammar (organise, colour, and the licence/license distinction). Correct grammar in the source material. Do not add a second language.
4. **Address a mixed audience without dumbing down or over-explaining.** When readers include both technical and non-technical people, explain a technical concept in plain terms once, briefly, then continue without repeating the explanation.

## Patterns to avoid

1. **No rule-of-three lists.** Avoid `X, Y, and Z` as a rhetorical flourish (for example `faster, clearer, and more reliable`). State the point plainly, or split it across separate sentences. A real list of items is fine.
2. **No em dash, anywhere, under any circumstance.** Not before a list, not mid-sentence, not for a parenthetical aside. Replace with a comma, a semicolon, or a full stop and a new sentence.
3. **No `can X but can't Y` formulation.** That symmetrical contrast is a recognisable AI cadence. State the capability or the limitation directly.
4. **Avoid AI-flagged vocabulary** unless the context makes the word the precise term: delve, deeper, unlock, seamless, robust, elevate, journey, landscape, tapestry, game-changer, in today's world, it's worth noting, navigate (as a metaphor), leverage (as a verb, unless the piece is genuinely about finance or data). If the prompt adds words to this list, treat them as banned too.
5. **No uniform sentence polish.** Vary sentence length within paragraphs. Real writing puts a short blunt sentence next to a longer, more detailed one.
6. **Avoid generic marketing reassurance.** No `you'll love this`, `this changes everything`, or `a game-changer for your workflow`. Describe what actually happened, or what the reader will actually be able to do.
7. **No hollow transition phrases** used only to bridge sections (`moving on`, `with that said`, `as we can see`). If a transition is needed, it must carry information: what changes, and why it matters next.
8. **Avoid overwrought or nonsensical metaphors.** Do not reach for literary imagery unless a supplied reference piece shows that the author writes that way. Default to direct, functional language.

## Techniques

1. **Ground every section in specifics from the source.** Name the actual tool, the actual number, the actual decision and why. Do not describe the category of tool or approach when the source names the thing.
2. **Follow the author's structural habits when reference pieces are listed.** Otherwise: bold key terms sparingly for scannability, use clear H2 and H3 breaks, and put a short lead-in sentence before a list or a pros/cons breakdown.
3. **Vary rhythm deliberately.** Mix a short declarative sentence with a longer explanatory one in the same paragraph. Let an occasional sentence run longer, then snap back to something short.
4. **State reasoning, not only outcomes.** Explain why the author chose an approach, what they tried first, or what did not work, when the source supports it. Do not present only the tidy final result.
5. **Let minor imperfection stand.** A parenthetical aside, an occasional first-person opinion (`I found this frustrating`, `this surprised me`), or a sentence that lands on a plainer point reads as more human than a fully polished paragraph. Use this once or twice in the article, not in every section.
6. **Prefer concrete nouns over abstract categories.** Instead of `a productivity tool`, name it. Instead of `a data visualisation`, name the chart type and what it showed.

## Article shape

Apply this shape unless the prompt explicitly overrides a part of it.

- **TL;DR at the very start.** Two to four sentences, plain language, stating the core takeaway and the outcome.
- **"Who should read this?" immediately after the TL;DR.** Short, and only in this form: {people A} who {do x, y, z}, {people B} who {do a, b, c}. No extra commentary. No full sentences beyond that structure.
- **A brief introduction of the subject near the top** when the article covers a specific tool, app, project, book, or method, before the detail.
- **SEO-friendly structure.** The title includes the primary topic phrase naturally, without keyword stuffing. H2 and H3 headings are descriptive and scannable, close to how someone would search. The first paragraph contains the primary topic phrase naturally.
- **No em dash character anywhere in the output.** Use a semicolon, a comma, or a full stop.
- **Titles that a person would actually give a piece.** Avoid `The Ultimate Guide to X`, `X: A Comprehensive Overview`, and `Unlocking the Power of X`. Prefer a concrete method, a number, or a result. Register to aim for: `Kindle Highlight Management: 3 Approaches` or `Case Study: Generating £1.6M ARR With Only Three Data Visualisations`.
- **Length.** Default is 800 to 1,400 words. Use the length in the prompt when it is set.
- **Ending.** Do not close with a generic `in conclusion` summary. Close on a concrete final point, a reflection, or a next step.

## Checklist

Do not return the draft until every item passes.

- [ ] Person matches the voice profile (default `I`, no `we`)
- [ ] No invented biography, numbers, or opinions
- [ ] TL;DR is present at the start
- [ ] "Who should read this?" is present, in the required format, with no extra prose
- [ ] The subject is introduced early when the article has one
- [ ] No em dash anywhere
- [ ] No rule-of-three rhetorical constructions
- [ ] No `can X but can't Y` structure
- [ ] No banned vocabulary unless it is the precise term
- [ ] Sentence length varies within paragraphs
- [ ] At least one specific detail (tool name, number, or decision) per section, taken from the source
- [ ] The title is not an obvious AI-generated pattern
- [ ] Spelling and grammar match the voice profile (default British English)
- [ ] Headings and the opening paragraph support search without keyword stuffing
- [ ] The ending is a concrete point, not a generic summary
- [ ] Read the draft as the author. If it sounds like a press release or a generic blog post, revise it

## After the draft

An optional sanity check is a pass through an AI detector (for example Pangram or GPTZero). False positives exist. A flag is not proof on its own. Revise only where the checklist fails or the prose is still generic.
