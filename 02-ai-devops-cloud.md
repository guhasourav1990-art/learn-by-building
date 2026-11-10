# List 2: AI + DevOps + Cloud (5 projects)

These projects add AI to everyday operations work. The point is not to bolt a chatbot onto something. It is to join four things: AI, cloud, DevOps and monitoring.

> **The big idea:** AI is good at reading lots of messy information (logs, plans, bills) and suggesting what to look at. A human should still decide and approve. Every project below keeps a person in charge.

> **Rule for all five:** the AI may *suggest*. Only a person (or a reviewed pull request) may *change* anything.

---

## 1. AI incident helper 🟡

```mermaid
flowchart LR
  LG["Logs, metrics, traces"] --> CH["Split into chunks and store for search"]
  Q["What went wrong?"] --> RT["Find the most relevant chunks"]
  CH --> RT
  RT --> M["Model"]
  M --> OUT["Ranked guesses, each with its evidence"]
  OUT --> H["Human decides"]
```

*The model suggests; the evidence lets a human check.*
- **What you build:** a tool that reads logs, metrics and traces after something breaks and suggests what probably went wrong.
- **Why it matters:** during an incident, people lose time searching. A good first guess saves minutes.
- **Steps:** 1) Collect sample logs (make them up or use public ones). 2) Split them into chunks and store them for search. 3) Ask a model: "what looks wrong, and which lines show it?" 4) Print a ranked list of guesses, each with the evidence.
- **You learn:** retrieval (finding the right text), prompting, why evidence matters.
- **Done when:** for a failure you planted, the right cause is in the top three guesses with the right log lines quoted.

## 2. AI-assisted deploy pipeline 🟡

```mermaid
flowchart LR
  PR["Pull request"] --> PL["terraform plan + scan results"]
  PL --> M["Model: plain-words risk summary"]
  M --> CM["Comment on the PR"]
  CM --> H{"Human approves?"}
```

*A short, honest summary points the reviewer at the risky part.*
- **What you build:** a pipeline step that explains the risk of a change in plain words before it is approved.
- **Why it matters:** reviewers are busy. A short, honest summary helps them look in the right place.
- **Steps:** 1) Take the output of a `terraform plan` and a security scan. 2) Ask a model to summarise: what changes, what is risky, what to check. 3) Post the summary on the pull request. 4) The human still approves.
- **You learn:** reading plans, reducing review effort, limits of AI judgement.
- **Done when:** the summary catches a risky change you planted (like opening a firewall).

## 3. Self-healing Kubernetes 🔴

```mermaid
flowchart LR
  F["Failure: for example a crash loop"] --> DT["Detect with a metric"]
  DT --> M["Model proposes a fix"]
  M --> H{"Human approves?"}
  H -->|"yes"| AP["Apply the fix"]
  H -->|"no"| RJ["Reject and learn"]
```

*Start with suggestions only. A human approves every action.*
- **What you build:** a helper that notices a failing workload and proposes a fix.
- **Why it matters:** many failures repeat: a crash loop, a full disk, a stuck pod.
- **Steps:** 1) Pick **one** failure type. 2) Detect it with a metric. 3) Have the helper propose the fix as a pull request or a request for approval. 4) Apply only after a person says yes.
- **You learn:** how far to trust automation, and why small, safe actions come first.
- **Done when:** a planted failure is detected and a correct fix is proposed within a minute.
- **Safety note:** start with *suggest only*. Automatic fixes come much later.

## 4. AI cloud cost helper 🟡

```mermaid
flowchart LR
  CR["Cost report"] --> GR["Group by service and tag"]
  GR --> M["Model: ranked savings ideas with numbers"]
  M --> V["You check each idea by hand"]
  V --> SV["Real savings"]
```

*AI finds candidates; you prove the saving.*
- **What you build:** a tool that reads cost data and suggests where money is wasted.
- **Why it matters:** cloud bills grow quietly. Idle machines and forgotten storage are common.
- **Steps:** 1) Get a cost report (a sample file is fine). 2) Group by service and tag. 3) Ask a model for ranked savings ideas, with the numbers behind each. 4) Check each idea by hand.
- **You learn:** cost data, tagging, why you verify AI suggestions.
- **Done when:** the top three suggestions are real and you can prove the saving.
- **In my repos:** [measure idle capacity, then consolidate](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/03-multi-account-ai-platform-aws/layers/05-finops/adr/0002-measure-then-consolidate-capacity.md).

## 5. AI security finding explainer 🟡

```mermaid
flowchart LR
  SC["Security scanner"] --> FN["Findings"]
  FN --> M["Model: explain the risk and propose a small patch"]
  M --> PR["Pull request"]
  PR --> H{"Human reviews"}
  H -->|"merge"| GR["Scan goes green"]
```

*Findings become small, reviewable fixes.*
- **What you build:** a tool that explains security-scan findings in simple words and proposes a small fix.
- **Why it matters:** scanners print hundreds of lines. Teams ignore what they do not understand.
- **Steps:** 1) Run a scanner (like checkov) on some Terraform. 2) For each finding, ask a model to explain the risk in one sentence and propose a minimal patch. 3) Open the patch as a pull request. 4) A person reviews it.
- **You learn:** common cloud risks, writing safe fixes.
- **Done when:** a pull request fixes a real finding and the scan goes green.
- **In my repos:** the scan results in [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules).

---

*A good tip from the source: one strong project is worth more than five average ones. Pick one, finish it, write about what you learned.*

*Idea source: a public list of five AI + DevOps + Cloud projects, rewritten in my own words with added steps and checks.*
