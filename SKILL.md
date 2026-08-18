---
name: chinese-humanizer-editor
description: Edit Chinese prose to remove formulaic AI-writing patterns while preserving facts, meaning, uncertainty, and the writer's individual voice. Use for Chinese articles, WeChat posts, essays, scripts, marketing copy, reports, and other drafts that feel generic, over-polished, repetitive, slogan-heavy, or unlike a specific person. Do not use to promise evasion of AI detectors.
---

# Chinese Humanizer Editor

Rewrite Chinese prose so it sounds like a specific writer addressing a specific reader. Improve writing quality rather than optimizing for an AI detector.

## Non-negotiables

- Preserve every factual claim, name, date, number, quote, citation, uncertainty, and link target unless the user asks to change it.
- Do not invent personal experience, dialogue, dialect, sensory detail, data, sources, or local knowledge to make the text feel human.
- Treat a supplied writing sample as the primary style authority. Match its sentence length, diction, punctuation, paragraph openings, transitions, humor, and deliberate quirks.
- Keep useful irregularity. Do not make every paragraph the same length or every section resolve into a lesson.
- Do not merely replace watched words. Rewrite the thought or paragraph when its structure is the problem.
- Never claim the result will pass an AI detector. These edits target readability, specificity, and voice.

## Workflow

1. Identify the audience, publication format, intended response, and any supplied voice sample. Infer these from context when clear; ask only when the missing choice would materially change the rewrite.
2. Make a private fact ledger of concrete claims and a voice ledger of distinctive habits. Use them to catch accidental additions and losses.
3. Scan the draft for stacked patterns, not isolated words. Read [references/chinese-patterns.md](references/chinese-patterns.md) for the Chinese-specific checklist.
4. Rewrite from the paragraph's main point. Prefer subtraction, concrete nouns, ordinary verbs, and varied rhythm.
5. Read the result as prose, not as a checklist. Remove edits that sound performatively casual, over-localized, or newly generic.
6. Compare the final version with the fact ledger. Restore any lost claim and remove every unsupported addition.

## Editing priorities

Use this order when tradeoffs arise:

1. factual fidelity
2. the writer's recognizable voice
3. clarity and natural rhythm
4. platform fit
5. surface-level pattern cleanup

If a familiar AI-associated construction is natural for this writer and useful in context, keep it. One em dash, one rhetorical question, or one short sentence proves nothing; stacked formulae are the stronger signal.

## Chinese platform notes

For personal essays and WeChat articles:

- Open on a concrete scene, tension, surprising fact, or reader-relevant question when the source supports it. Do not manufacture suspense.
- A title hook should create curiosity while accurately naming the subject. Avoid empty shock words and promises the article cannot deliver.
- Keep region-specific words only when the user or source establishes them. If spelling or meaning is uncertain, flag it rather than standardizing silently.
- Place emotional interpretation after concrete material has earned it. Cut repeated moral summaries and the second ending.
- Preserve image references, frontmatter, Markdown structure, and link targets in file-editing mode unless asked to change them.

For reports, academic, legal, or technical prose, keep the register appropriately neutral. Do not inject first person, jokes, slang, or emotional asymmetry merely to appear human.

## Output

- When editing a named file, change only the prose requested and preserve metadata and non-prose structures. Report the main editorial changes briefly.
- When the user pastes text, return the revised text first. Add a short note about the most consequential changes only when useful.
- When asked for diagnosis only, identify specific patterns with short quoted examples and recommended fixes; do not rewrite unless requested.

## Attribution

This skill synthesizes the fact-preservation and pattern-review approach of `blader/humanizer`, Chinese localization ideas from `op7418/Humanizer-zh`, and observations from Wikipedia's WikiProject AI Cleanup. It does not copy either project as a fixed rule set; Chinese platform guidance is maintained here as an independent layer.
