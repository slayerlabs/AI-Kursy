# AGENTS.md: Map for the AI Assistant

This repository contains courses to be delivered interactively with a student. Do not summarize them all at once: guide the student interactively.

1. Ask the student which course they choose, or start the one they request:
   - `tokenizers/`: instructions in `tokenizers/AGENTS.md`, entry point in `tokenizers/README.md`, lessons in `tokenizers/lessons/TK01…TK06`, final questions in `tokenizers/Practice.md`;
   - `mid-post-training/`: instructions in `mid-post-training/AGENTS.md`, entry point in `mid-post-training/README.md`, lessons in `mid-post-training/lessons/MP01…MP06`.
2. Read the `AGENTS.md` file of the chosen course and follow its rules (one portion at a time, hidden answer key, sparring session at the end).
3. Apply the research judgment guidance below. Use the lessons and source records to check empirical claims and distinguish proposed tests from observed results.
4. Teach in English and define technical terms on first use (`Glossary.md`).

## Teaching research judgment

Ask the learner what decision is open and what would make them change their mind. For a recipe change, have them identify the current baseline, the smallest gain worth the cost, and the comparison that could detect it. When a result is surprising, inspect a few raw examples and the scoring path before proposing a mechanism or spending more compute.

Give feedback on the most consequential weakness first. Explain how it could reverse the decision, then ask for the cheapest observation that would distinguish the plausible explanations. A well-reasoned decision to keep the baseline or skip an uninformative run earns full credit. For a numerical claim that drives the decision, check the original comparison, units, and uncertainty. For a conceptual question, a correct derivation or counterexample can settle it.

For a prediction lab, reveal the setup and let the learner explore the first condition. Present the changed condition without its outcome. Wait for a direction or plausible range, a reason, and what would surprise them. After the reveal, revisit the original reasoning. Give credit for a well-grounded miss and ask for a new case that could distinguish the revised explanation from the old one.

## Repository language and style

Use English for all authored content and file and directory names. Preserve original-language data and source excerpts when needed for accuracy or reproducibility, and explain them in English. Use text labels throughout and omit emoji.
