# Overkill 0.1.5 beta: Find out whether your prompt helps

### Meet Overkill, a prompting language close to the latent space

Your prompt keeps growing. You explain a method the model already knows, then add a warning every time it slips.

Overkill kills the overkill. The latent space is what a model learned in training and how it all connects. Instead of explaining a method again, you call it by its name, and you keep only the lines that change the answer.

This is the first release, and it gives you two ways to work. Lite returns a shorter prompt in one pass. Max starts with your prompt or an idea and shows you whether the answers beat asking directly, where they fall short and what to keep.

**[Try Lite](https://github.com/LycurgusxLycurgus/overkill/blob/v0.1.5-beta/lite.txt) by pasting it into your agent followed by your prompt.**

### Find the one rule worth changing

A group chat summary can list every task you accepted and still miss a question everyone needs to answer. Max checks each rule separately. Then a judge who sees only your goal, the request and two anonymous answers picks the more useful answer. Together those checks tell you when to strengthen a rule and when to try dropping it.

### Before you run Max

Paste [the Max instructions](https://github.com/LycurgusxLycurgus/overkill/blob/v0.1.5-beta/OVERKILL.md), describe your goal and include any existing prompt. Save two fresh sets of requests for the final check. Your original stays in place until you approve a replacement.

Max takes many model calls. If your agent can't start other models, use the messages it gives you in fresh chats.

### How often did a prompt beat asking directly?

Each row counts 24 readings from twelve new requests.

| Job (24 readings) | Model | Wins | Ties | Failures |
|---|---|---:|---:|---:|
| Voice note to message | Sonnet 5.6 | 18 | 0 | 6 |
| Group chat to decisions and tasks | Terra 6.1 | 17 | 1 | 6 |
| Rough notes to concept file | Sonnet 5.6 | 24 | 0 | 0 |

**The prompts won 17 to 24 of 24 readings per job.** The concept prompt also did the same work as the original with about a third of the tokens (574 instead of 1,616). Across 24 readings it won 11, tied twice and lost 11.

Claude Opus 5.6 judged each pair blind in both orders. These results cover three jobs with one judge family.

### Changelog

- Lite shortens an existing prompt in one pass.
- Max writes or corrects a prompt, checks its rules and compares answers blind.
- Three ready-to-use examples cover voice notes, group chats and concept files.
