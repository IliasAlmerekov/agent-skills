---
name: agent-grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Post a round in two steps. With more than 4 questions on the frontier, go in batches of up to 4: both steps for one batch, then the next.

**Step 1: brief.** The user scans the round in the terminal, where plain prose is one colour and tires them. Colour comes from Markdown: a `diff` block renders `+` lines green and `-` lines red, and inline code gets an accent. Print each question in this shape, with a rule (`---`) between questions:

````markdown
### Q1. <question title>

<The question and why it matters, one or two sentences, with `identifiers` and `paths` in inline code.>

➡️ **<your recommended answer>**

```diff
+ <what the recommendation gains, 10 words at most>
- <what it costs, 10 words at most>
```
````

Give each question one to three trade-off lines. A calling skill may set its own content for the brief; keep the heading, the colour and the brevity.

**Step 2: options.** Call `AskUserQuestion` with one question per brief:

- `header`: the number and a keyword, 12 characters at most, like `Q1 Storage`.
- `question`: the question in one sentence, so it reads without the brief above.
- `options`: first your recommended answer, its label ending in `(Recommended)`, with the main reason as its description. Then one to three alternatives, each with its main cost as its description.

The dialog adds a free-text answer by itself; read text there as the user's own answer or as pushback. An open question, one without discrete options, stays out of the dialog: print its brief after the dialog's answers arrive and let the user reply in chat.

Without `AskUserQuestion`, list the alternatives under each brief as `A`, `B`, `C`, and word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

After that confirmation, when the session settled something to build and the calling skill does not write the spec itself, offer to record it with the "agent-to-spec" skill, and call it on a yes. The readiness mark is `(grilled)`.
