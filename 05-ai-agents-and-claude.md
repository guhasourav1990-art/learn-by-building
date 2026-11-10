# List 5: AI agents and Claude (5 projects)

Projects that teach you to build useful things with AI assistants, and to give those assistants the context they need.

> **The big idea:** an AI assistant is only as good as the context you give it. A short, clear brief about your project, its rules and its tasks beats a long, vague prompt.

---

## 1. Your own second brain 🟢

```mermaid
flowchart LR
  N["Plain-text notes with short summaries"] --> IX["Search index"]
  Q["Your question"] --> AS["Assistant"]
  IX --> AS
  AS --> AN["Answer with the source note"]
```

*Notes become a searchable memory.*
- **What you build:** a folder of notes that an assistant can search and answer from.
- **Why it matters:** you stop losing what you learn.
- **Steps:** 1) Keep notes as plain text files. 2) Give each one a short summary at the top. 3) Ask the assistant questions about your notes. 4) Fix any answer that is wrong by improving the note.
- **You learn:** structure notes for retrieval.
- **Done when:** you can ask "what did I learn about X?" and get an answer with the right source.

## 2. Project brief files for any repo 🟢

```mermaid
flowchart LR
  F["AGENTS.md + architecture.md + rules.md + tasks.md"] --> AS["AI assistant"]
  T["New task"] --> AS
  AS --> OUT["Change that follows your rules"]
```

*Give the assistant a standing brief instead of re-explaining.*
- **What you build:** a small set of files that tell an AI how to work on a project: `AGENTS.md` (how to work here), `architecture.md` (how it fits together), `rules.md` (coding rules), `tasks.md` (what is next).
- **Why it matters:** no more re-explaining the project every session.
- **Steps:** 1) Write what the project is for. 2) Write the folder map. 3) Write five rules ("tests before merge", "no secrets in code"). 4) Keep a short task list. 5) Ask an assistant to add a small feature and see if it follows the rules.
- **You learn:** how context shapes AI output.
- **Done when:** the assistant follows your rules on a new task without being reminded.
- **In my repos:** this is the first item on the [roadmap](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/roadmap/projects.md).

## 3. A code review helper 🟡

```mermaid
flowchart LR
  PR["Pull request diff"] --> M["Model"]
  M --> RL["Risks, questions, untested parts"]
  RL --> CM["Comment on the PR"]
  CM --> H{"Human decides"}
```

*A second pair of eyes that never gets tired.*
- **What you build:** a helper that reads a code change and lists risks and questions.
- **Why it matters:** it catches things a tired reviewer misses.
- **Steps:** 1) Take a pull request's changes. 2) Ask for a short list: what changed, what could break, what is untested. 3) Post it as a comment. 4) A human decides.
- **You learn:** prompt design, limits of AI review.
- **Done when:** it spots a bug you planted without inventing problems that are not there.

## 4. A small personal dashboard 🟡

```mermaid
flowchart LR
  DS["Your data"] --> DB[("Small database")]
  DB --> PG["One web page"]
  PG --> HO["Free hosting"]
  HO --> U["You, every day"]
```

*One useful feature, end to end.*
- **What you build:** one web page showing things you care about: tasks, habits, spending, or learning progress.
- **Why it matters:** it is a complete small product: data, page and hosting.
- **Steps:** 1) Pick one useful feature. 2) Build it with an assistant, step by step. 3) Store data in a small database. 4) Deploy it on a free host. 5) Use it for a week.
- **You learn:** building end to end, and when to stop adding features.
- **Done when:** you open it daily because it is useful.

## 5. A weekend agent 🟡

```mermaid
flowchart TD
  T["Task"] --> M["Model chooses a tool"]
  M --> R["You run the tool"]
  R --> B["Give the result back to the model"]
  B --> D{"Done?"}
  D -->|"no"| M
  D -->|"yes"| E["Finish"]
  R --> LG[("Log every step")]
```

*An agent is a model, some tools and a loop.*
- **What you build:** a small agent that uses one or two tools to do a real task, like "summarise my open pull requests".
- **Why it matters:** it shows what an agent actually is: a model, some tools and a loop.
- **Steps:** 1) Pick one task. 2) Give the model two tools (for example: list pull requests, read a file). 3) Loop: the model chooses a tool, you run it, you give the result back. 4) Stop when the task is done. 5) Log every step.
- **You learn:** tool use, loops, why logs and limits matter.
- **Done when:** the agent finishes the task, and you can read its steps afterwards.
- **Safety note:** give it read-only tools first. Add actions later, with approval.

---

*Idea source: a public list of five Claude projects and a few posts on project context files, rewritten in my own words with added steps and checks.*
