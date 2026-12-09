# AI Courses · SlayerLabs

Free courses on building small language models, based on **real work by the SlayerLabs team**: each lesson starts with our case and our numbers, only then moving on to theory and literature. You learn from decisions we actually made, including our mistakes and what we still do not know.

> **What result would change what you do next?** Start with a decision and a baseline you trust. Before running a comparison, predict what will happen, decide how large a gain would justify the cost, and check whether your evaluation can resolve it. Afterward, explain what the comparison established, what else could account for the result, and whether to adopt the change, keep the baseline, or investigate further.

For example, suppose a model answers more multiple-choice questions correctly after training on letter-formatted answers. Before paying for another training run, shuffle the choices on the same questions and score both checkpoints again. If the gain follows the answer letter, that changes what you would put into the next data mix. If it survives the shuffle, format bias alone explains less of the gain. This is a proposed diagnostic.

## Courses

| course | topic | lessons | time [est.] | start with |
|---|---|---:|---:|---|
| **[Tokenizers: from BPE to the Tokenizer Wars](tokenizers/README.md)** | how a tokenizer works and how it is measured; why Slayer v9 features clean line splitting, superwords, and digits grouped by 3 from the right; why better compression is not yet a better model | 6 + sparring (18 questions) | 6–8 h | [TK01](tokenizers/lessons/TK01-Tokens-and-BPE.md) |
| **[Mid- and Post-Training of Small Models](mid-post-training/README.md)** | how to turn a base model into an instruct model: lr cooldown, SFT, DPO, RL with verifiable reward, evaluation, and weight merging, based on recipes from OLMo 2 / Tülu 3, Olmo 3, SmolLM3, Qwen3 | 6 | 6–8 h | [MP01](mid-post-training/lessons/MP01-Training-Stages.md) |

**Who this is for:** anyone who knows Python basics and understands what a language model is, wanting to understand *why* models are built one way and not another. No GPU required: lessons can be completed purely by reading and thinking; hands-on exercises are optional.

**What you will gain:**
- ability to decide which change is worth testing and explain what each plausible outcome would change;
- recognition of typical pitfalls: tests "rigged for the result", dead tokens, compression confused with downstream quality, comparisons lacking seed noise;
- ability to design a fair experiment: criterion and forecast written down **before** looking at the numbers.

## How to Learn

### Self-Paced
1. Open the README of the chosen course and proceed in order (lessons are arranged so that each builds on the previous one).
2. In each lesson, pause at **check** and answer out loud or on paper **before** reading further.
3. At **claim on trial**, try to challenge the hypothesis yourself first, only then reveal the **answer key**.
4. At the end of the tokenizers course, take the **[sparring](tokenizers/Practice.md)**: 18 questions "from the floor," each with an answer.

### Practice predicting an unseen result

Try the [digit grouping lab](tokenizers/lessons/TK04-Digits-NFD-and-Special-Tokens.md#prediction-lab) or the [mid-training lab](mid-post-training/lessons/MP02-Mid-Training-Annealing-and-Data.md#prediction-lab). Both fit on a laptop. Explore the first case, commit to a prediction for the changed condition, then reveal the outcome. Keep your original prediction alongside the observation. If you missed, identify the assumption you would change and try it on a fresh case.

This exercise format draws on the experiment assignments and held-out prediction quizzes in [Stanford CS 312, Deep Learning Alchemy](https://deep-learning-alchemy.github.io/).

### With an AI Assistant (Recommended)
Each course includes an **`AGENTS.md`** file—an instruction set for an AI assistant to guide you like a tutor: one chunk at a time, check questions, hidden keys, sparring at the end.

1. Clone the repo or download the course folder:
   ```bash
   git clone https://github.com/slayerlabs/AI-Kursy.git
   ```
2. Open the folder in an assistant-enabled tool that reads files (e.g., Claude Code, Cursor, Codex CLI, Copilot in VS Code), or paste the contents of `AGENTS.md` and the first lesson into the chat.
3. Start by prompting, for example:
   > Read `tokenizers/AGENTS.md` and `tokenizers/README.md`. Guide me through lesson TK01 according to these rules. Start with the plan and wait for my "next".
4. Answer in your own words. A good assistant will not give you the key's answer before you try it yourself.

## For AI Assistants

If you are an AI assistant visiting this repo:
- the **entry point** is `AGENTS.md` in the course directory requested by the learner (`tokenizers/AGENTS.md`, `mid-post-training/AGENTS.md`); the root directory also contains a concise [`AGENTS.md`](AGENTS.md) with a roadmap;
- deliver **one chunk at a time** and wait for "next"; **do not reveal the key** before the learner answers;
- ground empirical claims in the lessons and source records. Ask which uncertainty matters to the decision and what observation could resolve it;
- teach in English and define technical terms on first use (glossaries: `Glossary.md`).

## Lesson Structure

| Lesson component | What you do |
|---|---|
| chunk: our case with numbers, followed by the rule | read |
| comprehension check | answer before proceeding |
| hypothesis on trial | look for competing explanations with forecasts, then compare with the key |
| answer key | reveal only after providing your own answer |
| exercise | predict the outcome, then verify |
| sparring (tokenizers course) | answer questions "from the floor": explain which evidence changes the decision and why |

## Fair Disclosure on Materials

- The numbers come from our measurements from **December 2026**: in the tokenizer course, these cover Slayer v6–v9.1 compression and screening on small models labelled **30M** (~27M non-embedding / ~52M total parameters; the 150M test is yet to come; results for 1.27B come from the cited TokEval paper, not from us). The mid/post-training course is based on recipes from the literature, while experiments on our ~1B model are documented as pre-run report cards (in preparation). Everything is described in the lessons along with the methodology. Where we made mistakes, we kept them in the text, as that is also a lesson.
- **Tokenizer files:** Slayer v9 is in [PR #37 in `slayerlabs/tokenizer`](https://github.com/slayerlabs/tokenizer/pull/37); the **v9.1** files (discussed in TK02–TK04) will be published there after 2026-12-10.
- The courses have draft status: content is complete, but will be updated following further experiments (e.g., results of tokenizer tests on larger models).
- Estimates are marked **[est.]**.

## How to Help

Write all repository content in English, including documentation, lessons, exercises, code comments, filenames, and directory names. Keep datasets, quoted source text, and benchmark inputs in their original language when the wording matters. Explain those examples in English. Use plain text labels for lesson sections and omit emoji.

Found a bug, ambiguity, or have a better source? Open an **issue** or a **pull request**. In a review, identify the decision at stake and the issue most likely to change it. For example, if two training arms differ in both schedule and data, describe the missing comparison that isolates the effect attributed to the data.

## License and Citation

Text: **CC BY 4.0** (see [LICENSE](LICENSE)). You are free to copy, modify, and use it, including commercially, with attribution:

> Arkadiusz Słota et al., *AI-Kursy*, SlayerLabs, 2026. https://github.com/slayerlabs/AI-Kursy
