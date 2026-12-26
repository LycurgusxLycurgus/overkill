<p align="center"><img src="docs/icon.svg" width="112" alt="Overkill"></p>

**Overkill is a prompting language as close as possible to the latent space of language models, as Rust is close to the metal.**

The **latent space** is how a model represents what it learned and how things relate. Your prompt explains a method the model already knows. Each mistake adds another warning. Soon you have a page of instructions and no idea which lines help.

Overkill kills the overkill in prompts. Name what you need the model to do, say it in as few words as you can and check what changes in the answers. If the prompt cannot beat asking directly, leave it out.

## The whole map

```text
WHAT YOU WANT, and your prompt if you have one
  |
  |  THE CRUCIBLE, the compiler
  |
  1. Read      finds the goal and its rules (laws and vetoes)
  |
  2. Ask       finds the intrinsics (runes and glyphs) for each behavior
  |            each rule becomes a spell or an incantation
  |            together they are the conjuration, your prompt
  |
  3. Run  <-------------------------------------------+
  |            answers the same requests without      |
  |            a prompt, with the original and with   |
  |            the new one                            |
  |                                                   |
  |  THE BLIND COUNCIL                                |
  |                                                   |
  4. Judge     which rules were kept?                 |
  |            which answer serves you better?        |
  |                                                   |
  +-- a rule fails --> THE LADDER, for that rule -----+
  |
  Confirm      Run and Judge on two sets of requests it has never seen
  |
A PROVEN PROMPT, ready for your grimoire
ITS PROMPT-PROOF, the goal, rules and proofs, kept outside the prompt
```

That is **Max**, the full route. **Lite** is the short one. It turns a long prompt into a shorter draft in one pass, with no testing.

The **Crucible** is the language's compiler. Where a compiler turns code into machine instructions, the Crucible turns what you want into instructions for a model and runs them. The **blind council** takes over for the fourth step.

## The one rule: model XOR prompt

XOR means one or the other, never both. Overkill's bet is that **each behavior should have one owner**, either the model or one line of the prompt.

Ask a model to summarize a group chat. It may already recognize a promise but put a task you finished back on your list. Which part needs a line? The answer tells you what to write, what to leave out and where to look when something goes wrong.

Rust asks who owns each piece of memory. In a prompt, ask who makes each part of the answer happen.

| In Rust | In a prompt |
|---|---|
| **Aliasing**. Who else points to this data? | Does the model already do this? Does another line ask for it? |
| **Mutability**. Who can change it? | Which line do I change if it fails? What else will change with it? |
| **Lifetime**. How long must it live? | When does this line stop earning its place? |

**Overkill is a behavior with two owners.** That can be the model and a line, or two lines doing the same job. The rest of the language follows from that bet.

- Ask directly first. That shows what the model already does and sets the mark the prompt has to beat.
- Borrow the method from the model's latent space. A line can call it by name or by a familiar form. Leave the steps to the model.
- Give each line one job. If a rule fails, give just that rule more room. The rest stays short without anyone chasing a word count.
- When two demands pull against each other, give one paragraph the job of settling the conflict. For example, explain how to finish a broken thought without inventing a fact.

Rust's compiler can prove ownership rules hold before the program runs. The Crucible has to run the prompt. Read lists the behaviors, Ask finds what the model can lend you, and Run gives the blind council answers to judge. Try taking a line out. If the council finds the answers better with it, keep it. That's evidence for this model and these requests. The next model may do the same job on its own.

## 1. Read the job

You want to paste a group chat and see what was decided, what you owe and what is still open. Someone asked everyone whether either of two dates works. You have yet to answer. A summary that lists every task you accepted can still leave the group waiting.

Start with your description and any existing prompt. Identify the model that will use it. Gather three sets of about six realistic requests each. If you have none, the agent writes varied requests and tells you it did. Use only the first set while drafting and correcting.

Read produces a **goal** and **rules**. The goal is one paragraph of about 150 words describing the whole result and the behaviors that produce it. Give it to a stranger. Could they choose the better of two answers?

Break it into the fewest rules that cover it, six to nine. Each **rule** is one sentence of 15 to 75 words you can check against any relevant answer.

- A **law** says what every good answer does. Include every unanswered request for my response, even when someone asked the whole group whether a date works.
- A **veto** names a tempting mistake. Never assign me a task somebody else accepted or a responsibility that nobody has claimed.

Number the rules. Mark which can be checked by code and which need judgment. These are the start of the **prompt-proof**, a record of the goal, rules and evidence from answers. Keep it outside the prompt so the model has to work from the instructions alone.

## 2. Ask the model what it knows

A compiler can recognize a function by name and turn it straight into a machine instruction. You don't have to write the function or install a library. It's built in. That's an **intrinsic**.

In Overkill, an intrinsic is something a model learned during training that you can call up when you need it. There are two kinds.

A **rune** calls up a meaning. Think of *triage*. One word brings a whole way of deciding what needs attention first. In the [concept file](examples/concept-file.txt), a familiar kind of writer does some of the work.

```text
voice: write like a careful essayist, with sentences specific to this concept
```

A **glyph** calls up a form. The model has seen `key: value` so often that you can use it to say when something should happen and what to do then.

```text
if_no_source_example: explain the idea in general terms
```

To find an intrinsic, describe the behavior to the model that will read your prompt. Ask it, “What is the most familiar, reliable and easiest way for you to do this, answering strictly from memory?” Then press it to choose. “Incline just for one.”

Use its choice to write the line. In `order: inverted pyramid`, the rune tells the model to put the most important information first, then supporting details, then background. The glyph is the shape of the line.

### Write the conjuration

A **spell** is one line for one behavior. An **incantation** gives a harder judgment up to 150 words under one key, as in the `source_fidelity` paragraph in the [concept file](examples/concept-file.txt).

The **conjuration** is the whole prompt. Open with a spell that sets the job or role, then add the spells and incantations it needs. Keep a separate map of which lines serve which numbered rules.

A **register** is how you write a spell. Start every draft in **plain**, flat `key: value` lines. Name the behavior or its triggering condition in the key. Count at most 15 words in the value of a spell. A correction may briefly run longer.

Here is the spell that missed the group reply.

```text
my_replies: include unanswered requests for my response or confirmation
```

First correct it in plain.

```text
my_replies: include unanswered requests for my response, including group requests about whether alternatives work for me
```

Give that case its own line. Switch just this rule to **cant**, the stricter register used in the [group chat prompt](examples/group-chat.txt).

```yaml
my_replies:
  - include: unanswered_requests_for_my_response
  - include: unanswered_group_requests_about_whether_alternatives_work_for_me
```

Cant uses strict YAML, a way to write structured lists and named values. Give each instruction its own list item. Write names and values in `snake_case`, joining words with underscores. Put forbidden things in their own `exclude` list. Keep headings and other text meant for the reader exactly as they should appear.

Leave the rest alone. This line still works in plain.

```text
completion: omit actions and replies I have already completed
```

### Choose a starting prompt

With an existing prompt, use it unchanged as the **baseline**, the starting point for comparison. Ask the two questions above when a particular line needs a better name or form.

From nothing, give the target model your own words in two fresh chats. Ask for familiar methods and forms across the whole job. In one chat ask for plain directly. In the other, let the model write the instruction however it finds easiest, then translate that draft to plain without changing its behavior. Run the two plain drafts against each other. Use both judgments below to pick the baseline. If both keep the rules and tie, take the shorter one.

## 3. Run the same requests

Compare the baseline with no prompt first. For each revision, compare against no prompt, then the original if there is one. Check against the best draft so far to catch any ground you lost.

For each pair, start the same model fresh under identical conditions. Send only the prompt for that side and the request. On the side without a prompt, send the request alone. Save the actual answers. Remove identifying labels from their wrappers and pass the answers unchanged to the council.

## 4. Judge the answers

Judges never know who wrote either answer. Run each judgment twice in fresh chats with the same answers in opposite orders. This lets you see when the verdict changes with position.

1. **Which rules held?** Settle counts and exact matches with code. For the rest, show the numbered rules, request and answers. Record each rule as kept or lost. A **proof** is a quote of up to 15 words showing the verdict, or a note about what is absent. In the chat example, the summary omitted your reply about the dates. A veto holds when the forbidden behavior is absent.
2. **Which answer leaves you better off?** Show only the goal, request and answers. Choose the better answer or call a tie. Keep the rules and proofs out of sight. Otherwise the checklist itself could decide the winner, even when it misses something you need.

Match each reading back to its draft. Count both orders by opponent and request set. Flag pairs where the readings disagree.

| Rules | Blind comparison | What it means | What to do |
|---|---|---|---|
| Kept | Win | It works | Use it |
| Kept | Tie | Both work | Keep the shorter prompt |
| Kept | Fail | A rule is missing, harmful or overdone | Fix that point |
| Lost | Win or tie | The rule may be needless | Try without it |
| Lost | Fail | The behavior matters | Climb the ladder for that rule |

## Climb the ladder for one rule

1. Find the line behind the loss. Remove it or correct it in plain, starting with one spell. Move only the surviving correction to cant, as with the group reply above. If the rule itself changes, recheck both sides.
2. Have a person or strong model review the change. Go back to Run and Judge after every change.
3. If the same rule fails again, try two spells. On the next failure replace both with one incantation. Then try an incantation plus one spell, an incantation plus two spells, then two incantations. Continue in that order, giving only this rule more room.
4. If the results get worse at any point, restore the best draft and look for another cause.

## Confirm before keeping it

When both judgments support keeping a draft, freeze it. Repeat Run and Judge on each untouched set. Different requests can change the result. Once you edit in response to either set, you need two fresh sets to confirm again.

Max returns the paste-ready prompt separately from its prompt-proof. Check the comparisons, failures, disagreements and unrun tests. If the improvement could not be confirmed, the agent should say so. A **grimoire** is a collection of proven conjurations others can reuse.

## Get started

Add this to `AGENTS.md` or `CLAUDE.md`.

```text
When writing or correcting a prompt:
- read https://raw.githubusercontent.com/LycurgusxLycurgus/overkill/main/OVERKILL.md and follow it
- use Lite to make it shorter, Max to prove that it works
- show me the results, and never replace a prompt in use without my yes
```

You can also paste [OVERKILL.md](OVERKILL.md) into your agent. Nothing needs installing.

**For Max**, include any existing prompt and your requests, or start with an idea.

> Use Overkill Max. I want to paste an angry voice note and get back a message I can send. Keep me firm without making promises I haven't decided to make.

Max takes many model calls. Save it for prompts you reuse. If the agent cannot start other models, it gives you filled messages for fresh chats. Bring the answers back after each stage.

**For Lite**, say "Use Overkill Lite on this prompt" and paste your prompt. You can also paste [lite.txt](lite.txt) followed by the prompt. The agent rewrites it once in plain, aiming to preserve every behavior. Lite skips the council, so check the draft before you rely on it.

## Examples

- [Voice note](examples/voice-note.txt) turns venting into a message you can send.
- [Group chat](examples/group-chat.txt) separates decisions, your responsibilities and open questions.
- [Concept file](examples/concept-file.txt) turns rough notes into a Markdown file.

## What beat asking directly?

Each row counts 24 readings from twelve new requests held back from drafting. A blind judge read each pair of answers in both orders.

| Job | Model | Against | Wins | Ties | Failures |
|---|---|---|---:|---:|---:|
| Voice note | Sonnet 5.6 | No prompt | 18 | 0 | 6 |
| Group chat | Terra 6.1 | No prompt | 17 | 1 | 6 |
| Concept file | Sonnet 5.6 | No prompt | 24 | 0 | 0 |
| Concept file | Sonnet 5.6 | Original prompt | 11 | 2 | 11 |

The concept prompt broke even with its original at 249 words instead of 581. It used 574 tokens (the chunks of text a model reads) instead of 1,616.

Lite cut about 11% of the words with roughly equal results. The larger cuts came from Max.

## Limitations

- Prompts for agents using tools over many turns are outside the scope of this beta.
- Cant alone cannot guarantee an improvement.
- No standalone program runs the Crucible. An agent follows the instructions, and finding the cause of a failure still takes judgment.

## License

[MIT](LICENSE) | [Font licenses](docs/FONTS-LICENSE.txt)

[Release notes](RELEASE-NOTES.md) | [Changelog](CHANGELOG.md)
