# Iterforge

**Turn repeated feedback into a reusable agent workflow.**

Start with a recurring task, a representative input and an example of acceptable work. Iterforge researches relevant approaches, tries a procedure, then checks it on a different input before recommending reuse.

[Instructions](SKILL.md) · [Practical guide](GUIDE.md) · [Stock-count exercise](examples/stock-counts.md)

![Iterforge workflow](assets/iterforge.svg)

## Install

```sh
npx skills add raze-raptor/iterforge
```

Alternatively, copy the entire repository into the agent’s skills directory as `iterforge`. Keep the guide and examples beside `SKILL.md`.

## Example prompts

> Build a repeatable asset export check. Compare the first model with an approved reference, then try a second model with a different pivot.

> Standardise a monthly report. Test blank quantities, measured zeros and duplicate rows before saving the procedure.

## What to expect

The result includes the workflow, trial evidence and unresolved checks. Without a runnable example the procedure stays a draft.

## Reuse

[Zlib licence](LICENSE). Commercial use and redistribution are allowed. Keep the notice, mark modified sources and credit the original authors accurately.
