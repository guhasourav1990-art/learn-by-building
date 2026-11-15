# AIDLC explained: the AI Development Lifecycle

A plain-language guide to one idea: **let AI help at every stage of building software, and hold it to the same rules as a person.**

People use the term in slightly different ways. This page is how I use it.

## The short version

In the usual software lifecycle, people plan, design, write, review, test, release and run software. In an AI development lifecycle, an AI assistant takes part in each of those stages. It does not get a private shortcut. Whatever it produces goes through the same pull request, the same checks and the same approval as a human change.

Think of a new team member who types very fast and never gets tired, but who has no memory of last week and will sometimes be confidently wrong. You would give that person good instructions, small tasks and a reviewer. That is the whole method.

## The picture

```mermaid
flowchart LR
  I["Intent: a request in plain language"] --> S["Spec: what and why, agreed by a person"]
  S --> P["Plan: small steps"]
  P --> C["AI writes the change"]
  C --> PR["Pull request"]
  PR --> CH["Automatic checks: tests, policy, security scan"]
  CH --> H["Human review and approval"]
  H --> D["Normal release pipeline"]
  D --> O["Run and observe"]
  O -->|"what we learned"| S
  CH -.->|"failed: back to the AI with the error"| C
```

## Stage by stage

| Stage | What the AI does | What the person does | The control that stays the same |
|---|---|---|---|
| Intent | Asks questions until the request is clear | States the goal and the limits | Nothing is built from a vague request |
| Spec | Drafts the "what and why" | Corrects and agrees it | The spec is a file in the repo, reviewed like code |
| Plan | Splits the work into small steps | Checks the order and the risk | Each step is small enough to review |
| Build | Writes code, tests and docs | Answers questions, steers | Works on a branch, never on main |
| Check | Reads failures and fixes them | Watches for repeated failure | Tests, policy and security scans must pass |
| Review | Explains the change in the pull request | Reads, questions, approves or rejects | A person approves every merge |
| Release | Nothing special | Nothing special | The same pipeline as any change |
| Run | Summarises logs, suggests a cause | Decides and acts | The AI can read, and only proposes changes |

## Five rules that make it safe

1. **Same path for everyone.** The AI proposes through a pull request. It has no other way to change anything.
2. **Least access.** It can read what the task needs and write only to its branch. It never holds production credentials.
3. **Context is written down.** Standards, module lists and "how we do things here" live in files the AI reads each time, because it does not remember yesterday.
4. **Checks before people.** Machines catch the cheap mistakes (format, tests, policy, secrets) so the reviewer spends time on judgement.
5. **A person owns the result.** The approver is accountable, exactly as for a human author.

## Why this matters for infrastructure

Infrastructure mistakes are expensive: an open network rule, a deleted database, a surprise bill. That makes the controls more important, not less. A good pattern is:

- The AI may only use **approved building blocks** (for example a curated module library), not invent resources freely.
- Its output is a **plan you can read** before anything changes.
- **Policy checks** run on that plan (no public storage, required tags, cost limits).
- Applying the change is a **separate step with a separate approval**.

## Common mistakes

| Mistake | What goes wrong | Do this instead |
|---|---|---|
| Giving the AI direct access "to save time" | A wrong change lands with no review | Pull request only |
| Huge tasks ("build the platform") | A large change nobody can review | One small step per pull request |
| No written standards | Every answer is in a different style | Keep an instructions file in the repo |
| Trusting passing tests the AI wrote | Tests can be written to pass | Review the tests first, then the code |
| Measuring lines of code produced | Rewards volume | Measure lead time, review time, failed changes |
| Pasting secrets or private data into prompts | Data leaves your control | Keep secrets out of context; use references |

## Try it small (a weekend, on a laptop)

1. 🟢 Pick a small repo of your own. Add an instructions file that says how the repo is laid out and how to run its tests.
2. 🟢 Ask an AI assistant for one small change on a branch. Open a pull request. Read every line before you merge.
3. 🟡 Add automatic checks that run on every pull request: tests, a linter and a secret scanner.
4. 🟡 Ask the assistant to write a short spec first, agree it, and only then ask for the code. Compare the result with step 2.
5. 🔴 For infrastructure: let the assistant write Terraform using only modules you have approved, run a plan, and run a policy check on the plan. Apply nothing automatically.

**Done when:** you can show one change that went from a plain-language request to a merged pull request, with the checks and your review visible in the history.

## What to measure

| Measure | Why |
|---|---|
| Time from request to merged change | Shows whether it is really faster |
| Review time per pull request | A rising number means changes are too big |
| Share of changes rolled back or fixed later | Speed that breaks things is not speed |
| Share of AI changes rejected in review | Tells you whether the written context is good enough |

## Going deeper

- In-depth build guides for AI infrastructure and AIDLC: [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects).
- The decision record behind "AI works only through the pull request path": [platform-architecture](https://github.com/guhasourav1990-art/platform-architecture).

## Honest status

This page explains a method. It is 🎯 a guide to learn from, not a report of results. It describes no company's internal process.
